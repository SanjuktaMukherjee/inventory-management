<template>
  <div class="restocking">
    <div class="page-header">
      <h2>Restocking Planner</h2>
      <p>Review demand-forecast-based recommendations and place a restocking order within your budget.</p>
    </div>

    <div v-if="successOrderNumber" class="success-banner">
      Order {{ successOrderNumber }} placed — expected delivery in 7 days.
    </div>

    <div v-if="loading" class="loading">Loading...</div>
    <div v-else-if="error" class="error">{{ error }}</div>
    <div v-else>
      <!-- Budget card -->
      <div class="card budget-card">
        <div class="card-header">
          <h3 class="card-title">Budget</h3>
        </div>
        <div class="budget-content">
          <div class="budget-slider-row">
            <input
              type="range"
              min="500"
              max="50000"
              step="500"
              v-model.number="budget"
              class="budget-slider"
            />
            <span class="budget-display">{{ formatCurrency(budget) }}</span>
          </div>
          <div class="budget-chips">
            <div class="budget-chip">
              <div class="chip-label">Total Budget</div>
              <div class="chip-value">{{ formatCurrency(budget) }}</div>
            </div>
            <div class="budget-chip">
              <div class="chip-label">Allocated</div>
              <div class="chip-value chip-allocated">{{ formatCurrency(allocatedTotal) }}</div>
            </div>
            <div class="budget-chip">
              <div class="chip-label">Remaining</div>
              <div class="chip-value" :class="remaining < 0 ? 'chip-over' : 'chip-remaining'">
                {{ formatCurrency(remaining) }}
              </div>
            </div>
          </div>
        </div>
      </div>

      <!-- Recommendations card -->
      <div class="card">
        <div class="card-header">
          <h3 class="card-title">Recommended Restocking ({{ budgetAllocated.length }} items)</h3>
        </div>
        <div v-if="budgetAllocated.length === 0" class="no-recs">
          No restocking needed based on current demand forecasts.
        </div>
        <div v-else class="table-container">
          <table>
            <thead>
              <tr>
                <th>Priority</th>
                <th>Item</th>
                <th>Trend</th>
                <th>Qty to Order</th>
                <th>Unit Cost</th>
                <th>Subtotal</th>
                <th>Include</th>
              </tr>
            </thead>
            <tbody>
              <tr
                v-for="item in budgetAllocated"
                :key="item.item_sku"
                :class="{ 'row-dimmed': !item.withinBudget && !selectedSkus.has(item.item_sku) }"
              >
                <td>
                  <span :class="['badge', urgencyBadgeClass(item.urgency)]">
                    {{ urgencyLabel(item.urgency) }}
                  </span>
                </td>
                <td>
                  <div class="item-name-primary">{{ item.item_name }}</div>
                  <div class="item-sku-secondary">{{ item.item_sku }}</div>
                </td>
                <td>
                  <span :class="['badge', item.trend]">
                    {{ trendLabel(item.trend) }}
                  </span>
                </td>
                <td>{{ item.qty_to_order }}</td>
                <td>{{ formatCurrency(item.unit_cost) }}</td>
                <td><strong>{{ formatCurrency(item.subtotal) }}</strong></td>
                <td>
                  <input
                    type="checkbox"
                    :checked="selectedSkus.has(item.item_sku)"
                    @change="toggleSku(item.item_sku)"
                    class="include-checkbox"
                  />
                </td>
              </tr>
            </tbody>
          </table>
        </div>
      </div>

      <!-- Order footer -->
      <div class="order-footer" v-if="budgetAllocated.length > 0">
        <div class="footer-summary">
          <span class="footer-count">{{ selectedSkus.size }} item{{ selectedSkus.size !== 1 ? 's' : '' }} selected</span>
          <span class="footer-sep">·</span>
          <span class="footer-total">Total: {{ formatCurrency(selectedTotal) }}</span>
        </div>
        <button
          class="place-order-btn"
          :disabled="selectedSkus.size === 0 || submitting"
          @click="placeOrder"
        >
          {{ submitting ? 'Placing Order...' : 'Place Order' }}
        </button>
      </div>
    </div>
  </div>
</template>

