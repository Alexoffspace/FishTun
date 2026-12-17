<script setup lang="ts">
import { ref, computed, onMounted, onUnmounted } from 'vue'
import Form from './components/Form.vue'
import TunnelsView from './components/TunnelsView.vue'
import HostsView from './components/HostsView.vue'
import LogView from './components/LogView.vue'
import { GetConfig, SaveConfig, Connect, Disconnect, DisconnectAll, OpenBrowser, GetTunnels, GetHosts, SaveHost, DeleteHost, MinimizeToTray, ExitApp, HideToTray } from '../wailsjs/go/main/App'
import { EventsOn, EventsOff } from '../wailsjs/runtime/runtime'
import type { Config, TunnelInfo, SavedHost } from './types'

const config = ref<Config>({
  LocalPort: 4096,
  RemotePort: 4096,
  SSHHost: '',
  SSHUser: '',
  SSHPort: 22,
  LocalHost: '127.0.0.1',
  RemoteCmd: '',
  DisconnectCmd: '',
  KeyPath: '',
  WindowWidth: 0,
  WindowHeight: 0,
  WindowX: 0,
  WindowY: 0,
  WindowPosSet: false,
})

const tunnels = ref<TunnelInfo[]>([])
const hosts = ref<SavedHost[]>([])
const connecting = ref(false)
const logs = ref<string[]>([])
const showForm = ref(false)
const viewMode = ref<'tunnels' | 'hosts'>('hosts')
const editingName = ref('')
const errorMsg = ref('')
const isLight = ref(false)
const showCloseDialog = ref(false)
const logExpanded = ref(false)
const searchQuery = ref('')
const toolbarMenuOpen = ref(false)

let mq: MediaQueryList | null = null

const filteredTunnels = computed(() => {
  const q = searchQuery.value.trim().toLowerCase()
  if (!q) return tunnels.value
  return tunnels.value.filter((t) =>
    `${t.id} ${t.sshUser}@${t.sshHost}:${t.sshPort} ${t.localHost}:${t.localPort} ${t.remotePort}`
      .toLowerCase()
      .includes(q),
  )
})

const filteredHosts = computed(() => {
  const q = searchQuery.value.trim().toLowerCase()
  if (!q) return hosts.value
  return hosts.value.filter((h) =>
    `${h.name} ${h.SSHUser}@${h.SSHHost}:${h.SSHPort} ${h.LocalHost}:${h.LocalPort} ${h.RemotePort}`
      .toLowerCase()
      .includes(q),
  )
})

function onThemeChange(e: MediaQueryListEvent | MediaQueryList) {
  isLight.value = e.matches
}

function toggleLogExpand() {
  logExpanded.value = !logExpanded.value
}

function onKeydown(e: KeyboardEvent) {
  if (e.key === 'Escape') {
    if (toolbarMenuOpen.value) toolbarMenuOpen.value = false
    else if (logExpanded.value) logExpanded.value = false
  }
}

function onDocumentClick() {
  toolbarMenuOpen.value = false
}

onMounted(async () => {
  mq = window.matchMedia('(prefers-color-scheme: light)')
  onThemeChange(mq)
  mq.addEventListener('change', onThemeChange)
  window.addEventListener('keydown', onKeydown)
  document.addEventListener('click', onDocumentClick)
  const cfg = await GetConfig()
  if (cfg) config.value = cfg

  const tuns = await GetTunnels()
  if (tuns && tuns.length > 0) {
    tunnels.value = tuns
  }

  const saved = await GetHosts()
  if (saved) {
    hosts.value = saved
  }

  const ready = () => {
    EventsOn('log', (msg: string) => {
      logs.value.push(msg)
      if (logs.value.length > 200) logs.value.splice(0, logs.value.length - 200)
    })

    EventsOn('status', (status: string) => {
      if (status === 'connected') {
        connecting.value = false
        showForm.value = false
        viewMode.value = 'tunnels'
      } else if (status === 'disconnected') {
        connecting.value = false
        if (tunnels.value.length === 0 && !showForm.value) {
          viewMode.value = 'hosts'
        }
      } else if (status === 'connecting' || status === 'waiting') {
        connecting.value = true
      }
    })

    EventsOn('error', (msg: string) => {
      errorMsg.value = msg
      connecting.value = false
    })

    EventsOn('tunnels', (tuns: TunnelInfo[]) => {
      tunnels.value = tuns
    })

    EventsOn('hosts', (hs: SavedHost[]) => {
      hosts.value = hs
    })

    EventsOn('confirm-close', () => {
      showCloseDialog.value = true
    })
  }

  if (window.runtime) {
    ready()
  } else {
    window.addEventListener('runtime-ready', ready, { once: true })
  }
})

