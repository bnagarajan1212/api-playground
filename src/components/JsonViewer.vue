<template>
  <pre class="json-viewer" v-html="highlighted"></pre>
</template>

<script setup>
import { computed } from 'vue'

const props = defineProps({ data: [Object, Array, String, Number, Boolean, null] })

function highlight(json) {
  if (typeof json !== 'string') {
    json = JSON.stringify(json, null, 2)
  }
  return json
    .replace(/&/g, '&amp;')
    .replace(/</g, '&lt;')
    .replace(/>/g, '&gt;')
    .replace(
      /("(\\u[a-zA-Z0-9]{4}|\\[^u]|[^\\"])*"(\s*:)?|\b(true|false|null)\b|-?\d+(?:\.\d*)?(?:[eE][+\-]?\d+)?)/g,
      (match) => {
        let cls = 'json-num'
        if (/^"/.test(match)) {
          cls = /:$/.test(match) ? 'json-key' : 'json-str'
        } else if (/true|false/.test(match)) {
          cls = 'json-bool'
        } else if (/null/.test(match)) {
          cls = 'json-null'
        }
        return `<span class="${cls}">${match}</span>`
      }
    )
}

const highlighted = computed(() => {
  try {
    return highlight(props.data)
  } catch {
    return String(props.data)
  }
})
</script>

<style scoped>
.json-viewer {
  font-family: var(--mono);
  font-size: 12.5px;
  line-height: 1.7;
  white-space: pre-wrap;
  word-break: break-all;
  color: var(--text-2);
  padding: 0;
  margin: 0;
}

:deep(.json-key)  { color: #60A5FA; }
:deep(.json-str)  { color: #4ADE80; }
:deep(.json-num)  { color: #FB923C; }
:deep(.json-bool) { color: #FACC15; }
:deep(.json-null) { color: #F87171; }
</style>
