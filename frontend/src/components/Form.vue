<script setup lang="ts">
import { reactive, watch } from 'vue'
import type { Config } from '../types'
import { PickKeyFile } from '../../wailsjs/go/main/App'

const props = defineProps<{
  config: Config
  connecting: boolean
  initialName?: string
}>()

const emit = defineEmits<{
  (e: 'connect', config: Config, password: string): void
  (e: 'save', name: string, config: Config): void
}>()

const form = reactive({
  hostName: props.initialName || '',
  localPort: props.config.LocalPort.toString(),
  remotePort: props.config.RemotePort.toString(),
  sshHost: props.config.SSHHost,
  sshUser: props.config.SSHUser,
  sshPort: props.config.SSHPort.toString(),
  localHost: props.config.LocalHost || '127.0.0.1',
  password: '',
  remoteCmd: props.config.RemoteCmd,
  disconnectCmd: props.config.DisconnectCmd,
  keyPath: props.config.KeyPath || '',
})

watch(() => props.initialName, (name) => {
  form.hostName = name || ''
})

watch(() => ({ ...props.config }), (cfg) => {
  form.localPort = cfg.LocalPort.toString()
  form.remotePort = cfg.RemotePort.toString()
  form.sshHost = cfg.SSHHost
  form.sshUser = cfg.SSHUser
  form.sshPort = cfg.SSHPort.toString()
  form.localHost = cfg.LocalHost || '127.0.0.1'
  form.remoteCmd = cfg.RemoteCmd
  form.disconnectCmd = cfg.DisconnectCmd
  form.keyPath = cfg.KeyPath || ''
})

function parsePort(s: string, def: number): number {
  const v = parseInt(s, 10)
  return isNaN(v) || v < 1 || v > 65535 ? def : v
}

function buildConfig(): Config {
  return {
    LocalPort: parsePort(form.localPort, 4096),
    RemotePort: parsePort(form.remotePort, 8080),
    SSHHost: form.sshHost,
    SSHUser: form.sshUser,
    SSHPort: parsePort(form.sshPort, 22),
    LocalHost: form.localHost,
    RemoteCmd: form.remoteCmd,
    DisconnectCmd: form.disconnectCmd,
    KeyPath: form.keyPath.trim(),
    WindowWidth: props.config.WindowWidth || 0,
    WindowHeight: props.config.WindowHeight || 0,
    WindowX: props.config.WindowX || 0,
    WindowY: props.config.WindowY || 0,
    WindowPosSet: props.config.WindowPosSet || false,
  }
}

async function pickKeyFile() {
  try {
    const path = await PickKeyFile()
    if (path) form.keyPath = path
  } catch (e) {
    console.error('PickKeyFile failed', e)
  }
}

function handleSubmit() {
  emit('connect', buildConfig(), form.password)
}

function handleSave() {
  emit('save', form.hostName, buildConfig())
}
</script>

<template>
  <div class="form-card">
    <div class="section-title">Saved Host</div>
    <div class="field">
      <label>Name</label>
      <input v-model="form.hostName" type="text" placeholder="my-server" :disabled="connecting" />
    </div>

    <div class="section-title">Tunnel Ports</div>
    <div class="field">
      <label>Local</label>
      <input v-model="form.localPort" type="text" placeholder="2222" :disabled="connecting" />
    </div>
    <div class="field">
      <label>Bind</label>
      <select v-model="form.localHost" :disabled="connecting">
        <option value="127.0.0.1">127.0.0.1</option>
        <option value="0.0.0.0">0.0.0.0</option>
      </select>
    </div>
    <div class="field">
      <label>Remote</label>
      <input v-model="form.remotePort" type="text" placeholder="8080" :disabled="connecting" />
    </div>

    <div class="section-title">SSH Connection</div>
    <div class="field">
      <label>Host</label>
      <input v-model="form.sshHost" type="text" placeholder="my.server.com" :disabled="connecting" />
    </div>
    <div class="field">
      <label>User</label>
      <input v-model="form.sshUser" type="text" placeholder="root" :disabled="connecting" />
    </div>
    <div class="field">
      <label>Port</label>
      <input v-model="form.sshPort" type="text" placeholder="22" :disabled="connecting" />
    </div>
    <div class="field">
      <label>Password</label>
      <input v-model="form.password" type="password" placeholder="leave empty for key auth" :disabled="connecting" />
    </div>
    <div class="field">
      <label>Key</label>
      <div class="key-row">
        <input v-model="form.keyPath" type="text" placeholder="~/.ssh/id_rsa (default)" :disabled="connecting" />
        <button class="btn btn-secondary key-browse" type="button" :disabled="connecting" @click="pickKeyFile">
          Browse
        </button>
      </div>
    </div>

    <div class="section-title">Remote Command</div>
    <div class="field">
      <label>Command</label>
      <input v-model="form.remoteCmd" type="text" placeholder="e.g. myapp --port 8080" :disabled="connecting" />
    </div>

    <div class="section-title">Disconnect Command (optional)</div>
    <div class="field">
      <label>Command</label>
      <input v-model="form.disconnectCmd" type="text" placeholder="kill ... / leave empty" :disabled="connecting" />
    </div>

    <div class="btn-row">
      <button class="btn btn-secondary" :disabled="connecting" @click="handleSave">
        Save
      </button>
      <button class="btn btn-primary" :disabled="connecting" @click="handleSubmit">
        {{ connecting ? 'Connecting...' : 'Connect' }}
      </button>
    </div>
  </div>
