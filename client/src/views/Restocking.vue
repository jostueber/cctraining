<template>
  <div class="restocking">
    <div class="page-header">
      <h2>Restocking</h2>
      <p>Review demand-based recommendations and place restocking orders within your budget.</p>
    </div>

    <div class="card budget-card">
      <div class="card-header">
        <h3 class="card-title">Budget Allocation</h3>
        <div class="budget-display">
          <span class="budget-label">Total Budget:</span>
          <span class="budget-value">{{ formatCurrency(budget) }}</span>
        </div>
      </div>
      <div class="budget-slider-section">
        <div class="slider-row">
          <span class="slider-bound">$1,000</span>
          <input
            type="range"
            class="budget-slider"
            min="1000"
            max="50000"
            step="500"
            v-model.number="budget"
            @input="onBudgetInput"
          />
          <span class="slider-bound">$50,000</span>
        </div>
        <div class="budget-summary">
          <div class="budget-stat">
            <span class="budget-stat-label">Selected Items Cost</span>
            <span class="budget-stat-value">{{ formatCurrency(totalSelectedCost) }}</span>
          </div>
          <div class="budget-stat">
            <span class="budget-stat-label">Remaining Budget</span>
            <span
              class="budget-stat-value"
              :class="remainingBudget < 0 ? 'over-budget' : 'under-budget'"
            >{{ formatCurrency(remainingBudget) }}</span>
          </div>
        </div>
      </div>
    </div>

    <div v-if="successMessage" class="success-banner">
      {{ successMessage }}
    </div>

    <div v-if="loading" class="loading">Loading...</div>
    <div v-else-if="error" class="error">{{ error }}</div>
    <div v-else>
      <div class="card">
        <div class="card-header">
          <h3 class="card-title">
            Restocking Recommendations ({{ recommendations.length }})
          </h3>
          <div class="table-actions">
            <button class="btn-link" @click="selectAll">Select All</button>
            <span class="divider">|</span>
            <button class="btn-link" @click="deselectAll">Deselect All</button>
          </div>
        </div>

        <div v-if="recommendations.length === 0" class="empty-state">
          No recommendations available for the selected budget. Try increasing the budget.
        </div>

        <div v-else class="table-container">
          <table class="restocking-table">
            <thead>
              <tr>
                <th class="col-check"></th>
                <th class="col-sku">Item SKU</th>
                <th class="col-name">Item Name</th>
                <th class="col-category">Category</th>
                <th class="col-gap">Demand Gap</th>
                <th class="col-unit-cost">Unit Cost</th>
                <th class="col-total-cost">Total Cost</th>
                <th class="col-trend">Trend</th>
                <th class="col-lead">Lead Time</th>
              </tr>
            </thead>
            <tbody>
              <tr
                v-for="item in recommendations"
                :key="item.forecast_id"
                :class="{ 'row-selected': isSelected(item.forecast_id), 'row-deselected': !isSelected(item.forecast_id) }"
              >
                <td class="col-check">
                  <input
                    type="checkbox"
                    :checked="isSelected(item.forecast_id)"
                    @change="toggleSelection(item)"
                    class="row-checkbox"
                  />
                </td>
                <td class="col-sku"><strong>{{ item.item_sku }}</strong></td>
                <td class="col-name">{{ item.item_name }}</td>
                <td class="col-category">{{ item.category }}</td>
                <td class="col-gap">
                  <span class="demand-gap">+{{ item.demand_gap.toLocaleString() }}</span>
                </td>
                <td class="col-unit-cost">{{ formatCurrency(item.unit_cost) }}</td>
                <td class="col-total-cost"><strong>{{ formatCurrency(item.total_cost) }}</strong></td>
                <td class="col-trend">
                  <span :class="['badge', getTrendBadgeClass(item.trend)]">
                    {{ item.trend }}
                  </span>
                </td>
                <td class="col-lead">{{ item.lead_time }}</td>
              </tr>
            </tbody>
            <tfoot>
              <tr class="summary-row">
                <td></td>
                <td colspan="3" class="summary-label">
                  {{ selectedItems.length }} item{{ selectedItems.length !== 1 ? 's' : '' }} selected
                </td>
                <td></td>
                <td class="summary-total-label">Total:</td>
                <td class="summary-total-value"><strong>{{ formatCurrency(totalSelectedCost) }}</strong></td>
                <td colspan="2"></td>
              </tr>
            </tfoot>
          </table>
        </div>
      </div>

      <div class="order-actions">
        <div class="order-info" v-if="selectedItems.length > 0">
          <span>{{ selectedItems.length }} item{{ selectedItems.length !== 1 ? 's' : '' }} ready to order &mdash; Total: {{ formatCurrency(totalSelectedCost) }}</span>
        </div>
        <button
          class="btn-place-order"
          :disabled="selectedItems.length === 0 || submitting"
          @click="placeOrder"
        >
          <span v-if="submitting">Placing Order...</span>
          <span v-else>Place Restocking Order</span>
        </button>
      </div>

      <div v-if="submitError" class="error">{{ submitError }}</div>
    </div>
  </div>
