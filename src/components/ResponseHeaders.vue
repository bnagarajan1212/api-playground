<template>
  <div class="resp-headers">
    <div v-if="headers.length === 0" class="empty">
      No response headers yet
    </div>
    <div v-else>
      <div class="header-search">
        <input
          v-model="search"
          class="search-input"
          placeholder="Filter headers..."
          spellcheck="false"
        />
        <span class="count">{{ filtered.length }} / {{ headers.length }}</span>
      </div>
      <div class="header-list">
        <div
          v-for="h in filtered"
          :key="h.key"
          class="header-item"
          :class="getHeaderClass(h.key)"
        >
          <span class="h-key">{{ h.key }}</span>
          <span class="h-val">{{ h.value }}</span>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, computed } from 'vue'

const props = defineProps({
  headers: { type: Array, default: () => [] }
})

const search = ref('')

const filtered = computed(() =>
  search.value
    ? props.headers.filter(h =>
        h.key.toLowerCase().includes(search.value.toLowerCase()) ||
        h.value.toLowerCase().includes(search.value.toLowerCase())
      )
    : props.headers
)

const IMPORTANT_HEADERS = ['content-type', 'authorization', 'cache-control', 'access-control-allow-origin', 'x-ratelimit-remaining']
const CORS_HEADERS = ['access-control-allow-origin', 'access-control-allow-methods', 'access-control-allow-headers', 'access-control-allow-credentials']

const getHeaderClass = (key) => {
  const k = key.toLowerCase()
  if (CORS_HEADERS.includes(k)) return 'cors'
  if (IMPORTANT_HEADERS.includes(k)) return 'important'
  return ''
}
</script>

<style scoped>
.resp-headers { padding: 0; }

.empty {
  padding: 24px 16px;
  font-size: 12px;
  color: var(--text-3);
  font-family: var(--mono);
}

.header-search {
  display: flex;
  align-items: center;
  gap: 10px;
  padding: 8px 14px;
  border-bottom: 1px solid var(--border);
  background: var(--surface-2);
}

.search-input {
  flex: 1;
  background: var(--surface-3);
  border: 1px solid var(--border-2);
  border-radius: 5px;
  padding: 4px 10px;
  font-family: var(--mono);
  font-size: 11.5px;
  color: var(--text);
  outline: none;
}
.search-input::placeholder { color: var(--text-3); }

.count {
  font-family: var(--mono);
  font-size: 11px;
  color: var(--text-3);
  white-space: nowrap;
}

.header-list { display: flex; flex-direction: column; }

.header-item {
  display: flex;
  gap: 0;
  padding: 6px 14px;
  border-bottom: 1px solid var(--border);
  transition: background 0.1s;
}
.header-item:hover { background: var(--surface-2); }
.header-item:last-child { border-bottom: none; }

.header-item.important .h-key { color: var(--cyan); }
.header-item.cors .h-key { color: var(--yellow); }

.h-key {
  font-family: var(--mono);
  font-size: 12px;
  color: var(--blue);
  min-width: 220px;
  flex-shrink: 0;
  word-break: break-all;
}
.h-val {
  font-family: var(--mono);
  font-size: 12px;
  color: var(--text-2);
  flex: 1;
  word-break: break-all;
  line-height: 1.5;
}
</style>
