<template>
  <div class="app">
    <header class="topbar">
      <div class="topbar-left">
        <div class="logo-mark"></div>
        <span class="logo-text">API Playground</span>
        <span class="phase-tag">Phase 3</span>
      </div>
      <div class="topbar-center">
        <button v-for="view in VIEWS" :key="view.id" class="nav-btn" :class="{ active: activeView === view.id }" @click="activeView = view.id">{{ view.label }}</button>
      </div>
      <div class="topbar-right">
        <a class="docs-link" href="https://jsonplaceholder.typicode.com" target="_blank">Test APIs ↗</a>
      </div>
    </header>

    <div class="layout">
      <aside class="sidebar" :class="{ collapsed: sidebarCollapsed }">
        <button class="sidebar-toggle" @click="sidebarCollapsed = !sidebarCollapsed">
          <svg width="14" height="14" viewBox="0 0 14 14" fill="none">
            <path :d="sidebarCollapsed ? 'M5 2l5 5-5 5' : 'M9 2L4 7l5 5'" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/>
          </svg>
        </button>
        <HistoryPanel v-if="!sidebarCollapsed" :items="history" :activeId="activeHistoryId" @load="loadFromHistory" @delete="deleteHistory" @clear="clearHistory" />
        <div v-else class="sidebar-mini">
          <span class="mini-label">History</span>
          <span class="mini-count">{{ history.length }}</span>
        </div>
      </aside>

      <main class="content">

        <!-- REQUEST VIEW -->
        <div v-if="activeView === 'request'" class="panels">
          <section class="panel">
            <div class="panel-header">
              <span class="panel-title">Request</span>
              <div class="env-indicator" v-if="envVars.filter(v=>v.key.trim()).length">
                <span class="env-dot"></span>
                {{ envVars.filter(v=>v.key.trim()).length }} env var{{ envVars.filter(v=>v.key.trim()).length !== 1 ? 's' : '' }} active
              </div>
            </div>

            <div class="url-bar">
              <select v-model="method" class="method-select" :class="method.toLowerCase()">
                <option v-for="m in METHODS" :key="m" :value="m">{{ m }}</option>
              </select>
              <input v-model="url" class="url-input" :placeholder="urlPlaceholder" @keydown.enter="sendRequest" spellcheck="false" autocomplete="off" />
              <button class="send-btn" :class="{ loading: isLoading }" :disabled="isLoading || !url.trim()" @click="sendRequest">
                <span v-if="!isLoading">Send</span>
                <span v-else class="spinner"></span>
              </button>
            </div>

            <div v-if="resolvedUrl !== url && url.includes('{{')" class="resolved-url">
              <span class="resolved-label">Resolves to</span>
              <span class="resolved-val">{{ resolvedUrl }}</span>
            </div>

            <div class="presets">
              <span class="presets-label">Try:</span>
              <button v-for="p in PRESETS" :key="p.url" class="preset-btn" @click="applyPreset(p)">
                <MethodBadge :method="p.method" />{{ p.label }}
              </button>
            </div>

            <div class="req-tabs">
              <button v-for="tab in reqTabs" :key="tab.id" class="req-tab" :class="{ active: activeReqTab === tab.id }" @click="activeReqTab = tab.id">
                {{ tab.label }}
                <span v-if="tab.id === 'headers' && activeHeaders.length" class="tab-count">{{ activeHeaders.length }}</span>
                <span v-if="tab.id === 'body' && requestBody.trim()" class="tab-dot"></span>
              </button>
            </div>

            <div v-show="activeReqTab === 'headers'"><HeadersEditor v-model="requestHeaders" /></div>
            <div v-show="activeReqTab === 'body'">
              <div v-if="method === 'GET' || method === 'DELETE'" class="body-disabled">
                <span style="color:var(--blue)">ℹ</span> {{ method }} requests do not have a body
              </div>
              <BodyEditor v-else v-model="requestBody" />
            </div>
          </section>

          <section class="panel">
            <div class="panel-header">
              <span class="panel-title">Response</span>
              <div class="response-meta" v-if="statusCode">
                <StatusBadge :code="statusCode" />
                <span class="meta-chip">{{ responseTime }}ms</span>
                <span class="meta-chip">{{ responseSize }}</span>
                <button class="copy-btn" @click="copyResponse" :class="{ copied }">{{ copied ? '✓ Copied' : 'Copy' }}</button>
              </div>
            </div>

            <div v-if="response !== null || responseHeaders.length" class="req-tabs">
              <button v-for="tab in respTabs" :key="tab.id" class="req-tab" :class="{ active: activeRespTab === tab.id }" @click="activeRespTab = tab.id">
                {{ tab.label }}
                <span v-if="tab.id === 'resp-headers' && responseHeaders.length" class="tab-count">{{ responseHeaders.length }}</span>
              </button>
            </div>

            <div v-if="response === null && !error && !isLoading" class="empty-state">
              <svg width="32" height="32" viewBox="0 0 32 32" fill="none" style="opacity:0.25">
                <rect x="4" y="8" width="24" height="16" rx="3" stroke="currentColor" stroke-width="1.5" stroke-dasharray="3 2"/>
                <path d="M10 14h12M10 18h8" stroke="currentColor" stroke-width="1.5" stroke-linecap="round"/>
              </svg>
              <p class="empty-title">No response yet</p>
              <p class="empty-sub">Enter a URL above and click Send</p>
            </div>
            <div v-else-if="isLoading" class="loading-state">
              <div class="loading-bar"></div>
              <p class="loading-text">Sending request<span class="dots"></span></p>
            </div>
            <div v-else-if="error" class="error-state" style="animation:fadeSlideIn 0.25s ease">
              <div class="error-header"><span style="color:var(--yellow)">⚠</span><span class="error-title">{{ error.type }}</span></div>
              <p class="error-msg">{{ error.message }}</p>
              <div v-if="error.hint" class="error-hint"><span class="hint-label">Hint</span>{{ error.hint }}</div>
            </div>
            <div v-else-if="response !== null && activeRespTab === 'resp-body'" style="animation:fadeSlideIn 0.2s ease">
              <div class="response-type-bar">
                <span class="rtype-label">{{ responseType }}</span>
                <span v-if="isJson" class="rtype-badge">JSON</span>
                <span v-else class="rtype-badge rtype-plain">Text</span>
              </div>
              <div class="response-content">
                <JsonViewer v-if="isJson" :data="response" />
                <pre v-else class="plain-text">{{ response }}</pre>
              </div>
            </div>
            <div v-else-if="activeRespTab === 'resp-headers'" style="animation:fadeSlideIn 0.2s ease">
              <ResponseHeaders :headers="responseHeaders" />
            </div>
          </section>

          <section v-if="lastRequest" class="panel learn-panel" style="animation:fadeSlideIn 0.3s ease both">
            <div class="panel-header"><span class="panel-title">What happened under the hood</span></div>
            <div class="learn-body">
              <div class="learn-row"><span class="learn-key">fetch() call</span><code class="learn-val">fetch("{{ lastRequest.url }}", { method: "{{ lastRequest.method }}" })</code></div>
              <div v-if="lastRequest.resolvedUrl !== lastRequest.rawUrl" class="learn-row"><span class="learn-key">Env resolved</span><code class="learn-val" style="color:var(--orange)">{{ lastRequest.rawUrl }} → {{ lastRequest.resolvedUrl }}</code></div>
              <div class="learn-row"><span class="learn-key">Headers sent</span><code class="learn-val">{{ lastRequest.headerCount }} header{{ lastRequest.headerCount !== 1 ? 's' : '' }}</code></div>
              <div v-if="lastRequest.hadBody" class="learn-row"><span class="learn-key">Body sent</span><code class="learn-val">JSON body — Content-Type: application/json</code></div>
              <div class="learn-row"><span class="learn-key">Status</span><code class="learn-val">{{ statusCode }} — {{ statusCode >= 200 && statusCode < 300 ? '✓ Success' : '✗ Error' }}</code></div>
              <div class="learn-row"><span class="learn-key">Response time</span><code class="learn-val">{{ responseTime }}ms {{ responseTime < 200 ? '(fast)' : responseTime < 800 ? '(ok)' : '(slow)' }}</code></div>
              <div class="learn-row"><span class="learn-key">Saved to history</span><code class="learn-val" style="color:var(--green)">✓ See sidebar — click any item to reload it</code></div>
            </div>
          </section>
        </div>

        <!-- ENV VIEW -->
        <div v-if="activeView === 'env'" class="panels">
          <section class="panel">
            <div class="panel-header"><span class="panel-title">Environment variables</span></div>
            <EnvEditor v-model="envVars" />
            <div class="env-usage-guide">
              <div class="guide-title">How to use variables</div>
              <div class="guide-rows">
                <div class="guide-row">
                  <span class="guide-label">In URL</span>
                  <code class="guide-code">{{ ob }}BASE_URL{{ cb }}/users/1</code>
                  <span class="guide-arrow">→</span>
                  <code class="guide-resolved">https://api.example.com/users/1</code>
                </div>
                <div class="guide-row">
                  <span class="guide-label">In headers</span>
                  <code class="guide-code">Authorization: Bearer {{ ob }}API_TOKEN{{ cb }}</code>
                  <span class="guide-arrow">→</span>
                  <code class="guide-resolved">Authorization: Bearer eyJhbGc...</code>
                </div>
              </div>
            </div>
          </section>
        </div>

        <!-- TIMING VIEW -->
        <div v-if="activeView === 'timing'" class="panels">
          <section class="panel">
            <div class="panel-header">
              <span class="panel-title">Response time chart</span>
              <span class="meta-chip">Last {{ timingItems.length }} requests</span>
            </div>
            <TimingChart :items="timingItems" />
          </section>
          <section class="panel" v-if="history.length">
            <div class="panel-header"><span class="panel-title">All requests</span></div>
            <div class="timing-table">
              <div class="tt-row tt-head">
                <span>Method</span><span>URL</span><span>Status</span><span>Time</span><span>Size</span>
              </div>
              <div class="tt-row" v-for="item in [...history]" :key="item.id" @click="loadFromHistory(item); activeView='request'">
                <MethodBadge :method="item.method" />
                <span class="tt-url">{{ shortenUrl(item.url) }}</span>
                <span :class="['tt-status', getStatusClass(item.statusCode)]">{{ item.statusCode || '—' }}</span>
                <span class="tt-time" :class="item.time > 800 ? 'slow' : item.time > 300 ? 'medium' : 'fast'">{{ item.time }}ms</span>
                <span class="tt-size">{{ item.size || '—' }}</span>
              </div>
            </div>
          </section>
        </div>

      </main>
    </div>
  </div>