</template>

<script>
import { ref, computed, onMounted, onBeforeUnmount } from 'vue'
import { api } from '../api'
import { useI18n } from '../composables/useI18n'

export default {
  name: 'Restocking',
  setup() {
    const { t } = useI18n()

    const budget = ref(10000)
    const recommendations = ref([])
    const selectedIds = ref(new Set())
    const loading = ref(false)
    const error = ref(null)
    const submitting = ref(false)
    const submitError = ref(null)
    const successMessage = ref(null)

    let debounceTimer = null

    const loadRecommendations = async () => {
      loading.value = true
      error.value = null
      try {
        const data = await api.getRestockingRecommendations(budget.value)
        recommendations.value = data
        // Select all by default
        selectedIds.value = new Set(data.map(item => item.forecast_id))
      } catch (err) {
        error.value = 'Failed to load restocking recommendations: ' + err.message
      } finally {
        loading.value = false
      }
    }

    const onBudgetInput = () => {
      clearTimeout(debounceTimer)
      debounceTimer = setTimeout(() => {
        loadRecommendations()
      }, 300)
    }

    const isSelected = (forecastId) => {
      return selectedIds.value.has(forecastId)
    }

    const toggleSelection = (item) => {
      const next = new Set(selectedIds.value)
      if (next.has(item.forecast_id)) {
        next.delete(item.forecast_id)
      } else {
        next.add(item.forecast_id)
      }
      selectedIds.value = next
    }

    const selectAll = () => {
      selectedIds.value = new Set(recommendations.value.map(item => item.forecast_id))
    }

    const deselectAll = () => {
      selectedIds.value = new Set()
    }

    const selectedItems = computed(() => {
      return recommendations.value.filter(item => selectedIds.value.has(item.forecast_id))
    })

    const totalSelectedCost = computed(() => {
      return selectedItems.value.reduce((sum, item) => sum + item.total_cost, 0)
    })

    const remainingBudget = computed(() => {
      return budget.value - totalSelectedCost.value
    })

    const getTrendBadgeClass = (trend) => {
      const map = {
        increasing: 'success',
        stable: 'info',
        decreasing: 'warning'
      }
      return map[trend] || 'info'
    }

    const formatCurrency = (value) => {
      return '$' + value.toLocaleString('en-US', { minimumFractionDigits: 0, maximumFractionDigits: 2 })
    }

    const placeOrder = async () => {
      if (selectedItems.value.length === 0) return
      submitting.value = true
      submitError.value = null
      successMessage.value = null
      try {
        const orderData = {
          items: selectedItems.value.map(item => ({
            item_sku: item.item_sku,
            item_name: item.item_name,
            quantity: item.demand_gap,
            unit_cost: item.unit_cost
          })),
          total_budget: totalSelectedCost.value
        }
        await api.submitRestockingOrder(orderData)
        successMessage.value = 'Restocking order placed successfully. Recommendations have been refreshed.'
        await loadRecommendations()
      } catch (err) {
        submitError.value = 'Failed to place restocking order: ' + err.message
      } finally {
        submitting.value = false
      }
    }

    onMounted(() => {
      loadRecommendations()
    })

    onBeforeUnmount(() => {
      clearTimeout(debounceTimer)
    })

    return {
      t,
      budget,
      recommendations,
      selectedItems,
      totalSelectedCost,
      remainingBudget,
      loading,
      error,
      submitting,
      submitError,
      successMessage,
      onBudgetInput,
      isSelected,
      toggleSelection,
      selectAll,
      deselectAll,
      getTrendBadgeClass,
      formatCurrency,
      placeOrder
    }
  }
}
</script>

<style scoped>
.restocking {
  /* inherits main-content padding from App.vue */
}

/* Budget card */
.budget-card {
  margin-bottom: 1.25rem;
}

.budget-display {
  display: flex;
  align-items: center;
  gap: 0.5rem;
}

.budget-label {
  font-size: 0.875rem;
  color: #64748b;
  font-weight: 500;
}

.budget-value {
  font-size: 1.375rem;
  font-weight: 700;
  color: #0f172a;
  letter-spacing: -0.025em;
}

.budget-slider-section {
  display: flex;
  flex-direction: column;
  gap: 1rem;
}

.slider-row {
  display: flex;
  align-items: center;
  gap: 1rem;
}

.slider-bound {
  font-size: 0.813rem;
  color: #64748b;
  font-weight: 500;
  white-space: nowrap;
  min-width: 52px;
}

.slider-bound:last-child {
  text-align: right;
}

.budget-slider {
  flex: 1;
  -webkit-appearance: none;
  appearance: none;
  height: 6px;
  border-radius: 3px;
  background: #e2e8f0;
  outline: none;
  cursor: pointer;
  position: relative;
}

.budget-slider::-webkit-slider-runnable-track {
  height: 6px;
  border-radius: 3px;
  background: #e2e8f0;
}

