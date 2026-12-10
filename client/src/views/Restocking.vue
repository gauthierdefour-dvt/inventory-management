<template>
  <div class="restocking">
    <div class="page-header">
      <h2>Restocking Planner</h2>
      <p>Set your available budget to get AI-powered restocking recommendations based on demand forecasts.</p>
    </div>

    <div v-if="successMessage" class="success-banner">
      {{ successMessage }}
    </div>

    <!-- Budget slider card -->
    <div class="card">
      <div class="card-header">
        <h3 class="card-title">Budget</h3>
      </div>
      <div class="budget-section">
        <div class="slider-row">
          <span class="budget-label">$0</span>
          <input
            type="range"
            class="budget-slider"
            min="0"
            max="50000"
            step="500"
            :value="budget"
            @input="onBudgetInput"
          />
          <span class="budget-label">$50,000</span>
        </div>
        <div class="budget-current">{{ formatCurrency(budget) }}</div>
        <div class="budget-stats">
          <div class="budget-stat">
            <span class="budget-stat-label">Budget</span>
            <span class="budget-stat-value">{{ formatCurrency(budget) }}</span>
          </div>
          <div class="budget-stat">
            <span class="budget-stat-label">Estimated Cost</span>
            <span class="budget-stat-value">{{ formatCurrency(recommendations.total_cost || 0) }}</span>
          </div>
          <div class="budget-stat">
            <span class="budget-stat-label">Remaining</span>
            <span class="budget-stat-value" :class="{ 'remaining-positive': (recommendations.remaining || 0) >= 0, 'remaining-negative': (recommendations.remaining || 0) < 0 }">
              {{ formatCurrency(recommendations.remaining || 0) }}
            </span>
          </div>
        </div>
      </div>
    </div>

    <!-- Recommendations list -->
    <div class="card">
      <div class="card-header">
        <h3 class="card-title">Restocking Recommendations</h3>
      </div>

      <div v-if="loading" class="loading">Loading recommendations...</div>
      <div v-else-if="error" class="error">{{ error }}</div>
      <div v-else-if="!allItems.length" class="empty-state">No recommendations available for this budget.</div>
      <div v-else>
        <!-- Increasing Demand group -->
        <div v-if="groupedItems.increasing.length" class="trend-group">
          <div class="trend-group-header">
            <span class="badge increasing">Increasing Demand</span>
            <span class="trend-group-count">{{ groupedItems.increasing.length }} items</span>
          </div>
          <div class="table-container">
            <table>
              <thead>
                <tr>
                  <th class="col-check"></th>
                  <th class="col-name">Item</th>
                  <th class="col-trend">Trend</th>
                  <th class="col-qty">Restock Qty</th>
                  <th class="col-unit">Unit Cost</th>
                  <th class="col-total">Total Cost</th>
                </tr>
              </thead>
              <tbody>
                <tr
                  v-for="item in groupedItems.increasing"
                  :key="item.sku"
                  :class="['item-row', item.selected ? 'row-selected' : 'row-unselected']"
                >
                  <td class="col-check">
                    <input type="checkbox" :checked="item.selected" disabled class="item-checkbox" />
                  </td>
                  <td class="col-name">
                    <span class="item-name">{{ item.name }}</span>
                    <span class="item-sku">{{ item.sku }}</span>
                  </td>
                  <td class="col-trend">
                    <span class="badge increasing">Increasing</span>
                  </td>
                  <td class="col-qty">{{ item.restock_qty.toLocaleString() }} units</td>
                  <td class="col-unit">{{ formatCurrency(item.unit_cost) }}</td>
                  <td class="col-total"><strong>{{ formatCurrency(item.restock_cost) }}</strong></td>
                </tr>
              </tbody>
            </table>
          </div>
        </div>

        <!-- Stable Demand group -->
        <div v-if="groupedItems.stable.length" class="trend-group">
          <div class="trend-group-header">
            <span class="badge stable">Stable Demand</span>
            <span class="trend-group-count">{{ groupedItems.stable.length }} items</span>
          </div>
          <div class="table-container">
            <table>
              <thead>
                <tr>
                  <th class="col-check"></th>
                  <th class="col-name">Item</th>
                  <th class="col-trend">Trend</th>
                  <th class="col-qty">Restock Qty</th>
                  <th class="col-unit">Unit Cost</th>
                  <th class="col-total">Total Cost</th>
                </tr>
              </thead>
              <tbody>
                <tr
                  v-for="item in groupedItems.stable"
                  :key="item.sku"
                  :class="['item-row', item.selected ? 'row-selected' : 'row-unselected']"
                >
                  <td class="col-check">
                    <input type="checkbox" :checked="item.selected" disabled class="item-checkbox" />
                  </td>
                  <td class="col-name">
                    <span class="item-name">{{ item.name }}</span>
                    <span class="item-sku">{{ item.sku }}</span>
                  </td>
                  <td class="col-trend">
                    <span class="badge stable">Stable</span>
                  </td>
                  <td class="col-qty">{{ item.restock_qty.toLocaleString() }} units</td>
                  <td class="col-unit">{{ formatCurrency(item.unit_cost) }}</td>
                  <td class="col-total"><strong>{{ formatCurrency(item.restock_cost) }}</strong></td>
                </tr>
              </tbody>
            </table>
          </div>
        </div>

        <!-- Decreasing Demand group -->
        <div v-if="groupedItems.decreasing.length" class="trend-group">
          <div class="trend-group-header">
            <span class="badge decreasing">Decreasing Demand</span>
            <span class="trend-group-count">{{ groupedItems.decreasing.length }} items</span>
          </div>
          <div class="table-container">
            <table>
              <thead>
                <tr>
                  <th class="col-check"></th>
                  <th class="col-name">Item</th>
                  <th class="col-trend">Trend</th>
                  <th class="col-qty">Restock Qty</th>
                  <th class="col-unit">Unit Cost</th>
                  <th class="col-total">Total Cost</th>
                </tr>
              </thead>
              <tbody>
                <tr
                  v-for="item in groupedItems.decreasing"
                  :key="item.sku"
                  :class="['item-row', item.selected ? 'row-selected' : 'row-unselected']"
                >
                  <td class="col-check">
                    <input type="checkbox" :checked="item.selected" disabled class="item-checkbox" />
                  </td>
                  <td class="col-name">
                    <span class="item-name">{{ item.name }}</span>
                    <span class="item-sku">{{ item.sku }}</span>
                  </td>
                  <td class="col-trend">
                    <span class="badge decreasing">Decreasing</span>
                  </td>
                  <td class="col-qty">{{ item.restock_qty.toLocaleString() }} units</td>
                  <td class="col-unit">{{ formatCurrency(item.unit_cost) }}</td>
                  <td class="col-total"><strong>{{ formatCurrency(item.restock_cost) }}</strong></td>
                </tr>
              </tbody>
            </table>
          </div>
        </div>
      </div>
    </div>

    <!-- Place Order -->
    <div class="card order-action-card">
      <div class="order-action-row">
        <div class="order-action-summary">
          <span class="order-action-label">Selected for order:</span>
          <span class="order-action-value">{{ selectedItems.length }} items &mdash; {{ formatCurrency(recommendations.total_cost || 0) }}</span>
        </div>
        <button
          class="place-order-btn"
          :disabled="loading || selectedItems.length === 0 || submitting"
          @click="placeOrder"
        >
          {{ submitting ? 'Submitting...' : 'Place Restocking Order' }}
        </button>
      </div>
      <div v-if="submitError" class="error" style="margin-top: 0.75rem;">{{ submitError }}</div>
    </div>
  </div>