</template>

<script setup>
import { ref, computed, watch } from 'vue'
const ob = '{{'; const cb = '}}'
import MethodBadge     from './components/MethodBadge.vue'
import StatusBadge     from './components/StatusBadge.vue'
import JsonViewer      from './components/JsonViewer.vue'
import HeadersEditor   from './components/HeadersEditor.vue'
import BodyEditor      from './components/BodyEditor.vue'
import ResponseHeaders from './components/ResponseHeaders.vue'
import HistoryPanel    from './components/HistoryPanel.vue'
import EnvEditor       from './components/EnvEditor.vue'
import TimingChart     from './components/TimingChart.vue'

const METHODS = ['GET', 'POST', 'PUT', 'PATCH', 'DELETE']
const VIEWS   = [{ id: 'request', label: 'Request' }, { id: 'env', label: 'Environment' }, { id: 'timing', label: 'Timing' }]
const reqTabs  = [{ id: 'headers', label: 'Headers' }, { id: 'body', label: 'Body' }]
const respTabs = [{ id: 'resp-body', label: 'Body' }, { id: 'resp-headers', label: 'Response headers' }]

const PRESETS = [
  { label: 'Get todo',    method: 'GET',  url: 'https://jsonplaceholder.typicode.com/todos/1',  headers: [], body: '' },
  { label: 'List posts',  method: 'GET',  url: 'https://jsonplaceholder.typicode.com/posts',    headers: [], body: '' },
  { label: 'Create post', method: 'POST', url: 'https://jsonplaceholder.typicode.com/posts',    headers: [{ key: 'Content-Type', value: 'application/json', enabled: true }], body: JSON.stringify({ title: 'Hello World', body: 'Testing Phase 3', userId: 1 }, null, 2) },
  { label: 'Cat fact',    method: 'GET',  url: 'https://catfact.ninja/fact',                    headers: [], body: '' },
  { label: 'GitHub user', method: 'GET',  url: 'https://api.github.com/users/torvalds',         headers: [{ key: 'Accept', value: 'application/vnd.github.v3+json', enabled: true }], body: '' },
]

