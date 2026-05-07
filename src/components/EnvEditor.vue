<template>
  <div class="env-editor">
    <div class="env-header">
      <span class="env-title">Environment variables</span>
      <span class="env-hint">Use <code>{{ ob }}VAR{{ cb }}</code> in URL and headers</span>
    </div>

    <div class="env-rows">
      <div v-for="(v, i) in vars" :key="v.id" class="env-row">
        <span class="env-brace">{{ ob }}</span>
        <input
          class="env-key"
          v-model="v.key"
          placeholder="VAR_NAME"
          spellcheck="false"
          @input="emitChange"
        />
        <span class="env-brace">}}</span>
        <span class="env-eq">=</span>
        <input
          class="env-val"
          v-model="v.value"
          :type="v.secret ? 'password' : 'text'"
          placeholder="value"
          spellcheck="false"
          @input="emitChange"
        />
        <button
          class="secret-btn"
          :class="{ active: v.secret }"
          @click="toggleSecret(i)"
          title="Toggle secret"
        >
          <svg width="12" height="12" viewBox="0 0 12 12" fill="none">
            <ellipse cx="6" cy="6" rx="5" ry="3.5" stroke="currentColor" stroke-width="1.2"/>
            <circle cx="6" cy="6" r="1.5" fill="currentColor"/>
            <line v-if="!v.secret" x1="1" y1="11" x2="11" y2="1" stroke="currentColor" stroke-width="1.2" stroke-linecap="round"/>
          </svg>
        </button>
        <button class="del-btn" @click="remove(i)">
          <svg width="10" height="10" viewBox="0 0 10 10" fill="none">
            <path d="M1 1l8 8M9 1L1 9" stroke="currentColor" stroke-width="1.4" stroke-linecap="round"/>
          </svg>
        </button>
      </div>
      <div v-if="vars.length === 0" class="env-empty">
        No variables yet — click Add to create one
      </div>
    </div>

    <div class="env-footer">
      <button class="add-btn" @click="addRow">+ Add variable</button>
      <button class="preset-btn" @click="addPreset('base_url')">+ BASE_URL</button>
      <button class="preset-btn" @click="addPreset('token')">+ API_TOKEN</button>
    </div>

    <div v-if="vars.some(v => v.key.trim())" class="env-preview">
      <span class="preview-label">Preview</span>
      <div v-for="v in vars.filter(x => x.key.trim())" :key="v.id" class="preview-row">
        <span class="preview-key">{{ ob + v.key + cb }}</span>
        <span class="preview-arrow">→</span>
        <span class="preview-val">{{ v.secret ? '••••••••' : (v.value || '(empty)') }}</span>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, watch } from 'vue'
const ob = '{{'; const cb = '}}'

const props = defineProps({ modelValue: { type: Array, default: () => [] } })
const emit  = defineEmits(['update:modelValue'])

const vars = ref(props.modelValue.map(v => ({ ...v, id: Math.random() })))

watch(() => props.modelValue, (val) => {
  vars.value = val.map(v => ({ ...v, id: v.id ?? Math.random() }))
}, { deep: true })

const emitChange = () => emit('update:modelValue', vars.value.map(({ id, ...rest }) => rest))

const addRow = () => {
  vars.value.push({ id: Math.random(), key: '', value: '', secret: false })
  emitChange()
}

const remove = (i) => { vars.value.splice(i, 1); emitChange() }

const toggleSecret = (i) => { vars.value[i].secret = !vars.value[i].secret; emitChange() }

const addPreset = (type) => {
  const presets = {
    base_url: { key: 'BASE_URL', value: 'https://jsonplaceholder.typicode.com', secret: false },
    token:    { key: 'API_TOKEN', value: '', secret: true },
  }
  vars.value.push({ ...presets[type], id: Math.random() })
  emitChange()
}
</script>

<style scoped>
.env-editor { display: flex; flex-direction: column; }

.env-header {
  display: flex; align-items: center; justify-content: space-between;
  padding: 10px 14px; border-bottom: 1px solid var(--border); background: var(--surface-2);
}
.env-title { font-size: 11px; font-weight: 500; text-transform: uppercase; letter-spacing: 0.1em; color: var(--text-2); }
.env-hint { font-family: var(--mono); font-size: 11px; color: var(--text-3); }
.env-hint code { color: var(--orange); background: var(--surface-3); padding: 1px 4px; border-radius: 3px; font-size: 11px; }

.env-rows { display: flex; flex-direction: column; }

.env-row {
  display: flex; align-items: center; gap: 4px;
  padding: 7px 14px; border-bottom: 1px solid var(--border); transition: background 0.1s;
}
.env-row:hover { background: var(--surface-2); }

.env-brace {
  font-family: var(--mono); font-size: 13px; color: var(--orange); flex-shrink: 0; font-weight: 500;
}
.env-key {
  width: 130px; flex-shrink: 0;
  background: none; border: none; outline: none;
  font-family: var(--mono); font-size: 12px; color: var(--orange);
  text-transform: uppercase; letter-spacing: 0.03em;
}
.env-key::placeholder { color: var(--text-3); text-transform: none; }
.env-eq { font-family: var(--mono); font-size: 12px; color: var(--text-3); margin: 0 4px; flex-shrink: 0; }
.env-val {
  flex: 1; background: none; border: none; outline: none;
  font-family: var(--mono); font-size: 12px; color: var(--green);
}
.env-val::placeholder { color: var(--text-3); }

.secret-btn, .del-btn {
  background: none; border: none; display: flex; align-items: center; justify-content: center;
  padding: 3px; border-radius: 3px; flex-shrink: 0; transition: color 0.15s, background 0.15s;
}
.secret-btn { color: var(--text-3); }
.secret-btn:hover, .secret-btn.active { color: var(--yellow); }
.del-btn { color: var(--text-3); }
.del-btn:hover { color: var(--red); background: var(--red-dim); }

.env-empty { padding: 20px 14px; font-family: var(--mono); font-size: 11px; color: var(--text-3); }

.env-footer { display: flex; gap: 8px; padding: 10px 14px; border-bottom: 1px solid var(--border); }
.add-btn, .preset-btn {
  font-size: 11px; font-family: var(--mono);
  background: none; border: 1px solid var(--border-2);
  border-radius: 5px; padding: 4px 10px; color: var(--text-2); transition: all 0.15s;
}
.add-btn:hover   { color: var(--green);  border-color: rgba(74,222,128,0.3); background: var(--green-dim); }
.preset-btn:hover { color: var(--orange); border-color: rgba(251,146,60,0.3); background: rgba(251,146,60,0.08); }

.env-preview {
  padding: 10px 14px; background: var(--surface-2);
  border-top: 1px solid var(--border);
}
.preview-label { font-size: 10px; text-transform: uppercase; letter-spacing: 0.08em; color: var(--text-3); display: block; margin-bottom: 6px; }
.preview-row { display: flex; align-items: center; gap: 8px; padding: 2px 0; font-family: var(--mono); font-size: 11px; }
.preview-key   { color: var(--orange); }
.preview-arrow { color: var(--text-3); }
.preview-val   { color: var(--green); word-break: break-all; }
</style>