</template>

<script>
import { ref, computed, watch, onMounted } from 'vue'
import { api } from '../api'

export default {
  name: 'Restocking',
  setup() {
    const budget = ref(10000)
    const recommendations = ref({})
    const loading = ref(false)
    const error = ref(null)
    const submitting = ref(false)
    const submitError = ref(null)
    const successMessage = ref(null)

    let debounceTimer = null

    const allItems = computed(() => {
      return recommendations.value.items || []
    })

    const selectedItems = computed(() => {
      return allItems.value.filter(item => item.selected).map(item => ({
        sku: item.sku,
        name: item.name,
        trend: item.trend,
        restock_qty: item.restock_qty,
        unit_cost: item.unit_cost,
        restock_cost: item.restock_cost
      }))
    })

    const groupedItems = computed(() => {
      const items = allItems.value
      return {
        increasing: items.filter(i => i.trend === 'increasing'),
        stable: items.filter(i => i.trend === 'stable'),
        decreasing: items.filter(i => i.trend === 'decreasing')
      }
    })

    const formatCurrency = (value) => {
      return Number(value).toLocaleString('en-US', { style: 'currency', currency: 'USD' })
    }

    const loadRecommendations = async () => {
      loading.value = true
      error.value = null
      try {
        const data = await api.getRestockingRecommendations(budget.value)
        recommendations.value = data
      } catch (err) {
        error.value = 'Failed to load recommendations'
        console.error(err)
      } finally {
        loading.value = false
      }
    }

    const onBudgetInput = (event) => {
      budget.value = Number(event.target.value)
    }

    watch(budget, () => {
      clearTimeout(debounceTimer)
      debounceTimer = setTimeout(() => {
        loadRecommendations()
      }, 300)
    })

    const placeOrder = async () => {
      if (selectedItems.value.length === 0 || submitting.value) return
      submitting.value = true
      submitError.value = null
      successMessage.value = null
      try {
        const result = await api.submitRestockingOrder({
          budget: budget.value,
          items: selectedItems.value
        })
        successMessage.value = `${result.id} submitted — ${formatCurrency(result.total_cost)} · Delivery in ${result.lead_time_days} days`
        await loadRecommendations()
      } catch (err) {
        submitError.value = 'Failed to submit order. Please try again.'
        console.error(err)
      } finally {
        submitting.value = false
      }
    }

    onMounted(() => loadRecommendations())

    return {
      budget,
      recommendations,
      loading,
      error,
      submitting,
      submitError,
      successMessage,
      allItems,
      selectedItems,
      groupedItems,
      formatCurrency,
      onBudgetInput,
      placeOrder
    }
  }
}
</script>

