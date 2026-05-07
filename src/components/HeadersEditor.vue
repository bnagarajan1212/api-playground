<template>
  <div class="headers-editor">
    <div class="rows">
      <div
        v-for="(header, i) in headers"
        :key="header.id"
        class="header-row"
        :class="{ disabled: !header.enabled }"
      >
        <button
          class="toggle-btn"
          :class="{ active: header.enabled }"
          @click="toggle(i)"
          :title="header.enabled ? 'Disable' : 'Enable'"
        >
          <span class="toggle-dot"></span>
        </button>
        <input
          class="key-input"
          v-model="header.key"
          placeholder="Header name"
          spellcheck="false"
          @input="emitChange"
        />
        <span class="sep">:</span>
        <input
          class="val-input"
          v-model="header.value"
          placeholder="Value"
          spellcheck="false"
          @input="emitChange"
        />
        <button class="del-btn" @click="remove(i)" title="Remove">
          <svg width="12" height="12" viewBox="0 0 12 12" fill="none">
            <path d="M2 2l8 8M10 2l-8 8" stroke="currentColor" stroke-width="1.5" stroke-linecap="round"/>
          </svg>
        </button>
      </div>
      <div v-if="headers.length === 0" class="no-rows">
        No headers — click Add to start
      </div>
    </div>
    <div class="editor-footer">
      <button class="add-btn" @click="addRow">+ Add header</button>
      <button class="preset-btn" @click="addPreset('json')" title="Add JSON content type">
        + JSON Content-Type
      </button>
      <button class="preset-btn" @click="addPreset('auth')" title="Add Authorization header">
        + Auth Bearer
      </button>
    </div>
  </div>
</template>

<script setup>
import { ref, watch } from 'vue'

const props = defineProps({
  modelValue: { type: Array, default: () => [] }
})
const emit = defineEmits(['update:modelValue'])

const headers = ref(props.modelValue.map(h => ({ ...h, id: Math.random() })))

watch(() => props.modelValue, (val) => {
  headers.value = val.map(h => ({ ...h, id: h.id ?? Math.random() }))
}, { deep: true })

const emitChange = () => {
  emit('update:modelValue', headers.value.map(({ id, ...rest }) => rest))
}

const addRow = () => {
  headers.value.push({ id: Math.random(), key: '', value: '', enabled: true })
  emitChange()
}

const remove = (i) => {
  headers.value.splice(i, 1)
  emitChange()
}

const toggle = (i) => {
  headers.value[i].enabled = !headers.value[i].enabled
  emitChange()
}

const addPreset = (type) => {
  const presets = {
    json: { key: 'Content-Type', value: 'application/json', enabled: true },
    auth: { key: 'Authorization', value: 'Bearer YOUR_TOKEN_HERE', enabled: true },
  }
  headers.value.push({ ...presets[type], id: Math.random() })
  emitChange()
}
</script>

<style scoped>
.headers-editor { display: flex; flex-direction: column; }

.rows { display: flex; flex-direction: column; }

.header-row {
  display: flex;
  align-items: center;
  gap: 6px;
  padding: 6px 14px;
  border-bottom: 1px solid var(--border);
  transition: background 0.1s;
}
.header-row:hover { background: var(--surface-2); }
.header-row.disabled { opacity: 0.4; }

.toggle-btn {
  width: 16px; height: 16px;
  border-radius: 50%;
  background: var(--surface-3);
  border: 1px solid var(--border-2);
  display: flex; align-items: center; justify-content: center;
  flex-shrink: 0;
  transition: background 0.15s, border-color 0.15s;
}
.toggle-btn.active {
  background: var(--green-dim);
  border-color: rgba(74,222,128,0.4);
}
.toggle-dot {
  width: 6px; height: 6px;
  border-radius: 50%;
  background: var(--text-3);
  transition: background 0.15s;
}
.toggle-btn.active .toggle-dot { background: var(--green); }

.key-input, .val-input {
  background: transparent;
  border: none;
  outline: none;
  font-family: var(--mono);
  font-size: 12px;
  color: var(--text);
  padding: 4px 0;
}
.key-input { width: 180px; flex-shrink: 0; color: var(--blue); }
.val-input { flex: 1; color: var(--text); }
.key-input::placeholder, .val-input::placeholder { color: var(--text-3); }

.sep { color: var(--text-3); font-family: var(--mono); font-size: 13px; }

.del-btn {
  background: none; border: none;
  color: var(--text-3);
  display: flex; align-items: center; justify-content: center;
  padding: 2px;
  border-radius: 3px;
  transition: color 0.15s, background 0.15s;
}
.del-btn:hover { color: var(--red); background: var(--red-dim); }

.no-rows {
  padding: 20px 16px;
  font-size: 12px;
  color: var(--text-3);
  font-family: var(--mono);
}

.editor-footer {
  display: flex;
  gap: 8px;
  padding: 10px 14px;
}
.add-btn, .preset-btn {
  font-size: 11px;
  font-family: var(--mono);
  background: none;
  border: 1px solid var(--border-2);
  border-radius: 5px;
  padding: 4px 10px;
  color: var(--text-2);
  transition: all 0.15s;
}
.add-btn:hover { color: var(--green); border-color: rgba(74,222,128,0.3); background: var(--green-dim); }
.preset-btn:hover { color: var(--text); border-color: var(--border-2); background: var(--surface-3); }
</style>