</template>

<style scoped>
@keyframes cardIn {
  from { opacity: 0; transform: scale(0.95) translateY(8px); }
  to { opacity: 1; transform: scale(1) translateY(0); }
}

@keyframes shimmer {
  0% { background-position: -200% center; }
  100% { background-position: 200% center; }
}

.form-card {
  background: var(--bg-card);
  border: 1px solid var(--border);
  border-radius: 10px;
  padding: 16px;
  animation: cardIn 0.5s ease-out;
}

.section-title {
  font-size: 13px;
  font-weight: 600;
  color: var(--text-secondary);
  text-transform: uppercase;
  letter-spacing: 0.5px;
  margin: 12px 0 8px;
}

.section-title:first-child {
  margin-top: 0;
}

.field {
  display: flex;
  align-items: center;
  margin-bottom: 8px;
}

.field label {
  width: 72px;
  font-size: 13px;
  color: var(--text-secondary);
  flex-shrink: 0;
}

.field input {
  flex: 1;
  background: var(--bg-secondary);
  border: 1px solid var(--border);
  border-radius: 6px;
  padding: 8px 10px;
  color: var(--text-primary);
  font-size: 13px;
  outline: none;
  transition: border-color 0.3s, box-shadow 0.3s;
}

.field input:focus {
  border-color: var(--accent);
  box-shadow: 0 0 0 3px rgba(67,97,238,0.25);
}

.field input:disabled {
  opacity: 0.5;
}

.field select {
  flex: 1;
  background: var(--bg-secondary);
  border: 1px solid var(--border);
  border-radius: 6px;
  padding: 8px 10px;
  color: var(--text-primary);
  font-size: 13px;
  outline: none;
  transition: border-color 0.3s, box-shadow 0.3s;
  cursor: pointer;
  appearance: auto;
}

.field select:focus {
  border-color: var(--accent);
  box-shadow: 0 0 0 3px rgba(67,97,238,0.25);
}

.field select:disabled {
  opacity: 0.5;
}

.key-row {
  flex: 1;
  display: flex;
  align-items: center;
  gap: 6px;
  min-width: 0;
}

.key-row input {
  min-width: 0;
}

.key-browse {
  flex-shrink: 0;
  padding: 8px 12px;
  white-space: nowrap;
}

.key-browse:disabled {
  opacity: 0.5;
  cursor: not-allowed;
}

.btn-row {
  display: flex;
  justify-content: flex-end;
  margin-top: 16px;
  gap: 8px;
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

.btn:hover:not(:disabled)::before {
  transform: translateX(150%) skewX(-20deg);
}

.btn:active:not(:disabled) {
  transform: scaleY(0.9);
}

.btn-primary {
  background: var(--accent);
  color: white;
}

.btn-primary:hover:not(:disabled) {
  background: var(--accent-hover);
  box-shadow: 0 4px 14px rgba(67,97,238,0.35);
}

.btn-primary:disabled {
  opacity: 0.5;
  cursor: not-allowed;
  background: linear-gradient(90deg, var(--accent), var(--accent-hover), var(--accent));
  background-size: 200% 100%;
  animation: shimmer 1.5s linear infinite;
}

.btn-secondary {
  background: var(--btn-secondary-bg);
  color: var(--btn-secondary-text);
  border: 1px solid var(--btn-secondary-border);
}

.btn-secondary:hover:not(:disabled) {
  background: var(--btn-secondary-bg-hover);
  border-color: var(--btn-secondary-border-hover);
  color: var(--btn-secondary-text-hover);
  box-shadow: 0 4px 14px var(--btn-secondary-shadow);
}
</style>
