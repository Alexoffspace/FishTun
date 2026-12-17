<script setup lang="ts">
import { ref, onMounted, onUnmounted } from 'vue'
import type { TunnelInfo } from '../types'

defineProps<{
  tunnels: TunnelInfo[]
}>()

const emit = defineEmits<{
  (e: 'open-browser', id: string): void
  (e: 'disconnect', id: string): void
}>()

const openMenuId = ref<string | null>(null)

function toggleMenu(id: string, e: MouseEvent) {
  e.stopPropagation()
  openMenuId.value = openMenuId.value === id ? null : id
}

function closeMenu() {
  openMenuId.value = null
}

onMounted(() => document.addEventListener('click', closeMenu))
onUnmounted(() => document.removeEventListener('click', closeMenu))
</script>

<template>
  <div class="rows">
    <div v-if="tunnels.length === 0" class="empty-hint">
      No active tunnels. Press "+ New Tunnel" to connect.
    </div>

    <TransitionGroup name="row">
      <div v-for="tunnel in tunnels" :key="tunnel.id" class="row">
        <div class="col-id">
          <span class="status-dot"></span>
          <div class="id-text">
            <span class="row-title" :title="tunnel.id">{{ tunnel.id }}</span>
            <span class="row-sub" :title="`${tunnel.sshUser}@${tunnel.sshHost}:${tunnel.sshPort}`">
              {{ tunnel.sshUser }}@{{ tunnel.sshHost }}:{{ tunnel.sshPort }}
            </span>
          </div>
        </div>

        <div class="col-route" :title="`${tunnel.localHost}:${tunnel.localPort} → 127.0.0.1:${tunnel.remotePort}`">
          {{ tunnel.localHost }}:{{ tunnel.localPort }} → 127.0.0.1:{{ tunnel.remotePort }}
        </div>

        <div class="col-actions">
          <button
            class="icon-action"
            title="Open in browser"
            aria-label="Open in browser"
            @click="emit('open-browser', tunnel.id)"
          >
            <svg viewBox="0 0 16 16" width="14" height="14" aria-hidden="true">
              <path
                d="M6.5 3.5H3.5a1 1 0 0 0-1 1v8a1 1 0 0 0 1 1h8a1 1 0 0 0 1-1v-3M9.5 2.5h4v4M13.5 2.5L7.5 8.5"
                fill="none"
                stroke="currentColor"
                stroke-width="1.5"
                stroke-linecap="round"
                stroke-linejoin="round"
              />
            </svg>
          </button>

          <button class="stop-btn" @click="emit('disconnect', tunnel.id)">Stop</button>

          <div class="menu-wrap" @click.stop>
            <button
              class="icon-action"
              title="More actions"
              aria-label="More actions"
              @click="toggleMenu(tunnel.id, $event)"
            >
              •••
            </button>
            <div v-if="openMenuId === tunnel.id" class="dropdown-menu">
              <button class="menu-item" @click="emit('open-browser', tunnel.id); closeMenu()">
                Open in browser
              </button>
              <button class="menu-item danger" @click="emit('disconnect', tunnel.id); closeMenu()">
                Disconnect
              </button>
            </div>
          </div>
        </div>
      </div>
    </TransitionGroup>
  </div>
</template>

<style scoped>
@keyframes fadeSlideUp {
  from { opacity: 0; transform: translateY(8px); }
  to { opacity: 1; transform: translateY(0); }
}

@keyframes pulseDot {
  0%, 100% { transform: scale(1); opacity: 1; }
  50% { transform: scale(1.4); opacity: 0.7; }
}

.rows {
  display: flex;
  flex-direction: column;
  gap: 6px;
}

.empty-hint {
  font-size: 13px;
  color: var(--text-secondary);
  text-align: center;
  padding: 24px 12px;
}

.row {
  display: grid;
  grid-template-columns: minmax(0, 1.2fr) minmax(0, 1.6fr) auto;
  align-items: center;
  gap: 12px;
  height: 56px;
  padding: 0 12px;
  border: 1px solid var(--border);
  border-radius: 8px;
  background: var(--bg-card);
  transition: border-color 0.2s, background 0.2s;
}

.row:hover {
  border-color: var(--btn-secondary-border-hover);
}

@media (max-width: 640px) {
  .row {
    grid-template-columns: minmax(0, 1fr) auto;
    gap: 8px;
    padding: 0 8px;
  }

  .col-route {
    display: none;
  }
}

@media (max-width: 420px) {
  .col-actions {
    gap: 4px;
  }

  .icon-action {
    width: 28px;
    height: 28px;
  }

  .stop-btn {
    padding: 0 8px;
  }
}

.row-enter-active {
  animation: fadeSlideUp 0.25s ease-out;
}

.row-leave-active {
  transition: opacity 0.2s ease, transform 0.2s ease;
}

.row-leave-to {
  opacity: 0;
  transform: translateX(-16px);
}

.row-move {
  transition: transform 0.25s ease;
}

.col-id {
  display: flex;
  align-items: center;
  gap: 10px;
  min-width: 0;
}

.status-dot {
  width: 9px;
  height: 9px;
  border-radius: 50%;
  background: var(--success);
  flex-shrink: 0;
  animation: pulseDot 2s ease-in-out infinite;
}

.id-text {
  display: flex;
  flex-direction: column;
  min-width: 0;
}

.row-title {
  font-size: 13px;
  font-weight: 700;
  color: var(--text-primary);
  white-space: nowrap;
  overflow: hidden;
  text-overflow: ellipsis;
}

.row-sub {
  font-size: 12px;
  color: var(--text-secondary);
  white-space: nowrap;
  overflow: hidden;
  text-overflow: ellipsis;
}

.col-route {
  font-size: 12px;
  color: var(--text-secondary);
  white-space: nowrap;
  overflow: hidden;
  text-overflow: ellipsis;
  font-family: 'SF Mono', 'Fira Code', 'Consolas', monospace;
}

.col-actions {
  display: flex;
  align-items: center;
  gap: 6px;
  justify-content: flex-end;
  flex-shrink: 0;
}

.icon-action {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  width: 30px;
  height: 30px;
  border: 1px solid var(--border);
  border-radius: 6px;
  background: var(--bg-primary);
  color: var(--text-secondary);
  font-size: 13px;
  font-weight: 700;
  letter-spacing: 1px;
  cursor: pointer;
  transition: color 0.2s, background 0.2s, border-color 0.2s;
}

.icon-action:hover {
  color: var(--text-primary);
  background: var(--btn-secondary-bg);
  border-color: var(--btn-secondary-border-hover);
}

.stop-btn {
  height: 30px;
  padding: 0 12px;
  border: 1px solid var(--danger);
  border-radius: 6px;
  background: transparent;
  color: var(--danger);
  font-size: 12px;
  font-weight: 600;
  cursor: pointer;
  transition: background 0.2s, color 0.2s;
}

.stop-btn:hover {
  background: var(--danger);
  color: white;
}

.menu-wrap {
  position: relative;
}

.dropdown-menu {
  position: absolute;
  top: calc(100% + 6px);
  right: 0;
  z-index: 200;
  min-width: 160px;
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

.menu-item:hover {
  background: var(--btn-secondary-bg);
}

.menu-item.danger {
  color: var(--danger);
}
</style>