.budget-slider::-webkit-slider-thumb {
  -webkit-appearance: none;
  appearance: none;
  width: 20px;
  height: 20px;
  border-radius: 50%;
  background: #3b82f6;
  cursor: pointer;
  border: 2px solid #fff;
  box-shadow: 0 0 0 1px #3b82f6, 0 2px 4px rgba(59, 130, 246, 0.3);
  margin-top: -7px;
  transition: box-shadow 0.15s ease;
}

.budget-slider::-webkit-slider-thumb:hover {
  box-shadow: 0 0 0 1px #2563eb, 0 2px 8px rgba(59, 130, 246, 0.5);
}

.budget-slider::-moz-range-thumb {
  width: 20px;
  height: 20px;
  border-radius: 50%;
  background: #3b82f6;
  cursor: pointer;
  border: 2px solid #fff;
  box-shadow: 0 0 0 1px #3b82f6;
}

.budget-slider::-moz-range-track {
  height: 6px;
  border-radius: 3px;
  background: #e2e8f0;
}

.budget-summary {
  display: flex;
  gap: 2rem;
  padding: 0.875rem 1rem;
  background: #f8fafc;
  border-radius: 8px;
  border: 1px solid #e2e8f0;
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
  font-size: 1.125rem;
  font-weight: 700;
  color: #0f172a;
}

.budget-stat-value.over-budget {
  color: #dc2626;
}

.budget-stat-value.under-budget {
  color: #059669;
}

/* Success banner */
.success-banner {
  background: #d1fae5;
  border: 1px solid #6ee7b7;
  color: #065f46;
  padding: 0.875rem 1rem;
  border-radius: 8px;
  margin-bottom: 1.25rem;
  font-size: 0.938rem;
  font-weight: 500;
}

/* Table actions */
.table-actions {
  display: flex;
  align-items: center;
  gap: 0.5rem;
}

.btn-link {
  background: none;
  border: none;
  color: #3b82f6;
  font-size: 0.875rem;
  font-weight: 500;
  cursor: pointer;
  padding: 0.25rem 0.375rem;
  border-radius: 4px;
  transition: background 0.15s ease, color 0.15s ease;
}

.btn-link:hover {
  background: #eff6ff;
  color: #2563eb;
}

.divider {
  color: #e2e8f0;
  font-size: 0.875rem;
}

/* Empty state */
.empty-state {
  text-align: center;
  padding: 2.5rem;
  color: #64748b;
  font-size: 0.938rem;
}

/* Restocking table */
.restocking-table {
  table-layout: fixed;
  width: 100%;
}

.col-check {
  width: 40px;
}

.col-sku {
  width: 110px;
}

.col-name {
  width: 200px;
}

.col-category {
  width: 130px;
}

.col-gap {
  width: 110px;
}

.col-unit-cost {
  width: 100px;
}

.col-total-cost {
  width: 110px;
}

.col-trend {
  width: 110px;
}

.col-lead {
  width: 110px;
}

.row-checkbox {
  cursor: pointer;
  width: 16px;
  height: 16px;
  accent-color: #3b82f6;
}

.row-selected {
  background-color: #f0f9ff;
}

.row-selected:hover {
  background-color: #e0f2fe !important;
}

.row-deselected {
  opacity: 0.55;
}

.demand-gap {
  font-weight: 600;
  color: #2563eb;
}

/* Summary footer row */
.summary-row {
  background: #f8fafc;
  border-top: 2px solid #e2e8f0;
}

.summary-row td {
  padding: 0.75rem 0.75rem;
  font-size: 0.875rem;
}

.summary-label {
  font-weight: 600;
  color: #0f172a;
}

.summary-total-label {
  font-weight: 600;
  color: #64748b;
  text-transform: uppercase;
  font-size: 0.75rem;
  letter-spacing: 0.05em;
}

.summary-total-value {
  color: #0f172a;
  font-size: 0.938rem;
}

/* Order actions bar */
.order-actions {
  display: flex;
  align-items: center;
  justify-content: flex-end;
  gap: 1.5rem;
  margin-top: 1.5rem;
  padding-top: 1.5rem;
  border-top: 1px solid #e2e8f0;
}

.order-info {
  font-size: 0.875rem;
  color: #64748b;
  font-weight: 500;
}

.btn-place-order {
  background: #3b82f6;
  color: #fff;
  border: none;
  border-radius: 8px;
  padding: 0.75rem 1.75rem;
  font-size: 0.938rem;
  font-weight: 600;
  cursor: pointer;
  letter-spacing: -0.01em;
  transition: background 0.15s ease, box-shadow 0.15s ease, opacity 0.15s ease;
  box-shadow: 0 1px 3px rgba(59, 130, 246, 0.25);
}

.btn-place-order:hover:not(:disabled) {
  background: #2563eb;
  box-shadow: 0 4px 12px rgba(59, 130, 246, 0.35);
}

.btn-place-order:disabled {
  opacity: 0.45;
  cursor: not-allowed;
}
</style>
