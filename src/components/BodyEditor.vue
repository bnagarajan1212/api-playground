<template>
  <div class="body-editor">
    <div class="body-toolbar">
      <div class="body-status">
        <span v-if="!modelValue" class="status-hint">Empty body (no data sent)</span>
        <span v-else-if="isValid" class="status-ok">
          <span class="dot ok"></span> Valid JSON
        </span>
        <span v-else class="status-err">
          <span class="dot err"></span> Invalid JSON — {{ parseError }}
        </span>
      </div>
      <div class="toolbar-actions">
        <button class="action-btn" @click="format" :disabled="!modelValue || !isValid" title="Prettify JSON">
          Format
        </button>
        <button class="action-btn" @click="clear" :disabled="!modelValue" title="Clear body">
          Clear
        </button>
        <button class="action-btn" @click="insertSample" title="Insert sample JSON">
          Sample
        </button>
      </div>
    </div>

    <div class="editor-wrap" :class="{ 'has-error': modelValue && !isValid }">
      <div class="line-nums" aria-hidden="true">
        <div v-for="n in lineCount" :key="n" class="line-num">{{ n }}</div>
      </div>
      <textarea
        class="body-textarea"
        :value="modelValue"
        @input="onInput"
        placeholder='{"key": "value"}'
        spellcheck="false"
        autocomplete="off"
        autocorrect="off"
      ></textarea>
    </div>
  </div>
</template>

<script setup>
import { computed, ref } from 'vue'

const props = defineProps({ modelValue: { type: String, default: '' } })
const emit = defineEmits(['update:modelValue'])

const parseError = ref('')

const isValid = computed(() => {
  if (!props.modelValue.trim()) return true
  try {
    JSON.parse(props.modelValue)
    parseError.value = ''
    return true
  } catch (e) {
    parseError.value = e.message.replace('JSON.parse: ', '').split('\n')[0]
    return false
  }
})

const lineCount = computed(() => {
  const lines = (props.modelValue || '').split('\n').length
  return Math.max(lines, 8)
})

const onInput = (e) => {
  emit('update:modelValue', e.target.value)
}

const format = () => {
  try {
    const parsed = JSON.parse(props.modelValue)
    emit('update:modelValue', JSON.stringify(parsed, null, 2))
  } catch {}
}

const clear = () => emit('update:modelValue', '')

const insertSample = () => {
  emit('update:modelValue', JSON.stringify({
    title: 'My new post',
    body: 'Hello from API Playground!',
    userId: 1
  }, null, 2))
}
</script>

<style scoped>
.body-editor { display: flex; flex-direction: column; }

.body-toolbar {
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 8px 14px;
  border-bottom: 1px solid var(--border);
  background: var(--surface-2);
}

.body-status { font-family: var(--mono); font-size: 11px; display: flex; align-items: center; gap: 6px; }
.status-hint { color: var(--text-3); }
.status-ok   { color: var(--green); display: flex; align-items: center; gap: 5px; }
.status-err  { color: var(--red);   display: flex; align-items: center; gap: 5px; }
.dot { width: 6px; height: 6px; border-radius: 50%; flex-shrink: 0; }
.dot.ok { background: var(--green); }
.dot.err { background: var(--red); animation: pulse-dot 1s infinite; }

.toolbar-actions { display: flex; gap: 6px; }
.action-btn {
  font-size: 11px;
  font-family: var(--mono);
  background: none;
  border: 1px solid var(--border-2);
  border-radius: 4px;
  padding: 3px 9px;
  color: var(--text-2);
  transition: all 0.15s;
}
.action-btn:hover:not(:disabled) { color: var(--text); background: var(--surface-3); }
.action-btn:disabled { opacity: 0.3; cursor: not-allowed; }

.editor-wrap {
  display: flex;
  min-height: 180px;
  border-bottom: 1px solid var(--border);
  transition: background 0.15s;
}
.editor-wrap.has-error { background: rgba(248,113,113,0.03); }

.line-nums {
  display: flex;
  flex-direction: column;
  padding: 12px 0;
  min-width: 38px;
  border-right: 1px solid var(--border);
  background: var(--surface-2);
  user-select: none;
}
.line-num {
  font-family: var(--mono);
  font-size: 11px;
  color: var(--text-3);
  text-align: right;
  padding: 0 8px;
  line-height: 1.7;
  height: 20px;
  display: flex;
  align-items: center;
  justify-content: flex-end;
}

.body-textarea {
  flex: 1;
  background: transparent;
  border: none;
  outline: none;
  resize: none;
  font-family: var(--mono);
  font-size: 12.5px;
  color: var(--text);
  padding: 12px 14px;
  line-height: 1.7;
  tab-size: 2;
  min-height: 180px;
}
.body-textarea::placeholder { color: var(--text-3); }
</style>