const loadLS = (key, fallback) => { try { const v = localStorage.getItem(key); return v ? JSON.parse(v) : fallback } catch { return fallback } }
const saveLS = (key, val) => { try { localStorage.setItem(key, JSON.stringify(val)) } catch {} }

const activeView       = ref('request')
const sidebarCollapsed = ref(false)
const url              = ref('')
const method           = ref('GET')
const requestHeaders   = ref([])
const requestBody      = ref('')
const activeReqTab     = ref('headers')
const activeRespTab    = ref('resp-body')
const response         = ref(null)
const error            = ref(null)
const statusCode       = ref(null)
const isLoading        = ref(false)
const responseTime     = ref(0)
const responseSize     = ref('')
const responseType     = ref('')
const responseHeaders  = ref([])
const isJson           = ref(false)
const lastRequest      = ref(null)
const copied           = ref(false)
const history          = ref(loadLS('apipg_history', []))
const activeHistoryId  = ref(null)
const envVars          = ref(loadLS('apipg_env', []))

watch(history,  val => saveLS('apipg_history', val), { deep: true })
watch(envVars,  val => saveLS('apipg_env',     val), { deep: true })

const timingItems = computed(() => [...history.value].slice(0, 20).map(h => ({ method: h.method, url: h.url, time: h.time, status: h.statusCode })))