<script>
import { ref, computed, watch, onMounted } from 'vue'
import { api } from '../api'

export default {
  name: 'Restocking',
  setup() {
    const budget = ref(5000)
    const forecasts = ref([])
    const loading = ref(true)
    const error = ref(null)
    const submitting = ref(false)
    const successOrderNumber = ref(null)
    const selectedSkus = ref(new Set())

    const urgencyScore = { urgent: 2, low: 1, normal: 0 }
    const trendScore = { increasing: 1, stable: 0, decreasing: -1 }

    const recommendations = computed(() => {
      return forecasts.value
        .map(f => {
          const qty_to_order = Math.max(f.forecasted_demand - f.current_demand, 0)
          const subtotal = qty_to_order * (f.unit_cost ?? 0)
          const urgency = f.quantity_on_hand <= f.reorder_point
            ? 'urgent'
            : f.quantity_on_hand <= f.reorder_point * 1.5
              ? 'low'
              : 'normal'
          return { ...f, qty_to_order, subtotal, urgency }
        })
        .filter(f => f.qty_to_order > 0)
        .sort((a, b) => {
          return (urgencyScore[b.urgency] - urgencyScore[a.urgency])
              || (trendScore[b.trend] - trendScore[a.trend])
        })
    })

    const budgetAllocated = computed(() => {
      let cumulative = 0
      return recommendations.value.map(item => {
        cumulative += item.subtotal
        return { ...item, withinBudget: cumulative <= budget.value }
      })
    })

    const allocatedTotal = computed(() => {
      return budgetAllocated.value
        .filter(item => selectedSkus.value.has(item.item_sku))
        .reduce((sum, item) => sum + item.subtotal, 0)
    })

    const selectedTotal = computed(() => allocatedTotal.value)

    const remaining = computed(() => budget.value - allocatedTotal.value)

    const syncSelectionToBudget = () => {
      const newSet = new Set()
      budgetAllocated.value.forEach(item => {
        if (item.withinBudget) {
          newSet.add(item.item_sku)
        }
      })
      selectedSkus.value = newSet
    }

    watch(budget, () => {
      syncSelectionToBudget()
    })

    const toggleSku = (sku) => {
      const newSet = new Set(selectedSkus.value)
      if (newSet.has(sku)) {
        newSet.delete(sku)
      } else {
        newSet.add(sku)
      }
      selectedSkus.value = newSet
    }

    const loadData = async () => {
      loading.value = true
      error.value = null
      try {
        forecasts.value = await api.getDemandForecasts()
        syncSelectionToBudget()
      } catch (err) {
        error.value = 'Failed to load demand forecasts'
        console.error(err)
      } finally {
        loading.value = false
      }
    }

    const placeOrder = async () => {
      submitting.value = true
      error.value = null
      try {
        const items = budgetAllocated.value
          .filter(item => selectedSkus.value.has(item.item_sku))
          .map(item => ({
            sku: item.item_sku,
            name: item.item_name,
            quantity: item.qty_to_order,
            unit_cost: item.unit_cost
          }))

        const total_value = items.reduce(
          (sum, item) => sum + item.quantity * item.unit_cost,
          0
        )

        const response = await api.submitRestockOrder({ items, total_value })
        successOrderNumber.value = response.order_number
        selectedSkus.value = new Set()
      } catch (err) {
        error.value = 'Failed to place order'
        console.error(err)
      } finally {
        submitting.value = false
      }
    }

    const formatCurrency = (value) => {
      if (value == null) return '$0.00'
      return value.toLocaleString('en-US', { style: 'currency', currency: 'USD' })
    }

    const urgencyBadgeClass = (urgency) => {
      if (urgency === 'urgent') return 'danger'
      if (urgency === 'low') return 'warning'
      return 'neutral'
    }

    const urgencyLabel = (urgency) => {
      if (urgency === 'urgent') return 'Urgent'
      if (urgency === 'low') return 'Low'
      return 'Normal'
    }

    const trendLabel = (trend) => {
      if (trend === 'increasing') return 'Increasing'
      if (trend === 'decreasing') return 'Decreasing'
      return 'Stable'
    }

    onMounted(loadData)

    return {
      budget,
      forecasts,
      loading,
      error,
      submitting,
      successOrderNumber,
      selectedSkus,
      recommendations,
      budgetAllocated,
      allocatedTotal,
      selectedTotal,
      remaining,
      toggleSku,
      placeOrder,
      formatCurrency,
      urgencyBadgeClass,
      urgencyLabel,
      trendLabel
    }
  }
}
</script>

