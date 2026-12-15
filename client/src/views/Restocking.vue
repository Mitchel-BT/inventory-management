<template>
  <div class="restocking">
    <div class="page-header">
      <h2>{{ t('restocking.title') }}</h2>
      <p>{{ t('restocking.description') }}</p>
    </div>

    <div v-if="loading" class="loading">{{ t('common.loading') }}</div>
    <div v-else-if="error" class="error">{{ error }}</div>
    <div v-else>
      <!-- Stats cards -->
      <div class="stats-grid">
        <div class="stat-card info">
          <div class="stat-label">{{ t('restocking.stats.budgetRemaining') }}</div>
          <div class="stat-value">{{ currencySymbol }}{{ budgetRemaining.toLocaleString() }}</div>
        </div>
        <div class="stat-card warning">
          <div class="stat-label">{{ t('restocking.stats.itemsToRestock') }}</div>
          <div class="stat-value">{{ recommendations.length }}</div>
        </div>
        <div class="stat-card success">
          <div class="stat-label">{{ t('restocking.stats.totalCost') }}</div>
          <div class="stat-value">{{ currencySymbol }}{{ totalCost.toLocaleString() }}</div>
        </div>
      </div>

      <!-- Budget slider -->
      <div class="card">
        <div class="card-header">
          <h3 class="card-title">{{ t('restocking.budget.title') }}</h3>
          <span class="budget-display">{{ currencySymbol }}{{ budget.toLocaleString() }}</span>
        </div>
        <div class="slider-wrapper">
          <span class="slider-label">{{ currencySymbol }}0</span>
          <input
            type="range"
            v-model.number="budget"
            min="0"
            max="50000"
            step="500"
            class="budget-slider"
          />
          <span class="slider-label">{{ currencySymbol }}50,000</span>
        </div>
      </div>

      <!-- Recommendations table -->
      <div class="card">
        <div class="card-header">
          <h3 class="card-title">{{ t('restocking.table.title') }} ({{ recommendations.length }})</h3>
          <button
            class="place-order-btn"
            :disabled="recommendations.length === 0 || submitting"
            @click="placeOrder"
          >
            {{ submitting ? t('restocking.order.submitting') : t('restocking.order.placeOrder') }}
          </button>
        </div>

        <!-- Success message -->
        <div v-if="successMessage" class="success-banner">
          {{ successMessage }}
        </div>

        <!-- Empty state -->
        <div v-if="recommendations.length === 0" class="empty-state">
          {{ t('restocking.empty') }}
        </div>

        <div v-else class="table-container">
          <table>
            <thead>
              <tr>
                <th>{{ t('restocking.table.sku') }}</th>
                <th>{{ t('restocking.table.itemName') }}</th>
                <th>{{ t('restocking.table.trend') }}</th>
                <th>{{ t('restocking.table.demandGap') }}</th>
                <th>{{ t('restocking.table.qtyToOrder') }}</th>
                <th>{{ t('restocking.table.unitCost') }}</th>
                <th>{{ t('restocking.table.lineCost') }}</th>
              </tr>
            </thead>
            <tbody>
              <tr v-for="item in recommendations" :key="item.sku">
                <td><strong>{{ item.sku }}</strong></td>
                <td>{{ item.name }}</td>
                <td>
                  <span :class="['badge', item.trend]">
                    {{ t(`trends.${item.trend}`) }}
                  </span>
                </td>
                <td>{{ item.demandGap }}</td>
                <td>
                  {{ item.qtyToOrder }}
                  <span v-if="item.isPartial" class="badge-partial">{{ t('restocking.table.partial') }}</span>
                </td>
                <td>{{ currencySymbol }}{{ item.unitCost.toLocaleString() }}</td>
                <td><strong>{{ currencySymbol }}{{ item.lineCost.toLocaleString() }}</strong></td>
              </tr>
            </tbody>
          </table>
        </div>
      </div>
    </div>
  </div>
</template>

<script>
import { ref, computed, watch, onMounted } from 'vue'
import { api } from '../api'
import { useFilters } from '../composables/useFilters'
import { useI18n } from '../composables/useI18n'

