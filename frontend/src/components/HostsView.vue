<script setup lang="ts">
import { ref, onMounted, onUnmounted } from 'vue'
import type { SavedHost } from '../types'

defineProps<{
  hosts: SavedHost[]
}>()

const emit = defineEmits<{
  (e: 'connect', host: SavedHost): void
  (e: 'edit', host: SavedHost): void
  (e: 'delete', name: string): void
}>()

const openMenuName = ref<string | null>(null)

function toggleMenu(name: string, e: MouseEvent) {
  e.stopPropagation()
  openMenuName.value = openMenuName.value === name ? null : name
}

function closeMenu() {
  openMenuName.value = null
}

onMounted(() => document.addEventListener('click', closeMenu))
onUnmounted(() => document.removeEventListener('click', closeMenu))
</script>

<template>
  <div class="rows">
    <div v-if="hosts.length === 0" class="empty-hint">
      No saved hosts yet. Press "+ New Host" to create one.
    </div>

    <TransitionGroup name="row">
      <div v-for="host in hosts" :key="host.name" class="row">
        <div class="col-id">
          <span class="status-dot"></span>
          <div class="id-text">
            <span class="row-title" :title="host.name">{{ host.name }}</span>
            <span class="row-sub" :title="`${host.SSHUser}@${host.SSHHost}:${host.SSHPort}`">
              {{ host.SSHUser }}@{{ host.SSHHost }}:{{ host.SSHPort }}
            </span>
          </div>
        </div>

        <div class="col-route" :title="`${host.LocalHost}:${host.LocalPort} → 127.0.0.1:${host.RemotePort}`">
          {{ host.LocalHost }}:{{ host.LocalPort }} → 127.0.0.1:{{ host.RemotePort }}
        </div>

        <div class="col-actions">
          <button class="connect-btn" @click="emit('connect', host)">Connect</button>

          <button class="icon-action hover-only" title="Edit" aria-label="Edit" @click="emit('edit', host)">
            <svg viewBox="0 0 16 16" width="14" height="14" aria-hidden="true">
              <path
                d="M11.5 2.5l2 2L5 13H3v-2z"
                fill="none"
                stroke="currentColor"
                stroke-width="1.5"
                stroke-linejoin="round"
              />
            </svg>
          </button>

          <button
            class="icon-action hover-only danger"
            title="Delete"
            aria-label="Delete"
            @click="emit('delete', host.name)"
          >
            <svg viewBox="0 0 16 16" width="14" height="14" aria-hidden="true">
              <path
                d="M3 4.5h10M6.5 4.5V3h3v1.5M5 4.5l.5 8.5h5l.5-8.5"
                fill="none"
                stroke="currentColor"
                stroke-width="1.5"
                stroke-linecap="round"
                stroke-linejoin="round"
              />
            </svg>
          </button>

          <div class="menu-wrap" @click.stop>
            <button
              class="icon-action"
              title="More actions"
              aria-label="More actions"
              @click="toggleMenu(host.name, $event)"
            >
              •••
            </button>
            <div v-if="openMenuName === host.name" class="dropdown-menu">
              <button class="menu-item" @click="emit('edit', host); closeMenu()">Edit</button>
              <button class="menu-item danger" @click="emit('delete', host.name); closeMenu()">Delete</button>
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

  .connect-btn {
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
  background: var(--text-secondary);
  opacity: 0.5;
  flex-shrink: 0;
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

.connect-btn {
  height: 30px;
  padding: 0 12px;
  border: none;
  border-radius: 6px;
  background: var(--accent);
  color: white;
  font-size: 12px;
  font-weight: 600;
  cursor: pointer;
  transition: background 0.2s, box-shadow 0.2s;
}

.connect-btn:hover {
  background: var(--accent-hover);
  box-shadow: 0 4px 14px rgba(67, 97, 238, 0.35);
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
  transition: color 0.2s, background 0.2s, border-color 0.2s, opacity 0.15s;
}

.icon-action:hover {
  color: var(--text-primary);
  background: var(--btn-secondary-bg);
  border-color: var(--btn-secondary-border-hover);
}

.icon-action.danger:hover {
  color: var(--danger);
  border-color: var(--danger);
}

.hover-only {
  opacity: 0;
  pointer-events: none;
}

.row:hover .hover-only,
.row:focus-within .hover-only {
  opacity: 1;
  pointer-events: auto;
}

.menu-wrap {
  position: relative;
}

.dropdown-menu {
  position: absolute;
  top: calc(100% + 6px);
  right: 0;
  z-index: 200;
  min-width: 140px;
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