onUnmounted(() => {
  EventsOff('log')
  EventsOff('status')
  EventsOff('error')
  EventsOff('tunnels')
  EventsOff('hosts')
  EventsOff('confirm-close')
  mq?.removeEventListener('change', onThemeChange)
  window.removeEventListener('keydown', onKeydown)
  document.removeEventListener('click', onDocumentClick)
})

async function handleConnect(cfg: Config, password: string) {
  errorMsg.value = ''
  connecting.value = true
  await SaveConfig(cfg)
  config.value = cfg

  try {
    await Connect(
      cfg.SSHUser,
      cfg.SSHHost,
      cfg.SSHPort,
      cfg.LocalPort,
      cfg.RemotePort,
      password,
      cfg.LocalHost,
      cfg.RemoteCmd,
      cfg.DisconnectCmd,
      cfg.KeyPath || '',
    )
  } catch (e: any) {
    errorMsg.value = e.message || e.toString()
    connecting.value = false
  }
}

async function handleDisconnect(id: string) {
  await Disconnect(id)
}

async function handleDisconnectAll() {
  toolbarMenuOpen.value = false
  tunnels.value = []
  await DisconnectAll()
}

async function handleOpenBrowser(id: string) {
  await OpenBrowser(id)
}

async function handleMinimize() {
  toolbarMenuOpen.value = false
  await MinimizeToTray()
}

async function handleCloseApp() {
  showCloseDialog.value = false
  await ExitApp()
}

async function handleKeepInTray() {
  showCloseDialog.value = false
  await HideToTray()
}

function handleMakeMore() {
  viewMode.value = 'tunnels'
  showForm.value = true
  editingName.value = ''
}

function handleNewHost() {
  viewMode.value = 'hosts'
  showForm.value = true
  editingName.value = ''
}

function handleNewItem() {
  if (viewMode.value === 'hosts') handleNewHost()
  else handleMakeMore()
}

async function handleSaveHost(name: string, cfg: Config) {
  errorMsg.value = ''
  if (!name || !name.trim()) {
    errorMsg.value = 'Host name is required'
    return
  }
  try {
    await SaveConfig(cfg)
    config.value = cfg
    editingName.value = name.trim()
    await SaveHost(name.trim(), cfg)
  } catch (e: any) {
    errorMsg.value = e.message || e.toString()
  }
}

function handleConnectHost(host: SavedHost) {
  errorMsg.value = ''
  const cfg: Config = {
    LocalPort: host.LocalPort,
    RemotePort: host.RemotePort,
    SSHHost: host.SSHHost,
    SSHUser: host.SSHUser,
    SSHPort: host.SSHPort,
    LocalHost: host.LocalHost,
    RemoteCmd: host.RemoteCmd,
    DisconnectCmd: host.DisconnectCmd,
    KeyPath: host.KeyPath || '',
    WindowWidth: config.value.WindowWidth,
    WindowHeight: config.value.WindowHeight,
    WindowX: config.value.WindowX,
    WindowY: config.value.WindowY,
    WindowPosSet: config.value.WindowPosSet,
  }
  config.value = cfg
  connecting.value = true

  Connect(
    cfg.SSHUser,
    cfg.SSHHost,
    cfg.SSHPort,
    cfg.LocalPort,
    cfg.RemotePort,
    '',
    cfg.LocalHost,
    cfg.RemoteCmd,
    cfg.DisconnectCmd,
    cfg.KeyPath || '',
  ).catch((e: any) => {
    const msg = e?.message || e?.toString() || ''
    errorMsg.value = msg
    connecting.value = false
    if (msg.toLowerCase().includes('password')) {
      openFormForHost(host)
    }
  })
}