const resolveVars = (str) => {
  let out = str
  envVars.value.filter(v => v.key.trim() && v.value).forEach(v => { out = out.replaceAll('{{' + v.key + '}}', v.value) })
  return out
}

const resolvedUrl    = computed(() => resolveVars(url.value))
const activeHeaders  = computed(() => requestHeaders.value.filter(h => h.enabled && h.key.trim()))
const urlPlaceholder = computed(() => envVars.value.some(v => v.key === 'BASE_URL') ? '{{BASE_URL}}/endpoint or full URL' : 'https://jsonplaceholder.typicode.com/todos/1')

const applyPreset = (p) => {
  url.value = p.url; method.value = p.method
  requestHeaders.value = p.headers.map(h => ({ ...h }))
  requestBody.value = p.body || ''
  response.value = null; error.value = null; statusCode.value = null; responseHeaders.value = []
  activeReqTab.value = p.body ? 'body' : 'headers'; activeHistoryId.value = null
}

const sendRequest = async () => {
  const rawUrl = url.value.trim()
  const trimmedUrl = resolveVars(rawUrl)
  if (!trimmedUrl) return

  isLoading.value = true; response.value = null; error.value = null
  statusCode.value = null; responseHeaders.value = []; isJson.value = false; activeRespTab.value = 'resp-body'

  const headersObj = {}
  activeHeaders.value.forEach(h => { headersObj[resolveVars(h.key.trim())] = resolveVars(h.value) })
  if (!headersObj['Accept'] && !headersObj['accept']) headersObj['Accept'] = 'application/json'

  const hasBody = requestBody.value.trim() && method.value !== 'GET' && method.value !== 'DELETE'
  if (hasBody && !headersObj['Content-Type'] && !headersObj['content-type']) headersObj['Content-Type'] = 'application/json'

  const start = performance.now()
  try {
    const res = await fetch(trimmedUrl, { method: method.value, headers: headersObj, ...(hasBody ? { body: requestBody.value } : {}) })
    const elapsed = Math.round(performance.now() - start)
    responseTime.value = elapsed; statusCode.value = res.status

    const hdrs = []
    res.headers.forEach((value, key) => hdrs.push({ key, value }))
    responseHeaders.value = hdrs.sort((a, b) => a.key.localeCompare(b.key))

    const contentType = res.headers.get('content-type') || ''
    responseType.value = contentType
    const text = await res.text()
    const bytes = new TextEncoder().encode(text).length
    const sizeStr = bytes < 1024 ? bytes + 'B' : (bytes / 1024).toFixed(1) + 'KB'
    responseSize.value = sizeStr

    if (contentType.includes('application/json') || text.trim().startsWith('{') || text.trim().startsWith('[')) {
      try { response.value = JSON.parse(text); isJson.value = true }
      catch { response.value = text; isJson.value = false }
    } else { response.value = text; isJson.value = false }

    lastRequest.value = { url: trimmedUrl, rawUrl, resolvedUrl: trimmedUrl, method: method.value, headerCount: activeHeaders.value.length, hadBody: !!hasBody }

    const histItem = { id: Date.now().toString(), method: method.value, url: trimmedUrl, rawUrl, statusCode: res.status, time: elapsed, size: sizeStr, timestamp: new Date().toLocaleTimeString(), headers: activeHeaders.value.map(h => ({...h})), body: requestBody.value }
    history.value = [histItem, ...history.value].slice(0, 50)
    activeHistoryId.value = histItem.id

  } catch (err) {
    const elapsed = Math.round(performance.now() - start)
    responseTime.value = elapsed
    history.value = [{ id: Date.now().toString(), method: method.value, url: trimmedUrl, rawUrl, statusCode: null, time: elapsed, size: null, timestamp: new Date().toLocaleTimeString() }, ...history.value].slice(0, 50)

    if (err.message.includes('Failed to fetch') || err.message.includes('NetworkError')) {
      error.value = { type: 'Network Error / CORS', message: err.message, hint: 'This API may block browser requests. Try jsonplaceholder.typicode.com, catfact.ninja/fact, or api.github.com' }
    } else if (err.name === 'TypeError') {
      error.value = { type: 'Invalid URL', message: err.message, hint: 'Make sure the URL starts with https:// or http://' }
    } else { error.value = { type: 'Request Failed', message: err.message, hint: null } }
  } finally { isLoading.value = false }
}

