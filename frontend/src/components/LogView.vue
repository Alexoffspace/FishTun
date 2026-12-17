<script setup lang="ts">
import { ref, computed, watch, nextTick } from 'vue'

const props = defineProps<{
  logs: string[]
  expanded: boolean
}>()

const emit = defineEmits<{
  (e: 'toggle-expand'): void
}>()

const logContainer = ref<HTMLDivElement | null>(null)

const lastLog = computed(() => (props.logs.length > 0 ? props.logs[props.logs.length - 1] : ''))

watch(
  () => props.logs.length,
  async () => {
    await nextTick()
    if (logContainer.value) {
      logContainer.value.scrollTop = logContainer.value.scrollHeight
    }
  },
)

watch(
  () => props.expanded,
  async () => {
    await nextTick()
    if (logContainer.value) {
      logContainer.value.scrollTop = logContainer.value.scrollHeight
    }
  },
)
</script>

<template>
  <footer class="log-drawer" :class="{ expanded }">
    <button
      class="log-bar"
      :title="expanded ? 'Collapse console' : 'Expand console'"
      :aria-expanded="expanded"
      @click="emit('toggle-expand')"
    >
      <span class="log-chevron" :class="{ up: expanded }" aria-hidden="true">
        <svg viewBox="0 0 16 16" width="12" height="12">
          <path
            d="M4 10l4-4 4 4"
            fill="none"
            stroke="currentColor"
            stroke-width="1.6"
            stroke-linecap="round"
            stroke-linejoin="round"
          />
        </svg>
      </span>
      <span class="log-label">Console</span>
      <span v-if="!expanded" class="log-last">{{ lastLog || 'No output yet' }}</span>
      <span v-else class="log-count">{{ logs.length }} lines</span>
    </button>

    <div v-if="expanded" ref="logContainer" class="log-list">
      <div v-for="(line, i) in logs" :key="i" class="log-line">{{ line }}</div>
      <div v-if="logs.length === 0" class="log-empty">No output yet</div>
    </div>
  </footer>
</template>

<style scoped>
.log-drawer {
  flex-shrink: 0;
  display: flex;
  flex-direction: column;
  border-top: 1px solid var(--border);
  background: var(--bg-secondary);
}

.log-drawer.expanded {
  height: 36vh;
  min-height: 160px;
  max-height: 50vh;
}

.log-bar {
  display: flex;
  align-items: center;
  gap: 8px;
  height: 30px;
  padding: 0 12px;
  border: none;
  background: transparent;
  color: var(--text-secondary);
  font-size: 12px;
  cursor: pointer;
  text-align: left;
  flex-shrink: 0;
  transition: color 0.2s, background 0.2s;
}

.log-bar:hover {
  color: var(--text-primary);
  background: rgba(255, 255, 255, 0.03);
}

.log-chevron {
  display: inline-flex;
  transition: transform 0.2s ease;
}

.log-chevron.up {
  transform: rotate(180deg);
}

.log-label {
  font-weight: 700;
  text-transform: uppercase;
  letter-spacing: 0.5px;
  flex-shrink: 0;
}

.log-last {
  flex: 1;
  min-width: 0;
  font-family: 'SF Mono', 'Fira Code', 'Consolas', monospace;
  white-space: nowrap;
  overflow: hidden;
  text-overflow: ellipsis;
  opacity: 0.85;
}

.log-count {
  margin-left: auto;
  flex-shrink: 0;
  opacity: 0.7;
}

.log-list {
  flex: 1;
  min-height: 0;
  overflow-y: auto;
  padding: 6px 12px 10px;
  border-top: 1px solid var(--border);
  font-family: 'SF Mono', 'Fira Code', 'Consolas', monospace;
  font-size: 12px;
  line-height: 1.5;
}

.log-line {
  color: var(--text-secondary);
  word-break: break-all;
}

.log-empty {
  color: var(--text-secondary);
  opacity: 0.4;
  font-style: italic;
}
</style>
