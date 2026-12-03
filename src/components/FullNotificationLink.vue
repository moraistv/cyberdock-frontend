<template>
  <router-link class="full-alerts" :to="{ path: userRole === 'master' ? '/admin/full' : '/full', query: { alertas: '1' } }"
    :aria-label="count ? `Notificações do Full, ${count} não lidas` : 'Notificações do Full'" title="Notificações do Full">
    <svg aria-hidden="true" viewBox="0 0 24 24" width="19" height="19" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round">
      <path d="M18 8a6 6 0 0 0-12 0c0 7-3 7-3 9h18c0-2-3-2-3-9M10 21h4" />
    </svg>
    <span v-if="count" aria-hidden="true">{{ count > 99 ? '99+' : count }}</span>
  </router-link>
</template>

<script setup>
import { onActivated, onDeactivated, onMounted, onUnmounted, ref } from 'vue';
import { useApi } from '@/composables/useApi';
import { useAuth } from '@/composables/useAuth';

const api = useApi();
const { userRole, token } = useAuth();
const count = ref(0);
let interval;
let controller;
async function refresh() {
  if (!token.value || document.visibilityState === 'hidden' || controller) return;
  controller = new AbortController();
  const signal = controller.signal;
  try {
    const result = await api.get('/full/notifications/unread', { signal });
    if (!signal.aborted) count.value = result.count;
  } catch (error) {
    if (error.status === 401 || error.status === 403) count.value = 0;
  } finally {
    if (controller?.signal === signal) controller = undefined;
  }
}
function start() {
  if (interval) return;
  void refresh();
  interval = setInterval(refresh, 30000);
  window.addEventListener('full-notification-read', refresh);
}
function stop() {
  clearInterval(interval);
  interval = undefined;
  controller?.abort();
  controller = undefined;
  window.removeEventListener('full-notification-read', refresh);
}
onMounted(start);
onActivated(start);
onDeactivated(stop);
onUnmounted(stop);
</script>

<style scoped>
.full-alerts { position: relative; display: grid; place-items: center; min-width: 38px; min-height: 38px; color: #234f81; border-radius: 8px; }
.full-alerts:hover { background: #edf6ff; }
.full-alerts span { position: absolute; inset: 0 0 auto auto; min-width: 16px; padding: 0 3px; border-radius: 9px; text-align: center; background: #175d9e; color: white; font-size: 10px; }
</style>