const loadFromHistory = (item) => {
  url.value = item.rawUrl || item.url; method.value = item.method
  requestHeaders.value = (item.headers || []).map(h => ({ ...h }))
  requestBody.value = item.body || ''
  response.value = null; error.value = null; statusCode.value = null; responseHeaders.value = []
  activeHistoryId.value = item.id; activeView.value = 'request'
}

const deleteHistory = (id) => { history.value = history.value.filter(h => h.id !== id) }
const clearHistory  = ()   => { history.value = []; activeHistoryId.value = null }

const copyResponse = () => {
  const text = typeof response.value === 'string' ? response.value : JSON.stringify(response.value, null, 2)
  navigator.clipboard.writeText(text); copied.value = true; setTimeout(() => copied.value = false, 2000)
}

const shortenUrl = (u) => {
  try { const p = new URL(u); const path = p.pathname + p.search; return p.hostname + (path.length > 26 ? path.slice(0, 26) + '…' : path) }
  catch { return u.length > 36 ? u.slice(0, 36) + '…' : u }
}

const getStatusClass = (code) => {
  if (!code) return 'status-unknown'
  if (code >= 200 && code < 300) return 'status-ok'
  if (code >= 400) return code < 500 ? 'status-warn' : 'status-err'
  return ''
}
</script>