function handleEditHost(host: SavedHost) {
  openFormForHost(host)
}

function openFormForHost(host: SavedHost) {
  config.value = {
    LocalPort: host.LocalPort,
    RemotePort: host.RemotePort,
    SSHHost: host.SSHHost,
    SSHUser: host.SSHUser,
    SSHPort: host.SSHPort,
    LocalHost: host.LocalHost,
    RemoteCmd: host.RemoteCmd,
    DisconnectCmd: host.DisconnectCmd,
    KeyPath: host.KeyPath || '',
    WindowWidth: config.value.WindowWidth,
    WindowHeight: config.value.WindowHeight,
    WindowX: config.value.WindowX,
    WindowY: config.value.WindowY,
    WindowPosSet: config.value.WindowPosSet,
  }
  viewMode.value = 'hosts'
  editingName.value = host.name
  showForm.value = true
}

async function handleDeleteHost(name: string) {
  if (!window.confirm(`Delete host "${name}"?`)) return
  try {
    await DeleteHost(name)
    if (editingName.value === name) editingName.value = ''
  } catch (e: any) {
    errorMsg.value = e.message || e.toString()
  }
}
</script>

<template>
  <div class="app">
    <header class="toolbar">
      <div class="toolbar-left">
        <div class="tabs">
          <button
            class="tab-btn"
            :class="{ active: viewMode === 'tunnels' }"
            @click="viewMode = 'tunnels'"
          >
            Tunnels
            <span v-if="tunnels.length > 0" class="tab-count">{{ tunnels.length }}</span>
          </button>
          <button
            class="tab-btn"
            :class="{ active: viewMode === 'hosts' }"
            @click="viewMode = 'hosts'"
          >
            Hosts
          </button>
        </div>
      </div>

      <div class="toolbar-center">
        <div class="search-box">
          <svg class="search-icon" viewBox="0 0 16 16" width="13" height="13" aria-hidden="true">
            <circle cx="7" cy="7" r="4.5" fill="none" stroke="currentColor" stroke-width="1.5" />
            <path d="M10.5 10.5L14 14" fill="none" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" />
          </svg>
          <input
            v-model="searchQuery"
            type="text"
            class="search-input"
            :placeholder="viewMode === 'tunnels' ? 'Filter tunnels...' : 'Filter hosts...'"
          />
          <button v-if="searchQuery" class="search-clear" @click="searchQuery = ''">&times;</button>
        </div>
      </div>

      <div class="toolbar-right">
        <button class="btn btn-primary new-btn" @click="handleNewItem">
          <span class="new-full">{{ viewMode === 'hosts' ? '+ New Host' : '+ New Tunnel' }}</span>
          <span class="new-short">+</span>
        </button>
        <div class="menu-wrap" @click.stop>
          <button
            class="icon-btn"
            title="More actions"
            aria-label="More actions"
            @click="toolbarMenuOpen = !toolbarMenuOpen"
          >
            •••
          </button>
          <div v-if="toolbarMenuOpen" class="dropdown-menu">
            <button class="menu-item" @click="handleMinimize">Minimize to Tray</button>
            <button class="menu-item danger" :disabled="tunnels.length === 0" @click="handleDisconnectAll">
              Disconnect All
            </button>
          </div>
        </div>
      </div>
    </header>

    <div v-if="errorMsg" class="error-bar">
      {{ errorMsg }}
      <button class="error-close" @click="errorMsg = ''">&times;</button>
    </div>

    <main class="main-content">
      <Transition name="view" mode="out-in">
        <div v-if="viewMode === 'hosts'" key="hosts" class="view-wrap">
          <HostsView
            :hosts="filteredHosts"
            @connect="handleConnectHost"
            @edit="handleEditHost"
            @delete="handleDeleteHost"
          />
        </div>

        <div v-else key="tunnels" class="view-wrap">
          <TunnelsView
            :tunnels="filteredTunnels"
            @open-browser="handleOpenBrowser"
            @disconnect="handleDisconnect"
          />
        </div>
      </Transition>
    </main>

    <LogView :logs="logs" :expanded="logExpanded" @toggle-expand="toggleLogExpand" />

    <Transition name="progress">
      <div v-if="connecting" class="connect-progress" role="progressbar" aria-label="Connecting">
        <div class="connect-progress-track">
          <div class="connect-progress-bar"></div>
        </div>
        <span class="connect-progress-label">Establishing SSH tunnel...</span>
      </div>
    </Transition>

    <Transition name="dialog">
      <div v-if="showForm" class="dialog-overlay" @click.self="!connecting && (showForm = false)">
        <div class="form-modal">
          <div class="form-modal-head">
            <span class="form-modal-title">{{ editingName ? 'Edit Host' : 'New Tunnel' }}</span>
            <button class="icon-btn" :disabled="connecting" @click="showForm = false">&times;</button>
          </div>
          <div class="form-modal-body">
            <Form
              :config="config"
              :connecting="connecting"
              :initial-name="editingName"
              @connect="handleConnect"
              @save="handleSaveHost"
            />
            <div v-if="!connecting" class="btn-row-centered">
              <button class="btn btn-secondary cancel-btn" @click="showForm = false">Cancel</button>
            </div>
          </div>
        </div>
      </div>
    </Transition>

    <Transition name="dialog">
      <div v-if="showCloseDialog" class="dialog-overlay" @click.self="handleKeepInTray">
        <div class="dialog-box">
          <h2 class="dialog-title">Close FishTun?</h2>
          <p class="dialog-text">
            Keep FishTun running in the system tray, or quit the application and disconnect all tunnels?
          </p>
          <div class="dialog-actions">
            <button class="btn btn-primary" @click="handleKeepInTray">System tray</button>
            <button class="btn btn-danger" @click="handleCloseApp">Close app</button>
          </div>
        </div>
      </div>
    </Transition>
  </div>