export default {
  name: 'Restocking',
  setup() {
    const { t, currentCurrency } = useI18n()
    const { selectedLocation, selectedCategory, getCurrentFilters } = useFilters()

    const loading = ref(true)
    const error = ref(null)
    const submitting = ref(false)
    const successMessage = ref(null)

    const allForecasts = ref([])
    const inventoryItems = ref([])
    // Budget in base currency units (USD)
    const budget = ref(10000)

    const currencySymbol = computed(() => {
      return currentCurrency.value === 'JPY' ? '¥' : '$'
    })

    // Map SKU -> unit_cost from loaded inventory
    const skuCostMap = computed(() => {
      const map = {}
      for (const item of inventoryItems.value) {
        map[item.sku] = item.unit_cost
      }
      return map
    })

    // Filter forecasts by warehouse/category via matching inventory SKUs
    const forecasts = computed(() => {
      if (selectedLocation.value === 'all' && selectedCategory.value === 'all') {
        return allForecasts.value
      }
      const validSkus = new Set(inventoryItems.value.map(item => item.sku))
      return allForecasts.value.filter(f => validSkus.has(f.item_sku))
    })

    // Trend priority for sorting: increasing first, then stable, then decreasing
    const trendPriority = { increasing: 0, stable: 1, decreasing: 2 }

    const recommendations = computed(() => {
      let remainingBudget = budget.value
      const result = []

      // Build candidate list: only items with positive demand gap
      const candidates = []
      for (const forecast of forecasts.value) {
        const demandGap = forecast.forecasted_demand - forecast.current_demand
        if (demandGap <= 0) continue

        const unitCost = skuCostMap.value[forecast.item_sku]
        // Skip items with no known cost (can't calculate affordability)
        if (unitCost == null || unitCost <= 0) continue

        candidates.push({
          sku: forecast.item_sku,
          name: forecast.item_name,
          trend: forecast.trend,
          demandGap,
          unitCost
        })
      }

      // Sort by trend priority asc, then by demand gap desc
      candidates.sort((a, b) => {
        const trendDiff = (trendPriority[a.trend] ?? 1) - (trendPriority[b.trend] ?? 1)
        if (trendDiff !== 0) return trendDiff
        return b.demandGap - a.demandGap
      })

      // Greedy fill within budget
      for (const candidate of candidates) {
        if (remainingBudget <= 0) break

        const maxAffordableQty = Math.floor(remainingBudget / candidate.unitCost)
        const qtyToOrder = Math.min(candidate.demandGap, maxAffordableQty)

        if (qtyToOrder <= 0) continue

        const lineCost = qtyToOrder * candidate.unitCost
        remainingBudget -= lineCost

        result.push({
          sku: candidate.sku,
          name: candidate.name,
          trend: candidate.trend,
          demandGap: candidate.demandGap,
          qtyToOrder,
          unitCost: candidate.unitCost,
          lineCost,
          // isPartial: true when we couldn't afford the full demand gap
          isPartial: qtyToOrder < candidate.demandGap
        })
      }

      return result
    })

    const totalCost = computed(() => {
      return recommendations.value.reduce((sum, item) => sum + item.lineCost, 0)
    })

    const budgetRemaining = computed(() => {
      return budget.value - totalCost.value
    })

    const loadData = async () => {
      try {
        loading.value = true
        error.value = null
        const filters = getCurrentFilters()

        const [forecastsData, inventoryData] = await Promise.all([
          api.getDemandForecasts(),
          api.getInventory({
            warehouse: filters.warehouse,
            category: filters.category
          })
        ])

        allForecasts.value = forecastsData
        inventoryItems.value = inventoryData
      } catch (err) {
        error.value = 'Failed to load restocking data: ' + err.message
      } finally {
        loading.value = false
      }
    }

    watch([selectedLocation, selectedCategory], () => {
      loadData()
    })

    const placeOrder = async () => {
      if (recommendations.value.length === 0 || submitting.value) return

      submitting.value = true
      successMessage.value = null

      try {
        const orderPayload = {
          items: recommendations.value.map(item => ({
            sku: item.sku,
            name: item.name,
            quantity: item.qtyToOrder,
            unit_cost: item.unitCost
          })),
          total_budget: budget.value
        }

        const response = await api.submitRestockingOrder(orderPayload)
        successMessage.value = t('restocking.order.success', { orderNumber: response.order_number })
      } catch (err) {
        error.value = 'Failed to submit restocking order: ' + err.message
      } finally {
        submitting.value = false
      }
    }

    onMounted(loadData)

    return {
      t,
      loading,
      error,
      submitting,
      successMessage,
      budget,
      currencySymbol,
      recommendations,
      totalCost,
      budgetRemaining,
      placeOrder
    }
  }
}
</script>

<style scoped>
.restocking {
  padding: 0;
}

.budget-display {
  font-size: 1.25rem;
  font-weight: 700;
  color: #0f172a;
}

.slider-wrapper {
  display: flex;
  align-items: center;
  gap: 1rem;
  padding: 0.5rem 0;
}

.slider-label {
  font-size: 0.813rem;
  color: #64748b;
  font-weight: 500;
  flex-shrink: 0;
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
  box-shadow: 0 1px 4px rgba(0, 0, 0, 0.2);
  transition: background 0.2s;
}

.budget-slider::-webkit-slider-thumb:hover {
  background: #1d4ed8;
}

.budget-slider::-moz-range-thumb {
  width: 20px;
  height: 20px;
  border-radius: 50%;
  background: #2563eb;
  cursor: pointer;
  border: 2px solid white;
  box-shadow: 0 1px 4px rgba(0, 0, 0, 0.2);
}

.place-order-btn {
  padding: 0.5rem 1.25rem;
  background: #2563eb;
  color: white;
  border: none;
  border-radius: 6px;
  font-size: 0.875rem;
  font-weight: 600;
  cursor: pointer;
  transition: background 0.2s, opacity 0.2s;
}

.place-order-btn:hover:not(:disabled) {
  background: #1d4ed8;
}

.place-order-btn:disabled {
  opacity: 0.5;
  cursor: not-allowed;
}

.success-banner {
  background: #d1fae5;
  border: 1px solid #6ee7b7;
  color: #065f46;
  padding: 0.75rem 1rem;
  border-radius: 6px;
  margin-bottom: 1rem;
  font-size: 0.875rem;
  font-weight: 500;
}

.empty-state {
  text-align: center;
  padding: 3rem;
  color: #64748b;
  font-size: 0.938rem;
}

.badge-partial {
  display: inline-block;
  margin-left: 0.5rem;
  padding: 0.125rem 0.5rem;
  border-radius: 4px;
  font-size: 0.688rem;
  font-weight: 600;
  background: #fef9c3;
  color: #854d0e;
  text-transform: uppercase;
  letter-spacing: 0.025em;
  vertical-align: middle;
}
</style>