<style scoped>
/* Budget card */
.budget-content {
  padding: 0.5rem 0;
}

.budget-slider-row {
  display: flex;
  align-items: center;
  gap: 1.5rem;
  margin-bottom: 1.25rem;
}

.budget-slider {
  flex: 1;
  height: 6px;
  accent-color: #3b82f6;
  cursor: pointer;
}

.budget-display {
  font-size: 2rem;
  font-weight: 700;
  color: #0f172a;
  letter-spacing: -0.025em;
  min-width: 140px;
  text-align: right;
}

.budget-chips {
  display: flex;
  gap: 1rem;
}

.budget-chip {
  flex: 1;
  background: #f8fafc;
  border: 1px solid #e2e8f0;
  border-radius: 8px;
  padding: 0.875rem 1rem;
}

.chip-label {
  font-size: 0.75rem;
  font-weight: 600;
  color: #64748b;
  text-transform: uppercase;
  letter-spacing: 0.05em;
  margin-bottom: 0.375rem;
}

.chip-value {
  font-size: 1.375rem;
  font-weight: 700;
  color: #0f172a;
  letter-spacing: -0.025em;
}

.chip-allocated {
  color: #2563eb;
}

.chip-remaining {
  color: #059669;
}

.chip-over {
  color: #dc2626;
}

/* Table row dimming */
.row-dimmed {
  opacity: 0.4;
}

/* Item cell */
.item-name-primary {
  font-weight: 600;
  color: #0f172a;
  font-size: 0.875rem;
}

.item-sku-secondary {
  font-size: 0.75rem;
  color: #94a3b8;
  margin-top: 0.125rem;
}

/* Neutral badge (for "Normal" urgency) */
.badge.neutral {
  background: #f1f5f9;
  color: #475569;
}

/* Include checkbox */
.include-checkbox {
  width: 16px;
  height: 16px;
  cursor: pointer;
  accent-color: #3b82f6;
}

/* No recommendations state */
.no-recs {
  padding: 2.5rem;
  text-align: center;
  color: #94a3b8;
  font-size: 0.938rem;
}

/* Success banner */
.success-banner {
  background: #d1fae5;
  border: 1px solid #6ee7b7;
  color: #065f46;
  padding: 0.875rem 1.25rem;
  border-radius: 8px;
  font-size: 0.938rem;
  font-weight: 600;
  margin-bottom: 1.25rem;
}

/* Order footer */
.order-footer {
  position: sticky;
  bottom: 0;
  background: white;
  border: 1px solid #e2e8f0;
  border-radius: 10px;
  padding: 1rem 1.25rem;
  display: flex;
  align-items: center;
  justify-content: space-between;
  box-shadow: 0 -4px 16px rgba(0, 0, 0, 0.06);
  margin-top: 0.5rem;
}

.footer-summary {
  display: flex;
  align-items: center;
  gap: 0.5rem;
  font-size: 0.938rem;
  color: #475569;
}

.footer-count {
  font-weight: 600;
  color: #0f172a;
}

.footer-sep {
  color: #cbd5e1;
}

.footer-total {
  font-weight: 700;
  color: #0f172a;
  font-size: 1.0625rem;
}

.place-order-btn {
  padding: 0.625rem 1.75rem;
  background: #3b82f6;
  color: white;
  border: none;
  border-radius: 7px;
  font-size: 0.938rem;
  font-weight: 600;
  cursor: pointer;
  transition: background 0.2s ease, box-shadow 0.2s ease, transform 0.1s ease;
}

.place-order-btn:hover:not(:disabled) {
  background: #2563eb;
  box-shadow: 0 4px 12px rgba(59, 130, 246, 0.35);
  transform: translateY(-1px);
}

.place-order-btn:disabled {
  background: #cbd5e1;
  color: #94a3b8;
  cursor: not-allowed;
}
</style>