</template>

<style>
:root {
  --bg-primary: #12121e;
  --bg-secondary: #1a1a2e;
  --bg-card: #16213e;
  --text-primary: #e0e0e0;
  --text-secondary: #a0a0b0;
  --btn-secondary-bg: #2a2a4a;
  --btn-secondary-bg-hover: #35355c;
  --btn-secondary-text: #d8d8e6;
  --btn-secondary-text-hover: #ffffff;
  --btn-secondary-border: #3a3a5f;
  --btn-secondary-border-hover: #4361ee;
  --btn-secondary-shadow: rgba(67, 97, 238, 0.30);
  --accent: #4361ee;
  --accent-hover: #3a56d4;
  --success: #50dc78;
  --danger: #e74c3c;
  --danger-hover: #c0392b;
  --border: #2a2a4a;
  --error-bg: #4a1520;
  --error-text: #ff6b6b;
}

@media (prefers-color-scheme: light) {
  :root {
    --bg-primary: #f0f0f2;
    --bg-secondary: #ffffff;
    --bg-card: #ffffff;
    --text-primary: #1d1d1f;
    --text-secondary: #6e6e73;
    --btn-secondary-bg: #e6e6ea;
    --btn-secondary-bg-hover: #dcdce2;
    --btn-secondary-text: #3a3a44;
    --btn-secondary-text-hover: #1d1d1f;
    --btn-secondary-border: #cfcfd6;
    --btn-secondary-border-hover: #4361ee;
    --btn-secondary-shadow: rgba(67, 97, 238, 0.20);
    --accent: #4361ee;
    --accent-hover: #3a56d4;
    --success: #34c759;
    --danger: #ff3b30;
    --danger-hover: #d62d20;
    --border: #d2d2d7;
    --error-bg: #fce8e8;
    --error-text: #c0392b;
  }
}

* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

@keyframes gradientShift {
  0% { background-position: 0% 50%; }
  50% { background-position: 100% 50%; }
  100% { background-position: 0% 50%; }
}

@keyframes fadeSlideUp {
  from { opacity: 0; transform: translateY(12px); }
  to { opacity: 1; transform: translateY(0); }
}