<style scoped>
.restocking {
  padding-bottom: 2rem;
}

/* Success banner */
.success-banner {
  background: #d1fae5;
  border: 1px solid #6ee7b7;
  color: #065f46;
  padding: 0.875rem 1.25rem;
  border-radius: 8px;
  margin-bottom: 1.25rem;
  font-size: 0.938rem;
  font-weight: 500;
}

/* Budget section */
.budget-section {
  display: flex;
  flex-direction: column;
  gap: 1rem;
}

.slider-row {
  display: flex;
  align-items: center;
  gap: 1rem;
}

.budget-label {
  font-size: 0.813rem;
  color: #64748b;
  white-space: nowrap;
  min-width: 3.5rem;
}

.budget-label:last-child {
  text-align: right;
}

.budget-slider {
  flex: 1;
  height: 6px;
  -webkit-appearance: none;
  appearance: none;
  background: #e2e8f0;
  border-radius: 3px;
  outline: none;
  cursor: pointer;
}

.budget-slider::-webkit-slider-thumb {
  -webkit-appearance: none;
  appearance: none;
  width: 20px;
  height: 20px;
  border-radius: 50%;
  background: #2563eb;
  cursor: pointer;
  border: 2px solid white;
  box-shadow: 0 1px 4px rgba(37, 99, 235, 0.4);
  transition: transform 0.15s ease;
}

.budget-slider::-webkit-slider-thumb:hover {
  transform: scale(1.15);
}

.budget-slider::-moz-range-thumb {
  width: 20px;
  height: 20px;
  border-radius: 50%;
  background: #2563eb;
  cursor: pointer;
  border: 2px solid white;
  box-shadow: 0 1px 4px rgba(37, 99, 235, 0.4);
}

.budget-current {
  font-size: 2rem;
  font-weight: 700;
  color: #0f172a;
  letter-spacing: -0.025em;
}

.budget-stats {
  display: flex;
  gap: 2rem;
  padding-top: 0.75rem;
  border-top: 1px solid #e2e8f0;
}

.budget-stat {
  display: flex;
  flex-direction: column;
  gap: 0.25rem;
}

.budget-stat-label {
  font-size: 0.75rem;
  font-weight: 600;
  text-transform: uppercase;
  letter-spacing: 0.05em;
  color: #64748b;
}

.budget-stat-value {
  font-size: 1.25rem;
  font-weight: 700;
  color: #0f172a;
}

.remaining-positive {
  color: #059669;
}

.remaining-negative {
  color: #dc2626;
}

/* Trend groups */
.trend-group {
  margin-bottom: 1.5rem;
}

.trend-group:last-child {
  margin-bottom: 0;
}

.trend-group-header {
  display: flex;
  align-items: center;
  gap: 0.75rem;
  padding: 0.625rem 0;
  margin-bottom: 0.5rem;
}

.trend-group-count {
  font-size: 0.813rem;
  color: #64748b;
}

/* Item rows */
.item-row td {
  vertical-align: middle;
}

.row-selected {
  border-left: 3px solid #059669;
  background: #f0fdf4;
}

.row-selected:hover {
  background: #dcfce7;
}

.row-unselected {
  opacity: 0.55;
}

.row-unselected:hover {
  opacity: 0.75;
  background: #f8fafc;
}

.item-checkbox {
  cursor: not-allowed;
  width: 16px;
  height: 16px;
  accent-color: #059669;
}

.col-check {
  width: 36px;
}

.col-name {
  min-width: 200px;
}

.col-trend {
  width: 120px;
}

.col-qty {
  width: 120px;
}

.col-unit {
  width: 110px;
}

.col-total {
  width: 120px;
}

.item-name {
  display: block;
  font-weight: 500;
  color: #0f172a;
  font-size: 0.875rem;
}

.item-sku {
  display: block;
  font-size: 0.75rem;
  color: #64748b;
  margin-top: 0.125rem;
}

/* Empty state */
.empty-state {
  text-align: center;
  padding: 3rem;
  color: #64748b;
  font-size: 0.938rem;
}

/* Order action card */
.order-action-card {
  margin-bottom: 0;
}

.order-action-row {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 1rem;
}

.order-action-summary {
  display: flex;
  flex-direction: column;
  gap: 0.25rem;
}

.order-action-label {
  font-size: 0.813rem;
  color: #64748b;
  font-weight: 500;
}

.order-action-value {
  font-size: 1rem;
  font-weight: 600;
  color: #0f172a;
}

.place-order-btn {
  padding: 0.75rem 1.75rem;
  background: #2563eb;
  color: white;
  border: none;
  border-radius: 8px;
  font-size: 0.938rem;
  font-weight: 600;
  cursor: pointer;
  transition: background 0.2s ease, opacity 0.2s ease;
  white-space: nowrap;
}

.place-order-btn:hover:not(:disabled) {
  background: #1d4ed8;
}

.place-order-btn:disabled {
  opacity: 0.45;
  cursor: not-allowed;
}
</style>
