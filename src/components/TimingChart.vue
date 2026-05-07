<template>
  <div class="timing-chart">
    <div class="chart-header">
      <span class="chart-title">Response times</span>
      <div class="chart-stats">
        <span class="stat"><span class="stat-label">avg</span>{{ avg }}ms</span>
        <span class="stat"><span class="stat-label">min</span>{{ min }}ms</span>
        <span class="stat"><span class="stat-label">max</span>{{ max }}ms</span>
      </div>
    </div>
    <div class="bars" ref="barsEl">
      <div
        v-for="(item, i) in items"
        :key="i"
        class="bar-wrap"
        :title="`${item.method} ${item.url}\n${item.time}ms · ${item.status}`"
      >
        <div
          class="bar"
          :style="{ height: barHeight(item.time) + '%', background: barColor(item.status) }"
        ></div>
        <div class="bar-label">{{ item.time }}</div>
      </div>
      <div v-if="items.length === 0" class="chart-empty">
        Send requests to see timing data
      </div>
    </div>

    <div class="chart-legend">
      <span class="legend-dot" style="background: #4ADE80"></span><span>2xx</span>
      <span class="legend-dot" style="background: #FACC15"></span><span>4xx</span>
      <span class="legend-dot" style="background: #F87171"></span><span>5xx / error</span>
    </div>
  </div>
</template>

<script setup>
import { computed } from 'vue'

const props = defineProps({
  items: { type: Array, default: () => [] }
})

const times = computed(() => props.items.map(i => i.time).filter(Boolean))
const avg   = computed(() => times.value.length ? Math.round(times.value.reduce((a, b) => a + b, 0) / times.value.length) : 0)
const min   = computed(() => times.value.length ? Math.min(...times.value) : 0)
const max   = computed(() => times.value.length ? Math.max(...times.value) : 0)

const barHeight = (time) => {
  if (!max.value || max.value === 0) return 10
  return Math.max(6, Math.round((time / max.value) * 100))
}

const barColor = (status) => {
  if (!status) return '#888'
  if (status >= 200 && status < 300) return '#4ADE80'
  if (status >= 400 && status < 500) return '#FACC15'
  return '#F87171'
}
</script>

<style scoped>
.timing-chart {
  padding: 14px 16px;
}

.chart-header {
  display: flex;
  align-items: center;
  justify-content: space-between;
  margin-bottom: 12px;
}
.chart-title {
  font-size: 11px;
  font-weight: 500;
  text-transform: uppercase;
  letter-spacing: 0.1em;
  color: var(--text-2);
}
.chart-stats { display: flex; gap: 12px; }
.stat {
  font-family: var(--mono);
  font-size: 11px;
  color: var(--text-2);
  display: flex;
  align-items: center;
  gap: 4px;
}
.stat-label {
  font-size: 9px;
  text-transform: uppercase;
  letter-spacing: 0.08em;
  color: var(--text-3);
}

.bars {
  display: flex;
  align-items: flex-end;
  gap: 4px;
  height: 72px;
  padding-bottom: 20px;
  position: relative;
  border-bottom: 1px solid var(--border);
}

.bar-wrap {
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: flex-end;
  flex: 1;
  max-width: 28px;
  height: 52px;
  position: relative;
  cursor: default;
}
.bar {
  width: 100%;
  max-width: 20px;
  border-radius: 3px 3px 0 0;
  transition: height 0.3s ease, background 0.2s;
  min-height: 3px;
}
.bar-wrap:hover .bar { opacity: 0.75; }
.bar-label {
  position: absolute;
  bottom: -18px;
  font-family: var(--mono);
  font-size: 9px;
  color: var(--text-3);
  white-space: nowrap;
}

.chart-empty {
  font-family: var(--mono);
  font-size: 11px;
  color: var(--text-3);
  position: absolute;
  left: 50%;
  top: 50%;
  transform: translate(-50%, -50%);
  white-space: nowrap;
}

.chart-legend {
  display: flex;
  align-items: center;
  gap: 12px;
  margin-top: 8px;
  font-size: 10px;
  color: var(--text-3);
  font-family: var(--mono);
}
.legend-dot {
  width: 7px;
  height: 7px;
  border-radius: 50%;
  display: inline-block;
}
</style>