@keyframes slideDown {
  from { max-height: 0; opacity: 0; }
  to { max-height: 60px; opacity: 1; }
}

body {
  font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif;
  background: linear-gradient(-45deg, #12121e, #1a1a2e, #16213e, #0f0f1a);
  background-size: 400% 400%;
  animation: gradientShift 15s ease infinite;
  color: var(--text-primary);
  overflow: hidden;
}

@media (prefers-color-scheme: light) {
  body {
    background: linear-gradient(-45deg, #f0f0f2, #ffffff, #e8e8ec, #f5f5f7);
    background-size: 400% 400%;
    animation: gradientShift 15s ease infinite;
  }
}

.app {
  display: flex;
  flex-direction: column;
  height: 100vh;
  overflow: hidden;
  animation: fadeSlideUp 0.4s ease-out;
}

/* Toolbar */
.toolbar {
  display: flex;
  align-items: center;
  gap: 12px;
  height: 48px;
  padding: 0 12px;
  border-bottom: 1px solid var(--border);
  background: var(--bg-secondary);
  flex-shrink: 0;
  min-width: 0;
}

.toolbar-left {
  display: flex;
  align-items: center;
  gap: 8px;
  flex-shrink: 0;
}

.toolbar-center {
  flex: 1 1 0;
  display: flex;
  justify-content: center;
  min-width: 0;
}

.toolbar-right {
  display: flex;
  align-items: center;
  gap: 8px;
  flex-shrink: 0;
}

.tabs {
  display: flex;
  gap: 4px;
  background: var(--bg-primary);
  border: 1px solid var(--border);
  border-radius: 8px;
  padding: 3px;
  flex-shrink: 0;
}

.tab-btn {
  display: inline-flex;
  align-items: center;
  gap: 6px;
  padding: 5px 12px;
  border: none;
  border-radius: 6px;
  background: transparent;
  color: var(--text-secondary);
  font-size: 13px;
  font-weight: 600;
  cursor: pointer;
  white-space: nowrap;
  transition: background 0.2s, color 0.2s;
}

.tab-btn:hover {
  color: var(--text-primary);
}

.tab-btn.active {
  background: var(--accent);
  color: white;
}

.tab-count {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  min-width: 18px;
  height: 18px;
  padding: 0 5px;
  border-radius: 9px;
  background: rgba(255, 255, 255, 0.22);
  font-size: 11px;
  font-weight: 700;
  line-height: 1;
}

.tab-btn:not(.active) .tab-count {
  background: var(--btn-secondary-bg);
  color: var(--text-secondary);
}

.search-box {
  position: relative;
  display: flex;
  align-items: center;
  width: min(320px, 100%);
  min-width: 0;
}

.search-icon {
  position: absolute;
  left: 9px;
  color: var(--text-secondary);
  pointer-events: none;
}

.search-input {
  width: 100%;
  height: 32px;
  padding: 0 28px 0 28px;
  border: 1px solid var(--border);
  border-radius: 8px;
  background: var(--bg-primary);
  color: var(--text-primary);
  font-size: 13px;
  outline: none;
  transition: border-color 0.2s, box-shadow 0.2s;
}

.search-input:focus {
  border-color: var(--accent);
  box-shadow: 0 0 0 3px rgba(67, 97, 238, 0.2);
}

.search-input::placeholder {
  color: var(--text-secondary);
  opacity: 0.7;
}

.search-clear {
  position: absolute;
  right: 6px;
  background: none;
  border: none;
  color: var(--text-secondary);
  font-size: 16px;
  line-height: 1;
  cursor: pointer;
  padding: 0 2px;
}

.search-clear:hover {
  color: var(--text-primary);
}

.new-btn {
  height: 32px;
  padding: 0 14px;
  white-space: nowrap;
  flex-shrink: 0;
}

.new-btn .new-short {
  display: none;
}

@media (max-width: 560px) {
  .toolbar {
    gap: 6px;
    padding: 0 8px;
  }

  .tab-btn {
    padding: 5px 8px;
    font-size: 12px;
  }

  .new-btn {
    padding: 0 10px;
  }

  .new-btn .new-full {
    display: none;
  }

  .new-btn .new-short {
    display: inline;
  }
}

@media (max-width: 420px) {
  .toolbar-center {
    display: none;
  }
}

.icon-btn {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  width: 32px;
  height: 32px;
  border: 1px solid var(--border);
  border-radius: 8px;
  background: var(--bg-primary);
  color: var(--text-secondary);
  font-size: 14px;
  font-weight: 700;
  letter-spacing: 1px;
  cursor: pointer;
  transition: color 0.2s, background 0.2s, border-color 0.2s;
}

.icon-btn:hover:not(:disabled) {
  color: var(--text-primary);
  background: var(--btn-secondary-bg);
  border-color: var(--btn-secondary-border-hover);
}

.icon-btn:disabled {
  opacity: 0.4;
  cursor: not-allowed;
}

.menu-wrap {
  position: relative;
}

.dropdown-menu {
  position: absolute;
  top: calc(100% + 6px);
  right: 0;
  z-index: 200;
  min-width: 170px;
  padding: 4px;
  border: 1px solid var(--border);
  border-radius: 8px;
  background: var(--bg-secondary);
  box-shadow: 0 12px 32px rgba(0, 0, 0, 0.4);
  display: flex;
  flex-direction: column;
  gap: 2px;
}

.menu-item {
  padding: 7px 10px;
  border: none;
  border-radius: 6px;
  background: transparent;
  color: var(--text-primary);
  font-size: 13px;
  text-align: left;
  cursor: pointer;
  transition: background 0.15s;
}

.menu-item:hover:not(:disabled) {
  background: var(--btn-secondary-bg);
}

.menu-item.danger {
  color: var(--danger);
}

.menu-item:disabled {
  opacity: 0.4;
  cursor: not-allowed;
}

.main-content {
  flex: 1;
  min-height: 0;
  overflow-y: auto;
  padding: 12px;
}

.view-wrap {
  display: flex;
  flex-direction: column;
}

.error-bar {
  background: var(--error-bg);
  color: var(--error-text);
  padding: 8px 12px;
  font-size: 13px;
  display: flex;
  justify-content: space-between;
  align-items: center;
  overflow: hidden;
  flex-shrink: 0;
  animation: slideDown 0.3s ease-out;
}

.error-close {
  background: none;
  border: none;
  color: var(--error-text);
  font-size: 18px;
  cursor: pointer;
  padding: 0 4px;
}

.spinner {
  display: inline-block;
  width: 14px;
  height: 14px;
  border: 2px solid rgba(255,255,255,0.3);
  border-top-color: white;
  border-radius: 50%;
  animation: spin 0.7s linear infinite;
  vertical-align: middle;
  margin-right: 6px;
}

@keyframes spin {
  to { transform: rotate(360deg); }
}

.connecting-bar {
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 8px;
  margin-top: 12px;
  padding: 10px;
  background: var(--bg-card);
  border: 1px solid var(--border);
  border-radius: 8px;
  font-size: 13px;
  color: var(--text-secondary);
}

.btn-row-centered {
  display: flex;
  justify-content: center;
  margin-top: 12px;
}

.view-enter-active {
  animation: fadeSlideUp 0.25s ease-out;
}

.view-leave-active {
  animation: fadeSlideUp 0.15s ease-in reverse;
}

.btn {
  position: relative;
  overflow: hidden;
  padding: 8px 20px;
  border-radius: 6px;
  border: none;
  font-size: 13px;
  font-weight: 600;
  cursor: pointer;
  transform-origin: center;
  transition: background 0.2s, transform 0.15s, box-shadow 0.2s;
}

.btn::before {
  content: '';
  position: absolute;
  top: 0;
  left: 0;
  width: 50%;
  height: 100%;
  background: linear-gradient(90deg, transparent, rgba(255,255,255,0.35), transparent);
  transform: translateX(-150%) skewX(-20deg);
  transition: transform 0.6s ease;
  pointer-events: none;
}

.btn:hover::before {
  transform: translateX(150%) skewX(-20deg);
}

.btn:active:not(:disabled) {
  transform: scaleY(0.9);
}

.btn-secondary {
  background: var(--btn-secondary-bg);
  color: var(--btn-secondary-text);
  border: 1px solid var(--btn-secondary-border);
}

.btn-secondary:hover {
  background: var(--btn-secondary-bg-hover);
  border-color: var(--btn-secondary-border-hover);
  color: var(--btn-secondary-text-hover);
  box-shadow: 0 4px 14px var(--btn-secondary-shadow);
}

.btn-danger {
  background: var(--danger);
  color: white;
}

.btn-primary {
  background: var(--accent);
  color: white;
}

.btn-primary:hover {
  background: var(--accent-hover);
  box-shadow: 0 4px 14px rgba(67, 97, 238, 0.4);
}

.btn-danger:hover {
  background: var(--danger-hover);
  box-shadow: 0 4px 14px rgba(231,76,60,0.4);
}

.dialog-overlay {
  position: fixed;
  inset: 0;
  z-index: 1000;
  display: flex;
  align-items: center;
  justify-content: center;
  background: rgba(0, 0, 0, 0.55);
  backdrop-filter: blur(2px);
}

.form-modal {
  width: min(560px, 92vw);
  max-height: 88vh;
  display: flex;
  flex-direction: column;
  border-radius: 10px;
  border: 1px solid var(--border);
  background: var(--bg-secondary);
  box-shadow: 0 18px 48px rgba(0, 0, 0, 0.45);
  animation: fadeSlideUp 0.2s ease-out;
  overflow: hidden;
}

.form-modal-head {
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 10px 12px;
  border-bottom: 1px solid var(--border);
  flex-shrink: 0;
}

.form-modal-title {
  font-size: 14px;
  font-weight: 700;
  color: var(--text-primary);
}

.form-modal-body {
  padding: 12px;
  overflow-y: auto;
}

.form-modal-body :deep(.form-card) {
  background: transparent;
  border: none;
  border-radius: 0;
  padding: 0;
  animation: none;
}

.dialog-box {
  width: min(360px, 88vw);
  padding: 20px;
  border-radius: 10px;
  border: 1px solid var(--border);
  background: var(--bg-secondary);
  box-shadow: 0 18px 48px rgba(0, 0, 0, 0.45);
  animation: fadeSlideUp 0.2s ease-out;
}

.dialog-title {
  font-size: 16px;
  margin-bottom: 10px;
  color: var(--accent);
  text-align: center;
}

.dialog-text {
  font-size: 13px;
  line-height: 1.5;
  color: var(--text-secondary);
  text-align: center;
  margin-bottom: 18px;
}

.dialog-actions {
  display: flex;
  justify-content: center;
  gap: 10px;
}

.dialog-enter-active,
.dialog-leave-active {
  transition: opacity 0.18s ease;
}

.dialog-enter-from,
.dialog-leave-to {
  opacity: 0;
}

.connect-progress {
  position: fixed;
  left: 0;
  right: 0;
  bottom: 0;
  z-index: 1500;
  display: flex;
  flex-direction: column;
  gap: 4px;
  padding: 6px 12px 8px;
  background: var(--bg-secondary);
  border-top: 1px solid var(--border);
  box-shadow: 0 -6px 20px rgba(0, 0, 0, 0.25);
}

.connect-progress-track {
  position: relative;
  height: 4px;
  border-radius: 2px;
  background: var(--border);
  overflow: hidden;
}

.connect-progress-bar {
  position: absolute;
  top: 0;
  left: 0;
  height: 100%;
  width: 40%;
  border-radius: 2px;
  background: linear-gradient(90deg, var(--accent), #7b93ff, var(--accent));
  animation: progressIndeterminate 1.2s ease-in-out infinite;
}

.connect-progress-label {
  font-size: 11px;
  color: var(--text-secondary);
  text-align: center;
}

@keyframes progressIndeterminate {
  0% { left: -40%; }
  100% { left: 100%; }
}

.progress-enter-active,
.progress-leave-active {
  transition: opacity 0.2s ease, transform 0.2s ease;
}

.progress-enter-from,
.progress-leave-to {
  opacity: 0;
  transform: translateY(100%);
}
</style>
