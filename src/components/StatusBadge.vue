<template>
  <span class="status-badge" :class="statusClass">
    <span class="dot"></span>
    {{ code }} {{ text }}
  </span>
</template>

<script setup>
import { computed } from 'vue'

const props = defineProps({ code: Number })

const HTTP_TEXTS = {
  200: 'OK', 201: 'Created', 204: 'No Content',
  301: 'Moved Permanently', 302: 'Found',
  400: 'Bad Request', 401: 'Unauthorized', 403: 'Forbidden',
  404: 'Not Found', 405: 'Method Not Allowed', 422: 'Unprocessable Entity',
  429: 'Too Many Requests', 500: 'Internal Server Error',
  502: 'Bad Gateway', 503: 'Service Unavailable',
}

const text = computed(() => HTTP_TEXTS[props.code] || '')

const statusClass = computed(() => {
  if (props.code >= 200 && props.code < 300) return 'ok'
  if (props.code >= 300 && props.code < 400) return 'redirect'
  if (props.code >= 400 && props.code < 500) return 'client-err'
  if (props.code >= 500) return 'server-err'
  return ''
})
</script>

<style scoped>
.status-badge {
  display: inline-flex;
  align-items: center;
  gap: 6px;
  font-family: var(--mono);
  font-size: 12px;
  font-weight: 500;
  padding: 3px 10px;
  border-radius: 5px;
}
.dot {
  width: 6px;
  height: 6px;
  border-radius: 50%;
}
.ok          { background: var(--green-dim);  color: var(--green);  border: 1px solid rgba(74,222,128,0.25); }
.ok .dot     { background: var(--green);  animation: pulse-dot 2s infinite; }
.redirect    { background: var(--blue-dim);   color: var(--blue);   border: 1px solid rgba(96,165,250,0.25); }
.redirect .dot { background: var(--blue); }
.client-err  { background: var(--yellow-dim); color: var(--yellow); border: 1px solid rgba(250,204,21,0.25); }
.client-err .dot { background: var(--yellow); }
.server-err  { background: var(--red-dim);    color: var(--red);    border: 1px solid rgba(248,113,113,0.25); }
.server-err .dot { background: var(--red); }
</style>
