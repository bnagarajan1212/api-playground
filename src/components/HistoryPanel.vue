<template>
  <div class="history-panel">
    <div class="history-header">
      <span class="h-title">History</span>
      <div class="h-actions">
        <span class="h-count">{{ items.length }} requests</span>
        <button class="clear-btn" v-if="items.length" @click="$emit('clear')">Clear all</button>
      </div>
    </div>

    <div v-if="items.length === 0" class="empty">
      <svg width="24" height="24" viewBox="0 0 24 24" fill="none" style="opacity:0.3">
        <circle cx="12" cy="12" r="9" stroke="currentColor" stroke-width="1.5"/>
        <path d="M12 7v5l3 3" stroke="currentColor" stroke-width="1.5" stroke-linecap="round"/>
      </svg>
      <p>No history yet</p>
    </div>

    <div v-else class="history-list">
      <div
        v-for="item in items"
        :key="item.id"
        class="history-item"
        :class="{ active: activeId === item.id }"
        @click="$emit('load', item)"
      >
        <div class="item-top">
          <MethodBadge :method="item.method" />
          <span class="item-status" :class="getStatusClass(item.statusCode)">
            {{ item.statusCode }}
          </span>
          <span class="item-time">{{ item.time }}ms</span>
          <button class="item-del" @click.stop="$emit('delete', item.id)" title="Delete">×</button>
        </div>
        <div class="item-url">{{ shortenUrl(item.url) }}</div>
        <div class="item-date">{{ item.timestamp }}</div>
      </div>
    </div>
  </div>
</template>

<script setup>
import MethodBadge from './MethodBadge.vue'

defineProps({
  items:    { type: Array,  default: () => [] },
  activeId: { type: String, default: null },
})
defineEmits(['load', 'delete', 'clear'])

const getStatusClass = (code) => {
  if (!code) return 'status-unknown'
  if (code >= 200 && code < 300) return 'status-ok'
  if (code >= 400 && code < 500) return 'status-warn'
  return 'status-err'
}

const shortenUrl = (url) => {
  try {
    const u = new URL(url)
    const path = u.pathname + u.search
    return (u.hostname + (path.length > 28 ? path.slice(0, 28) + '…' : path))
  } catch {
    return url.length > 40 ? url.slice(0, 40) + '…' : url
  }
}
</script>

<style scoped>
.history-panel {
  display: flex;
  flex-direction: column;
  height: 100%;
  background: var(--surface);
  border-right: 1px solid var(--border);
}

.history-header {
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 12px 14px;
  border-bottom: 1px solid var(--border);
  background: var(--surface-2);
  flex-shrink: 0;
}
.h-title {
  font-size: 11px;
  font-weight: 500;
  text-transform: uppercase;
  letter-spacing: 0.1em;
  color: var(--text-2);
}
.h-actions { display: flex; align-items: center; gap: 8px; }
.h-count { font-family: var(--mono); font-size: 11px; color: var(--text-3); }
.clear-btn {
  font-family: var(--mono); font-size: 10px;
  background: none; border: 1px solid var(--border-2);
  border-radius: 4px; padding: 2px 7px; color: var(--red);
  transition: all 0.15s;
}
.clear-btn:hover { background: var(--red-dim); }

.empty {
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  gap: 8px;
  padding: 40px 16px;
  color: var(--text-3);
  font-family: var(--mono);
  font-size: 11px;
}

.history-list { overflow-y: auto; flex: 1; }

.history-item {
  padding: 10px 14px;
  border-bottom: 1px solid var(--border);
  cursor: pointer;
  transition: background 0.12s;
}
.history-item:hover   { background: var(--surface-2); }
.history-item.active  { background: var(--green-dim); border-left: 2px solid var(--green); }

.item-top {
  display: flex;
  align-items: center;
  gap: 6px;
  margin-bottom: 4px;
}
.item-status {
  font-family: var(--mono);
  font-size: 11px;
  font-weight: 500;
}
.status-ok      { color: var(--green); }
.status-warn    { color: var(--yellow); }
.status-err     { color: var(--red); }
.status-unknown { color: var(--text-3); }

.item-time {
  font-family: var(--mono);
  font-size: 10px;
  color: var(--text-3);
  margin-left: auto;
}
.item-del {
  background: none; border: none;
  color: var(--text-3); font-size: 14px; line-height: 1;
  padding: 0 2px; border-radius: 3px;
  transition: color 0.15s, background 0.15s;
}
.item-del:hover { color: var(--red); background: var(--red-dim); }

.item-url {
  font-family: var(--mono);
  font-size: 11px;
  color: var(--text-2);
  word-break: break-all;
  margin-bottom: 3px;
}
.item-date {
  font-size: 10px;
  color: var(--text-3);
  font-family: var(--mono);
}
</style>