<style scoped>
.app { min-height: 100vh; display: flex; flex-direction: column; }
.topbar { display: grid; grid-template-columns: 1fr auto 1fr; align-items: center; padding: 0 16px; height: 52px; border-bottom: 1px solid var(--border); background: var(--surface); position: sticky; top: 0; z-index: 10; flex-shrink: 0; }
.topbar-left { display: flex; align-items: center; gap: 10px; }
.topbar-center { display: flex; gap: 2px; }
.topbar-right { display: flex; justify-content: flex-end; }
.logo-mark { width: 20px; height: 20px; background: var(--green); border-radius: 4px; position: relative; }
.logo-mark::after { content: ''; position: absolute; inset: 4px; background: var(--bg); border-radius: 2px; }
.logo-text { font-family: var(--mono); font-size: 13px; font-weight: 600; }
.phase-tag { font-size: 10px; padding: 2px 7px; border-radius: 99px; background: rgba(74,222,128,0.1); color: var(--green); border: 1px solid rgba(74,222,128,0.2); letter-spacing: 0.05em; text-transform: uppercase; }
.nav-btn { padding: 6px 14px; font-size: 12px; font-family: var(--mono); background: none; border: none; color: var(--text-2); border-radius: 6px; transition: all 0.15s; }
.nav-btn:hover { color: var(--text); background: var(--surface-2); }
.nav-btn.active { color: var(--green); background: var(--green-dim); }
.docs-link { font-size: 12px; color: var(--text-2); text-decoration: none; }
.docs-link:hover { color: var(--text); }
.layout { display: flex; flex: 1; overflow: hidden; height: calc(100vh - 52px); }
.sidebar { width: 240px; flex-shrink: 0; display: flex; flex-direction: column; border-right: 1px solid var(--border); transition: width 0.2s ease; position: relative; overflow: hidden; }
.sidebar.collapsed { width: 36px; }
.sidebar-toggle { position: absolute; top: 12px; right: 8px; z-index: 2; background: var(--surface-3); border: 1px solid var(--border-2); border-radius: 5px; padding: 4px 5px; color: var(--text-2); display: flex; align-items: center; transition: all 0.15s; }
.sidebar-toggle:hover { color: var(--text); }
.sidebar-mini { display: flex; flex-direction: column; align-items: center; padding-top: 44px; gap: 6px; }
.mini-label { font-size: 9px; text-transform: uppercase; letter-spacing: 0.1em; color: var(--text-3); writing-mode: vertical-rl; margin-top: 8px; }
.mini-count { font-family: var(--mono); font-size: 11px; color: var(--green); background: var(--green-dim); border: 1px solid rgba(74,222,128,0.2); border-radius: 99px; padding: 2px 5px; }
.content { flex: 1; overflow-y: auto; padding: 20px; }
.panels { display: flex; flex-direction: column; gap: 16px; max-width: 860px; }
.panel { background: var(--surface); border: 1px solid var(--border); border-radius: 12px; overflow: hidden; }
.panel-header { display: flex; align-items: center; justify-content: space-between; padding: 12px 16px; border-bottom: 1px solid var(--border); background: var(--surface-2); }
.panel-title { font-size: 11px; font-weight: 500; text-transform: uppercase; letter-spacing: 0.1em; color: var(--text-2); }
.env-indicator { display: flex; align-items: center; gap: 6px; font-size: 11px; color: var(--orange); font-family: var(--mono); }
.env-dot { width: 6px; height: 6px; border-radius: 50%; background: var(--orange); animation: pulse-dot 2s infinite; }
.url-bar { display: flex; align-items: center; padding: 14px 16px; border-bottom: 1px solid var(--border); }
.method-select { flex-shrink: 0; background: var(--surface-3); border: 1px solid var(--border-2); border-right: none; border-radius: 8px 0 0 8px; padding: 0 12px; height: 40px; font-family: var(--mono); font-size: 12px; font-weight: 600; letter-spacing: 0.04em; outline: none; cursor: pointer; min-width: 90px; }
.method-select.get { color: var(--blue); } .method-select.post { color: var(--green); } .method-select.put { color: var(--yellow); } .method-select.patch { color: var(--orange); } .method-select.delete { color: var(--red); }
.method-select option { color: var(--text); }
.url-input { flex: 1; background: var(--surface-3); border: 1px solid var(--border-2); border-radius: 0; height: 40px; padding: 0 14px; font-family: var(--mono); font-size: 12.5px; color: var(--text); outline: none; transition: border-color 0.15s; }
.url-input:focus { border-color: rgba(74,222,128,0.3); background: var(--surface-2); }
.url-input::placeholder { color: var(--text-3); }
.send-btn { flex-shrink: 0; height: 40px; padding: 0 22px; background: var(--green); color: #000; border: none; border-radius: 0 8px 8px 0; font-family: var(--mono); font-size: 12px; font-weight: 600; letter-spacing: 0.06em; text-transform: uppercase; transition: opacity 0.15s, transform 0.1s; display: flex; align-items: center; justify-content: center; min-width: 72px; }
.send-btn:hover:not(:disabled) { opacity: 0.88; } .send-btn:active:not(:disabled) { transform: scale(0.98); } .send-btn:disabled { opacity: 0.4; cursor: not-allowed; }
.spinner { width: 16px; height: 16px; border: 2px solid rgba(0,0,0,0.3); border-top-color: #000; border-radius: 50%; animation: spin 0.7s linear infinite; }
.resolved-url { display: flex; align-items: center; gap: 8px; padding: 6px 16px; background: rgba(251,146,60,0.06); border-bottom: 1px solid var(--border); font-family: var(--mono); font-size: 11px; }
.resolved-label { color: var(--orange); flex-shrink: 0; }
.resolved-val { color: var(--text-2); word-break: break-all; }
.presets { display: flex; align-items: center; gap: 8px; padding: 10px 16px; flex-wrap: wrap; border-bottom: 1px solid var(--border); }
.presets-label { font-size: 11px; color: var(--text-3); font-family: var(--mono); }
.preset-btn { display: flex; align-items: center; gap: 5px; background: var(--surface-2); border: 1px solid var(--border-2); border-radius: 6px; padding: 4px 10px; font-size: 11.5px; color: var(--text-2); transition: all 0.15s; }
.preset-btn:hover { border-color: rgba(74,222,128,0.3); color: var(--text); background: var(--surface-3); }
.req-tabs { display: flex; border-bottom: 1px solid var(--border); background: var(--surface-2); }
.req-tab { display: flex; align-items: center; gap: 6px; padding: 9px 16px; font-size: 12px; color: var(--text-2); background: none; border: none; border-bottom: 2px solid transparent; transition: color 0.15s, border-color 0.15s; font-family: var(--mono); }
.req-tab:hover { color: var(--text); } .req-tab.active { color: var(--text); border-bottom-color: var(--green); }
.tab-count { font-size: 10px; padding: 1px 5px; border-radius: 99px; background: var(--green-dim); color: var(--green); border: 1px solid rgba(74,222,128,0.2); }
.tab-dot { width: 5px; height: 5px; border-radius: 50%; background: var(--blue); }
.body-disabled { display: flex; align-items: center; gap: 8px; padding: 20px 16px; font-size: 12px; color: var(--text-3); font-family: var(--mono); }
.response-meta { display: flex; align-items: center; gap: 8px; }
.meta-chip { font-family: var(--mono); font-size: 11px; color: var(--text-2); background: var(--surface-3); border: 1px solid var(--border-2); border-radius: 4px; padding: 2px 7px; }
.copy-btn { font-family: var(--mono); font-size: 11px; background: var(--surface-3); border: 1px solid var(--border-2); border-radius: 4px; padding: 2px 8px; color: var(--text-2); transition: all 0.15s; }
.copy-btn.copied { color: var(--green); border-color: rgba(74,222,128,0.3); }
.empty-state { display: flex; flex-direction: column; align-items: center; justify-content: center; padding: 60px 24px; gap: 10px; color: var(--text-3); }
.empty-title { font-size: 14px; font-weight: 500; color: var(--text-2); } .empty-sub { font-size: 12px; }
.loading-state { padding: 48px 24px; display: flex; flex-direction: column; align-items: center; gap: 16px; }
.loading-bar { width: 200px; height: 2px; background: var(--border-2); border-radius: 1px; overflow: hidden; position: relative; }
.loading-bar::after { content: ''; position: absolute; left: -40%; top: 0; bottom: 0; width: 40%; background: var(--green); animation: loading-sweep 1s ease-in-out infinite; }
@keyframes loading-sweep { 0% { left: -40%; } 100% { left: 100%; } }
.loading-text { font-family: var(--mono); font-size: 12px; color: var(--text-3); }
.dots::after { content: ''; animation: dots-anim 1.5s steps(4, end) infinite; }
@keyframes dots-anim { 0% { content: ''; } 25% { content: '.'; } 50% { content: '..'; } 75% { content: '...'; } }
.error-state { padding: 20px; }
.error-header { display: flex; align-items: center; gap: 8px; margin-bottom: 8px; }
.error-title { font-family: var(--mono); font-size: 13px; font-weight: 600; color: var(--yellow); }
.error-msg { font-family: var(--mono); font-size: 12px; color: var(--text-2); background: var(--surface-2); border: 1px solid var(--border-2); border-radius: 6px; padding: 10px 14px; margin-bottom: 10px; word-break: break-all; }
.error-hint { font-size: 12.5px; color: var(--text-2); background: var(--blue-dim); border: 1px solid rgba(96,165,250,0.2); border-radius: 6px; padding: 10px 14px; line-height: 1.6; }
.hint-label { font-family: var(--mono); font-size: 10px; font-weight: 600; text-transform: uppercase; letter-spacing: 0.08em; color: var(--blue); margin-right: 8px; }
.response-type-bar { display: flex; align-items: center; gap: 8px; padding: 8px 16px; border-bottom: 1px solid var(--border); background: var(--surface-2); }
.rtype-label { font-family: var(--mono); font-size: 10.5px; color: var(--text-3); flex: 1; overflow: hidden; text-overflow: ellipsis; white-space: nowrap; }
.rtype-badge { font-family: var(--mono); font-size: 10px; font-weight: 600; padding: 2px 7px; border-radius: 4px; background: var(--green-dim); color: var(--green); border: 1px solid rgba(74,222,128,0.2); text-transform: uppercase; }
.rtype-plain { background: var(--surface-3); color: var(--text-2); border-color: var(--border-2); }
.response-content { padding: 16px; max-height: 400px; overflow-y: auto; }
.plain-text { font-family: var(--mono); font-size: 12.5px; color: var(--text-2); white-space: pre-wrap; word-break: break-all; line-height: 1.7; }
.learn-panel { border-color: rgba(74,222,128,0.15); }
.learn-body { padding: 14px 16px; display: flex; flex-direction: column; }
.learn-row { display: flex; gap: 16px; align-items: baseline; padding: 7px 0; border-bottom: 1px solid var(--border); }
.learn-row:last-child { border-bottom: none; }
.learn-key { font-size: 11px; color: var(--text-3); text-transform: uppercase; letter-spacing: 0.06em; min-width: 130px; flex-shrink: 0; }
.learn-val { font-family: var(--mono); font-size: 12px; color: var(--cyan); word-break: break-all; line-height: 1.5; }
.env-usage-guide { padding: 16px; border-top: 1px solid var(--border); background: var(--surface-2); }
.guide-title { font-size: 11px; font-weight: 500; color: var(--text-2); text-transform: uppercase; letter-spacing: 0.08em; margin-bottom: 10px; }
.guide-rows { display: flex; flex-direction: column; gap: 8px; }
.guide-row { display: flex; align-items: center; gap: 10px; flex-wrap: wrap; }
.guide-label { font-size: 11px; color: var(--text-3); min-width: 70px; }
.guide-code { font-family: var(--mono); font-size: 11px; color: var(--orange); background: var(--surface-3); border: 1px solid var(--border-2); border-radius: 4px; padding: 2px 7px; }
.guide-arrow { color: var(--text-3); }
.guide-resolved { font-family: var(--mono); font-size: 11px; color: var(--text-2); }
.timing-table { display: flex; flex-direction: column; }
.tt-row { display: grid; grid-template-columns: 68px 1fr 70px 70px 60px; gap: 8px; align-items: center; padding: 8px 16px; border-bottom: 1px solid var(--border); font-family: var(--mono); font-size: 12px; cursor: pointer; transition: background 0.1s; }
.tt-row:hover:not(.tt-head) { background: var(--surface-2); }
.tt-head { font-size: 10px; color: var(--text-3); text-transform: uppercase; letter-spacing: 0.08em; cursor: default; background: var(--surface-2); }
.tt-url { color: var(--text-2); overflow: hidden; text-overflow: ellipsis; white-space: nowrap; }
.tt-status { font-weight: 500; } .tt-time { font-weight: 500; } .tt-size { color: var(--text-3); }
.status-ok { color: var(--green); } .status-warn { color: var(--yellow); } .status-err { color: var(--red); } .status-unknown { color: var(--text-3); }
.fast { color: var(--green); } .medium { color: var(--yellow); } .slow { color: var(--red); }
</style>
