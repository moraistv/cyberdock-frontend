<template>
  <!-- Fundo escurecido da gaveta no mobile. Só existe quando aberta, para não
       ficar um overlay invisível capturando cliques. -->
  <div v-if="isMobileOpen" class="sidebar-backdrop" @click="closeMobile"></div>

  <div class="sidebar" :class="{ 'is-icon-only': isIconOnly, 'is-mobile-open': isMobileOpen }">
    <div>
      <div class="sidebar-header">
        <img src="@/assets/logo.png" alt="Logo" class="sidebar-logo" />
        <!-- Recolher/expandir também a partir do próprio menu, além do topo.
             No mobile o mesmo botão fecha a gaveta, então vira um "X". -->
        <button
          type="button"
          class="sidebar-toggle"
          :title="sidebarToggleLabel"
          :aria-label="sidebarToggleLabel"
          @click="toggle"
        >
          <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2" stroke-linecap="round" stroke-linejoin="round" width="17" height="17">
            <path v-if="isMobile" d="M18 6 6 18M6 6l12 12" />
            <path v-else-if="isIconOnly" d="M13 5l7 7-7 7M5 5l7 7-7 7" />
            <path v-else d="M11 19l-7-7 7-7M19 19l-7-7 7-7" />
          </svg>
        </button>
      </div>

      <nav class="sidebar-nav">
        <div class="sliding-indicator" :style="slidingIndicatorStyle"></div>
        <router-link
          v-for="(item, index) in navItems"
          :key="item.to"
          :to="item.to"
          class="nav-link"
          :ref="el => { if (el) navLinksRef[index] = el.$el }"
          :title="isIconOnly ? item.text : null"
          @click="handleNavLinkClick"
        >
          <span class="nav-icon">
            <svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
              <g class="icon-outline" v-html="item.iconOutline"></g>
              <g class="icon-solid" v-html="item.iconSolid"></g>
            </svg>
          </span>
          <span class="nav-text">{{ item.text }}</span>
          <!-- Com o menu recolhido o nome só existe aqui, no hover -->
          <span class="nav-tooltip">{{ item.text }}</span>
        </router-link>
      </nav>
    </div>

    <!-- Container que renderiza condicionalmente a seção de admin ou de contas.
         Com o menu recolhido não há largura útil para listas e métricas. -->
    <div v-if="!isIconOnly" class="sidebar-bottom-section">
      <!-- Seção de Métricas do Administrador (visível apenas no modo admin) -->
      <div v-if="isAdminMode" class="admin-metrics-wrapper">
        <div class="admin-metrics-header">
          <h3 class="admin-metrics-title">Métricas do Sistema</h3>
        </div>
        <div class="admin-metrics-section">
          <div v-if="isLoadingAccounts" class="metrics-grid">
            <div v-for="i in channelMetrics.length + 2" :key="i" class="metric-item-skeleton"
                 :class="{ 'is-channel': i <= channelMetrics.length }">
              <div class="skeleton-value"></div>
              <div class="skeleton-label"></div>
            </div>
          </div>
          <div v-else class="metrics-grid">
            <!-- Um cartão por canal, três na mesma linha: o rótulo curto fica
                 embaixo porque, lado a lado, não cabe na largura da sidebar. -->
            <div v-for="mk in channelMetrics" :key="mk.code" class="metric-item is-channel" :title="mk.title">
              <img :src="mk.logo" alt="" class="metric-logo" />
              <span class="metric-value">{{ mk.count }}</span>
              <span class="metric-label">{{ mk.label }}</span>
            </div>
            <div class="metric-item">
              <span class="metric-icon is-ok">
                <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.4" stroke-linecap="round" stroke-linejoin="round"><path d="M20 6 9 17l-5-5" /></svg>
              </span>
              <span class="metric-value">{{ adminMetrics.active }}</span>
              <span class="metric-label">Ativas</span>
            </div>
            <div class="metric-item">
              <span class="metric-icon" :class="adminMetrics.attention > 0 ? 'is-warn' : 'is-ok'">
                <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.4" stroke-linecap="round" stroke-linejoin="round"><path d="M12 9v4" /><path d="M12 17h.01" /><path d="M10.29 3.86 1.82 18a2 2 0 0 0 1.71 3h16.94a2 2 0 0 0 1.71-3L13.71 3.86a2 2 0 0 0-3.42 0z" /></svg>
              </span>
              <span class="metric-value" :class="{ 'has-errors': adminMetrics.attention > 0 }">{{ adminMetrics.attention }}</span>
              <span class="metric-label">Atenção</span>
            </div>
          </div>
        </div>
      </div>

      <!-- Seção de Contas (mostrada quando NÃO está em modo admin) -->
      <div v-else class="account-status-wrapper">
        <div class="account-status-header" @click="isAccountsSectionCollapsed = !isAccountsSectionCollapsed">
          <h3 class="account-status-title">Contas conectadas</h3>
          <svg class="collapse-icon" :class="{ 'is-collapsed': isAccountsSectionCollapsed }" xmlns="http://www.w3.org/2000/svg" width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><polyline points="6 9 12 15 18 9"></polyline></svg>
        </div>
        <div class="account-status-section" :class="{ 'is-collapsed': isAccountsSectionCollapsed }">
          <div v-if="isLoadingAccounts" class="status-list-skeleton">
            <div v-for="i in 3" :key="i" class="skeleton-item"><div class="skeleton-dot"></div><div class="skeleton-text"></div></div>
          </div>
          <div v-else-if="accountsError" class="status-list-message error">
            <p>Erro ao buscar contas.</p>
            <button @click="handleRetry" class="retry-button">Tentar Novamente</button>
          </div>
          <ul v-else-if="allConnectedAccounts.length > 0" class="account-status-list">
            <li v-for="account in allConnectedAccounts" :key="account.key" class="account-status-item" @mouseenter="showTooltip($event, account)" @mouseleave="hideTooltip">
              <span class="status-dot" :class="account.status"></span>
              <img :src="account.logo" :alt="account.marketplace" class="account-mk-logo" />
              <span class="account-nickname">{{ account.nickname }}</span>
            </li>
          </ul>
          <div v-else class="status-list-message">
            <p>Nenhuma conta conectada.</p>
          </div>
          <router-link to="/contas" class="add-account-button">
              <svg xmlns="http://www.w3.org/2000/svg" width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><line x1="12" y1="5" x2="12" y2="19"></line><line x1="5" y1="12" x2="19" y2="12"></line></svg>
              <span>Adicionar Conta</span>
          </router-link>
        </div>
      </div>
    </div>
    
    <!--
      O menu de contexto da conta (Sincronizar Agora / Ver Detalhes /
      Desconectar) foi removido: os três botões nunca tiveram @click e as três
      ações já existem, funcionando, na tela "Contas" (/contas). Manter um menu
      que abre e não faz nada é pior do que não ter menu.
    -->
    <div v-if="tooltip.visible" class="global-tooltip" :style="{ top: tooltip.top, left: tooltip.left }">
        <strong>{{ tooltip.account.nickname }}</strong>
        <span>Status: {{ getStatusText(tooltip.account.status) }}</span>
        <span v-if="tooltip.account.status === 'error'">Causa: Necessita re-autenticação</span>
        <span v-if="tooltip.account.status === 'attention'">Causa: O token de acesso expira em breve.</span>
    </div>
  </div>
</template>

<script setup>
import { ref, onMounted, onBeforeUpdate, watch, nextTick, computed } from 'vue';
import { useRoute } from 'vue-router';
import { useAuth } from '@/composables/useAuth';
import { useAdminMode } from '@/composables/useAdminMode';
import { useSidebar } from '@/composables/useSidebar';
import { MARKETPLACES } from '@/utils/marketplaces';

const {
  user, userRole, fetchMercadoLivreAccounts, fetchShopeeAccounts, fetchTikTokAccounts,
  mlAccounts, shopeeAccounts, tiktokAccounts,
} = useAuth();
const { isIconOnly, isMobileOpen, isMobile, toggle, closeMobile } = useSidebar();

const { isAdminMode } = useAdminMode();

const route = useRoute();
const navLinksRef = ref([]);
const slidingIndicatorStyle = ref({ top: '0px', height: '0px', opacity: 0 });

const baseNavItems = [
  { to: '/dashboard', text: 'Dashboard', iconOutline: '<path d="M12 13m-2 0a2 2 0 1 0 4 0a2 2 0 1 0 -4 0" /><path d="M13.45 11.55l2.05 -2.05" /><path d="M6.4 20a9 9 0 1 1 11.2 0z" />', iconSolid: '<path d="M12 13m-2 0a2 2 0 1 0 4 0a2 2 0 1 0 -4 0" /><path d="M13.45 11.55l2.05 -2.05" /><path d="M6.4 20a9 9 0 1 1 11.2 0z" />' },
  { to: '/tabela-vendas', text: 'Tabela de vendas', iconOutline: '<path d="M3 5a2 2 0 0 1 2 -2h14a2 2 0 0 1 2 2v14a2 2 0 0 1 -2 2h-14a2 2 0 0 1 -2 -2v-14z" /><path d="M3 10h18" /><path d="M10 3v18" />', iconSolid: '<path d="M3 5a2 2 0 0 1 2 -2h14a2 2 0 0 1 2 2v14a2 2 0 0 1 -2 2h-14a2 2 0 0 1 -2 -2v-14z" /><path d="M3 10h18" /><path d="M10 3v18" />' },
  { to: '/contas', text: 'Contas', iconOutline: '<path d="M9 7m-4 0a4 4 0 1 0 8 0a4 4 0 1 0 -8 0" /><path d="M3 21v-2a4 4 0 0 1 4 -4h4a4 4 0 0 1 4 4v2" /><path d="M16 3.13a4 4 0 0 1 0 7.75" /><path d="M21 21v-2a4 4 0 0 0 -3 -3.85" />', iconSolid: '<path d="M9 7m-4 0a4 4 0 1 0 8 0a4 4 0 1 0 -8 0" /><path d="M3 21v-2a4 4 0 0 1 4 -4h4a4 4 0 0 1 4 4v2" /><path d="M16 3.13a4 4 0 0 1 0 7.75" /><path d="M21 21v-2a4 4 0 0 0 -3 -3.85" />' },
  { to: '/armazenamento', text: 'Armazenamento', iconOutline: '<path d="M12 6m-8 0a8 3 0 1 0 16 0a8 3 0 1 0 -16 0" /><path d="M4 6v6a8 3 0 0 0 16 0v-6" /><path d="M4 12v6a8 3 0 0 0 16 0v-6" />', iconSolid: '<path d="M12 6m-8 0a8 3 0 1 0 16 0a8 3 0 1 0 -16 0" /><path d="M4 6v6a8 3 0 0 0 16 0v-6" /><path d="M4 12v6a8 3 0 0 0 16 0v-6" />' },
  { to: '/devolucoes', text: 'Devoluções', iconOutline: '<path d="M9 14l-4 -4l4 -4" /><path d="M5 10h11a4 4 0 1 1 0 8h-1" />', iconSolid: '<path d="M9 14l-4 -4l4 -4" /><path d="M5 10h11a4 4 0 1 1 0 8h-1" />' },
  { to: '/resumo-cobranca', text: 'Resumo de Cobrança', iconOutline: '<path d="M10.325 4.317c.426 -1.756 2.924 -1.756 3.35 0a1.724 1.724 0 0 0 2.573 1.066c1.543 -.94 3.31 .826 2.37 2.37a1.724 1.724 0 0 0 1.065 2.572c1.756 .426 1.756 2.924 0 3.35a1.724 1.724 0 0 0 -1.066 2.573c.94 1.543 -.826 3.31 -2.37 2.37a1.724 1.724 0 0 0 -2.572 1.065c-.426 1.756 -2.924 1.756 -3.35 0a1.724 1.724 0 0 0 -2.573 -1.066c-1.543 .94 -3.31 -.826 -2.37 -2.37a1.724 1.724 0 0 0 -1.065 -2.572c-1.756 -.426 -1.756 -2.924 0 -3.35a1.724 1.724 0 0 0 1.066 -2.573c-.94 -1.543 .826 -3.31 2.37 -2.37c1 .608 2.296 .07 2.572 -1.065z" /><path d="M12 12m-3 0a3 3 0 1 0 6 0a3 3 0 1 0 -6 0" />', iconSolid: '<path d="M10.325 4.317c.426 -1.756 2.924 -1.756 3.35 0a1.724 1.724 0 0 0 2.573 1.066c1.543 -.94 3.31 .826 2.37 2.37a1.724 1.724 0 0 0 1.065 2.572c1.756 .426 1.756 2.924 0 3.35a1.724 1.724 0 0 0 -1.066 2.573c.94 1.543 -.826 3.31 -2.37 2.37a1.724 1.724 0 0 0 -2.572 1.065c-.426 1.756 -2.924 1.756 -3.35 0a1.724 1.724 0 0 0 -2.573 -1.066c-1.543 .94 -3.31 -.826 -2.37 -2.37a1.724 1.724 0 0 0 -1.065 -2.572c-1.756 -.426 -1.756 -2.924 0 -3.35a1.724 1.724 0 0 0 1.066 -2.573c-.94 -1.543 .826 -3.31 2.37 -2.37c1 .608 2.296 .07 2.572 -1.065z" /><path d="M12 12m-3 0a3 3 0 1 0 6 0a3 3 0 1 0 -6 0" />' },
];

const adminNavItems = [
    { to: '/admin/full', text: 'Agendamento Full', iconOutline: '<path d="M4 9l8 -4l8 4v8l-8 4l-8 -4z M4 9l8 4l8 -4 M12 13v8 M8 7l8 4" />', iconSolid: '<path d="M4 9l8 -4l8 4v8l-8 4l-8 -4z M4 9l8 4l8 -4 M12 13v8 M8 7l8 4" />' },
    { to: '/admin/gestao', text: 'Dashboard de Gestão', iconOutline: '<path d="M4 19V5m0 14h16M9 15v-4m5 4V8m5 7V5" />', iconSolid: '<path d="M4 19V5m0 14h16M9 15v-4m5 4V8m5 7V5" />' },
    { to: '/admin/dashboard', text: 'Dashboard Master', iconOutline: '<path d="M12 13m-2 0a2 2 0 1 0 4 0a2 2 0 1 0 -4 0" /><path d="M13.45 11.55l2.05 -2.05" /><path d="M6.4 20a9 9 0 1 1 11.2 0z" />', iconSolid: '<path d="M12 13m-2 0a2 2 0 1 0 4 0a2 2 0 1 0 -4 0" /><path d="M13.45 11.55l2.05 -2.05" /><path d="M6.4 20a9 9 0 1 1 11.2 0z" />' },
    { to: '/admin', text: 'Tabelão de vendas', iconOutline: '<path d="M3 5a2 2 0 0 1 2 -2h14a2 2 0 0 1 2 2v14a2 2 0 0 1 -2 2h-14a2 2 0 0 1 -2 -2v-14z" /><path d="M3 10h18" /><path d="M10 3v18" />', iconSolid: '<path d="M3 5a2 2 0 0 1 2 -2h14a2 2 0 0 1 2 2v14a2 2 0 0 1 -2 2h-14a2 2 0 0 1 -2 -2v-14z" /><path d="M3 10h18" /><path d="M10 3v18" />' },
    { to: '/admin/separacao-itens', text: 'Separação de Itens', iconOutline: '<path d="M12 3l8 4.5v9l-8 4.5l-8 -4.5v-9l8 -4.5" /><path d="M12 12l8 -4.5" /><path d="M12 12v9" /><path d="M12 12l-8 -4.5" /><path d="M16 5.25l-8 4.5" />', iconSolid: '<path d="M12 3l8 4.5v9l-8 4.5l-8 -4.5v-9l8 -4.5" /><path d="M12 12l8 -4.5" /><path d="M12 12v9" /><path d="M12 12l-8 -4.5" /><path d="M16 5.25l-8 4.5" />' },
    { to: '/admin/devolucoes', text: 'Devoluções', iconOutline: '<path d="M9 14l-4 -4l4 -4" /><path d="M5 10h11a4 4 0 1 1 0 8h-1" />', iconSolid: '<path d="M9 14l-4 -4l4 -4" /><path d="M5 10h11a4 4 0 1 1 0 8h-1" />' },
    { to: '/admin/users', text: 'Usuários', iconOutline: '<path d="M9 7m-4 0a4 4 0 1 0 8 0a4 4 0 1 0 -8 0" /><path d="M3 21v-2a4 4 0 0 1 4 -4h4a4 4 0 0 1 4 4v2" /><path d="M16 3.13a4 4 0 0 1 0 7.75" /><path d="M21 21v-2a4 4 0 0 0 -3 -3.85" />', iconSolid: '<path d="M9 7m-4 0a4 4 0 1 0 8 0a4 4 0 1 0 -8 0" /><path d="M3 21v-2a4 4 0 0 1 4 -4h4a4 4 0 0 1 4 4v2" /><path d="M16 3.13a4 4 0 0 1 0 7.75" /><path d="M21 21v-2a4 4 0 0 0 -3 -3.85" />' },
    { to: '/admin/cobrancas', text: 'Cobranças', iconOutline: '<path d="M5 21v-16a2 2 0 0 1 2 -2h10a2 2 0 0 1 2 2v16l-3 -2l-2 2l-2 -2l-2 2l-2 -2l-3 2" /><path d="M9 7h6" /><path d="M9 11h6" /><path d="M13 15h2" />', iconSolid: '<path d="M5 21v-16a2 2 0 0 1 2 -2h10a2 2 0 0 1 2 2v16l-3 -2l-2 2l-2 -2l-2 2l-2 -2l-3 2" /><path d="M9 7h6" /><path d="M9 11h6" /><path d="M13 15h2" />' },
];

/* Estar numa rota /admin já é estar em modo admin.
 *
 * O menu dependia só do toggle da topbar. Agora que o master cai direto no
 * /admin/dashboard ao logar, ele abriria numa tela de admin com o menu do
 * cliente — e sem item correspondente à rota atual o indicador deslizante
 * desaparece, dando a impressão de tela órfã. */
const isAdminRoute = computed(() => route.path.startsWith('/admin'));

const navItems = computed(() => {
  if (userRole.value === 'master' && (isAdminMode.value || isAdminRoute.value)) {
    return adminNavItems;
  }
  return [...baseNavItems, { to: '/full', text: 'Agendamento Full', iconOutline: '<path d="M4 9l8 -4l8 4v8l-8 4l-8 -4z M4 9l8 4l8 -4 M12 13v8 M8 7l8 4" />', iconSolid: '<path d="M4 9l8 -4l8 4v8l-8 4l-8 -4z M4 9l8 4l8 -4 M12 13v8 M8 7l8 4" />' }];
});

onBeforeUpdate(() => { navLinksRef.value = []; });

const updateIndicator = () => {
  const activeLink = navLinksRef.value.find(el => el && el.classList.contains('router-link-exact-active'));
  if (activeLink) {
    slidingIndicatorStyle.value = {
      top: `${activeLink.offsetTop}px`,
      height: `${activeLink.clientHeight}px`,
      opacity: 1
    };
  } else {
    slidingIndicatorStyle.value.opacity = 0;
  }
};

const handleNavLinkClick = (event) => {
  const icon = event.currentTarget.querySelector('.nav-icon');
  if (icon) {
    icon.classList.add('pulse-animation');
    setTimeout(() => icon.classList.remove('pulse-animation'), 300);
  }
  // No mobile a gaveta cobre o conteúdo: sem isso, ao tocar num item o usuário
  // navega mas continua vendo o menu por cima da página.
  if (isMobile.value) closeMobile();
};

const sidebarToggleLabel = computed(() => {
  if (isMobile.value) return 'Fechar menu';
  return isIconOnly.value ? 'Expandir menu' : 'Recolher menu';
});

// Qualquer navegação fecha a gaveta, não só os itens da lista: "Adicionar
// Conta" e o voltar do navegador abriam a tela nova coberta pelo menu.
watch(() => route.fullPath, () => {
  if (isMobileOpen.value) closeMobile();
});

watch(() => [route.path, navItems.value], () => { 
    nextTick(updateIndicator); 
}, { immediate: true, deep: true });

const connectedAccounts = ref([]);
const connectedShopeeAccounts = ref([]);
const connectedTikTokAccounts = ref([]);
const isLoadingAccounts = ref(true);
const accountsError = ref(null);
const isAccountsSectionCollapsed = ref(false);

const THREE_DAYS_MS = 3 * 24 * 60 * 60 * 1000;

/* Status do TikTok Shop no vocabulário da sidebar (active | attention | error).
 *
 * O access token é renovado pelo próprio sync. O que pede ação do usuário é a
 * loja marcada para reconexão (refresh recusado) ou o refresh token perto de
 * vencer, porque depois dele só autorizando de novo. */
function tiktokSidebarStatus(acc) {
  if (acc.status === 'reconnect_needed') return 'error';
  if (acc.status === 'active' && acc.refresh_expires_at) {
    const left = new Date(acc.refresh_expires_at).getTime() - Date.now();
    if (Number.isFinite(left) && left < THREE_DAYS_MS) return 'attention';
  }
  return acc.status || 'active';
}

const accountItem = (code, key, nickname, status) => ({
  key,
  nickname,
  status,
  code,
  marketplace: MARKETPLACES[code].label,
  logo: MARKETPLACES[code].logo,
});

/** Lista única de todos os canais, normalizada para o item da sidebar. */
const allConnectedAccounts = computed(() => [
  ...connectedAccounts.value.map((acc) =>
    accountItem('ML', `ml-${acc.user_id}`, acc.nickname || String(acc.user_id), acc.status)),
  ...connectedShopeeAccounts.value.map((acc) =>
    accountItem('Shopee', `sp-${acc.shop_id}`, acc.shop_name || String(acc.shop_id), acc.status)),
  ...connectedTikTokAccounts.value.map((acc) =>
    accountItem('TikTok', `tt-${acc.shop_id}`, acc.shop_name || String(acc.shop_id), tiktokSidebarStatus(acc))),
]);

/** Contagem por canal para o painel admin, na ordem de MARKETPLACES. */
const channelMetrics = computed(() => {
  const list = allConnectedAccounts.value;
  return Object.values(MARKETPLACES).map((mk) => ({
    code: mk.code,
    logo: mk.logo,
    label: mk.shortLabel,
    title: `${mk.label}: contas conectadas`,
    count: list.filter((a) => a.code === mk.code).length,
  }));
});

/**
 * Métricas do painel admin derivadas das contas que a sidebar JÁ carregou.
 *
 * Antes vinham do Firebase Realtime Database, que responde "Permission denied"
 * neste projeto — a fonte de verdade migrou para o PostgreSQL. O resultado eram
 * duas requisições falhando em toda abertura de tela admin e um bloco fixo em
 * zero, incluindo um campo (`newSignups`) que o composable nem devolvia.
 * Aqui os números saem de dados reais já disponíveis, sem nova requisição.
 */
const adminMetrics = computed(() => {
  const list = allConnectedAccounts.value;
  return {
    active: list.filter((a) => a.status === 'active').length,
    attention: list.filter((a) => a.status !== 'active').length,
  };
});

async function fetchAccounts() {
  if (!user.value || !user.value.uid) {
    connectedAccounts.value = [];
    connectedShopeeAccounts.value = [];
    connectedTikTokAccounts.value = [];
    isLoadingAccounts.value = false;
    return;
  }
  // As contas já vêm de um cache compartilhado no useAuth. Sem esta guarda o
  // skeleton reaparecia em toda navegação, porque o Sidebar é remontado a cada
  // troca de página — o menu "piscava" mesmo sem nenhuma requisição nova.
  const hasCachedAccounts = mlAccounts.value.length > 0
    || shopeeAccounts.value.length > 0
    || tiktokAccounts.value.length > 0;
  isLoadingAccounts.value = !hasCachedAccounts;
  accountsError.value = null;
  try {
    const [accountsData, shopeeData, tiktokData] = await Promise.all([
      fetchMercadoLivreAccounts(),
      fetchShopeeAccounts(),
      fetchTikTokAccounts(),
    ]);
    if (accountsData && accountsData.error) throw new Error(accountsData.error);

    connectedAccounts.value = (accountsData || []).map(acc => {
      if (acc.status === 'active' && acc.expires_in && acc.connected_at) {
        const expirationTime = new Date(acc.connected_at).getTime() + (acc.expires_in * 1000);
        const threeDaysInMillis = 3 * 24 * 60 * 60 * 1000;
        if ((expirationTime - Date.now()) < threeDaysInMillis) {
            return { ...acc, status: 'attention' };
        }
      }
      return acc;
    });

    // A Shopee renova o token no próprio job de sincronização, então aqui só
    // refletimos o status salvo; não há alerta de expiração como no ML.
    connectedShopeeAccounts.value = (shopeeData && shopeeData.error) ? [] : (shopeeData || []);
    connectedTikTokAccounts.value = (tiktokData && tiktokData.error) ? [] : (tiktokData || []);
  } catch (err) {
    accountsError.value = err.message;
    connectedAccounts.value = [];
    connectedShopeeAccounts.value = [];
    connectedTikTokAccounts.value = [];
  } finally {
    isLoadingAccounts.value = false;
  }
}

function handleRetry() {
    fetchAccounts();
}

const getStatusText = (status) => {
  const map = { active: 'Ativa', attention: 'Atenção', error: 'Erro' };
  return map[status] || 'Inativa';
};

const tooltip = ref({ visible: false, top: '0px', left: '0px', account: null });

const showTooltip = (event, account) => {
    const rect = event.currentTarget.getBoundingClientRect();
    tooltip.value = {
        visible: true,
        top: `${rect.top + rect.height / 2}px`,
        left: `${rect.right + 10}px`, 
        account
    };
};
const hideTooltip = () => { if (tooltip.value.visible) tooltip.value.visible = false; };

onMounted(() => {
  fetchAccounts();
});

watch(() => route.fullPath, (newPath) => {
  if (newPath.startsWith('/contas') && newPath.includes('success=')) {
    fetchAccounts();
  }
}, { immediate: true });

</script>

<style scoped>
.sidebar {
  --font-family-sans: var(--font-sans);
  --color-bg: #ffffff;
  --color-border: #e5e7eb;
  --color-text-primary: #1f2937;
  --color-text-secondary: #6b7280;
  --color-primary: #6366f1;
  --color-primary-hover: #4f46e5;
  --color-success: #22c55e;
  --color-warning: #f97316;
  --color-danger: #ef4444;
  --color-neutral: #9ca3af;
  --sidebar-width: 250px;
}
.sidebar {
  width: var(--sidebar-width);
  min-height: 100vh;
  background-color: var(--color-bg);
  border-right: 1px solid var(--color-border);
  display: flex;
  flex-direction: column;
  justify-content: space-between;
  font-family: var(--font-family-sans);
  position: relative;
  transition: margin-left 0.3s ease;
  flex-shrink: 0;
}
.sidebar-header { padding: 1.5rem 1rem; display: flex; justify-content: space-between; align-items: center; gap: 0.5rem; border-bottom: 1px solid var(--color-border); }
.sidebar-logo { height: 40px; min-width: 0; }
.sidebar-nav { display: flex; flex-direction: column; padding: 0.5rem; position: relative; }

/* Botão de recolher, dentro do próprio menu */
.sidebar-toggle {
  display: inline-flex; align-items: center; justify-content: center;
  flex: 0 0 auto; width: 1.85rem; height: 1.85rem; padding: 0;
  color: var(--color-text-secondary); border: 1px solid var(--color-border);
  border-radius: 0.45rem; background: #fff; cursor: pointer;
  transition: color 0.2s, background-color 0.2s, border-color 0.2s;
}
.sidebar-toggle:hover { color: var(--cd-blue-700, #0369a1); border-color: #b9d3e3; background: var(--cd-blue-50, #f0f9ff); }

/* ---------------- Menu recolhido (desktop): apenas ícones ---------------- */
.sidebar { --sidebar-width-collapsed: 68px; transition: width 0.22s ease, margin-left 0.3s ease; }
.sidebar.is-icon-only { width: var(--sidebar-width-collapsed); }
.sidebar.is-icon-only .sidebar-header { justify-content: center; padding: 1.5rem 0.5rem; }
/* A logo é larga; recolhido sobra espaço só para o botão. */
.sidebar.is-icon-only .sidebar-logo { display: none; }
.sidebar.is-icon-only .nav-link { justify-content: center; padding: 0.7rem 0; border-left-width: 0; }
.sidebar.is-icon-only .nav-icon { margin-right: 0; }
.sidebar.is-icon-only .nav-text { display: none; }
.sidebar.is-icon-only .sliding-indicator { left: 0; }

/* Nome do item no hover, já que o texto está oculto */
.nav-tooltip { display: none; }
.sidebar.is-icon-only .nav-link:hover .nav-tooltip {
  display: block; position: absolute; left: calc(100% + 0.5rem); top: 50%;
  z-index: 60; padding: 0.3rem 0.55rem; white-space: nowrap;
  border-radius: 0.4rem; background: #1f2937; color: #fff;
  font-size: 0.78rem; font-weight: 600; transform: translateY(-50%);
  box-shadow: 0 6px 18px rgba(15, 23, 42, 0.18); pointer-events: none;
}

/* ---------------- Gaveta no mobile ---------------- */
.sidebar-backdrop { display: none; }
@media (max-width: 1024px) {
  /* A gaveta tem a altura da tela visível (100dvh desconta a barra do
     navegador) e rola por dentro: em celular baixo a lista de contas passava
     da tela e não havia como alcançar o fim. Fechada, fica `hidden` para o
     Tab e o leitor de tela não entrarem num menu que não está na tela. */
  .sidebar {
    position: fixed; top: 0; left: 0; z-index: 50;
    height: 100vh; height: 100dvh; min-height: 0;
    width: var(--sidebar-width); max-width: 86vw;
    overflow-y: auto; overscroll-behavior: contain;
    transform: translateX(-100%);
    visibility: hidden;
    transition: transform 0.24s ease, visibility 0s linear 0.24s;
    box-shadow: 0 0 40px rgba(15, 23, 42, 0.18);
  }
  .sidebar.is-mobile-open { transform: translateX(0); visibility: visible; transition: transform 0.24s ease; }
  /* Numa tela estreita "só ícones" não ajuda: ou abre inteiro, ou fica fora. */
  .sidebar.is-icon-only { width: var(--sidebar-width); }
  .sidebar.is-icon-only .sidebar-logo { display: block; }
  .sidebar.is-icon-only .nav-link { justify-content: flex-start; padding: 0.7rem 1rem; }
  .sidebar.is-icon-only .nav-icon { margin-right: 0.75rem; }
  .sidebar.is-icon-only .nav-text { display: inline; }
  /* touch-action: arrastar o dedo no fundo não rola a página por trás. */
  .sidebar-backdrop {
    display: block; position: fixed; inset: 0; z-index: 45;
    background: rgba(15, 23, 42, 0.45);
    touch-action: none;
  }
}
.sliding-indicator {
  position: absolute; left: 0.5rem; width: 4px;
  background-color: var(--color-primary); border-radius: 4px;
  transition: top 0.3s cubic-bezier(0.4, 0, 0.2, 1), height 0.3s cubic-bezier(0.4, 0, 0.2, 1);
  opacity: 0;
}
.nav-link {
  display: flex; align-items: center; padding: 0.7rem 1rem; margin: 0.25rem 0;
  font-size: 0.92rem; font-weight: 500; color: var(--color-text-secondary);
  white-space: nowrap;
  text-decoration: none; border-radius: 8px; transition: color 0.2s, background-color 0.2s;
  position: relative; z-index: 2; border-left: 4px solid transparent;
}
.nav-link:hover { background-color: #f0f0f8; color: var(--color-text-primary); }
.nav-link.router-link-exact-active { color: var(--color-text-primary); font-weight: 700; }
/* "Separação de Itens" não cabia em uma linha e quebrava no meio do menu. O
   padding lateral generoso era o que roubava a largura; com menos padding,
   texto sem quebra e ícone fixo, o rótulo inteiro cabe. */
.nav-link span:not(.nav-icon) { min-width: 0; white-space: nowrap; }
.nav-icon { margin-right: 0.75rem; display: flex; align-items: center; flex: 0 0 auto; transition: transform 0.2s ease; }
.nav-icon svg { width: 20px; height: 20px; }
.nav-icon.pulse-animation { animation: pulse-icon 0.3s ease-out; }
@keyframes pulse-icon { 50% { transform: scale(1.2); } }
.icon-solid { display: none; }
.icon-outline { display: block; }
.router-link-exact-active .icon-solid { display: block; }
.router-link-exact-active .icon-outline { display: none; }
.router-link-exact-active .nav-icon { color: var(--color-primary); }

.sidebar-bottom-section {
  border-top: 1px solid var(--color-border);
}

.account-status-header, .admin-metrics-header {
    display: flex; justify-content: space-between; align-items: center;
    padding: 1rem 1.5rem;
}
.account-status-title, .admin-metrics-title {
  font-size: 0.75rem; font-weight: 600; color: var(--color-neutral);
  text-transform: uppercase; letter-spacing: 0.05em; margin: 0;
}
.account-status-header { cursor: pointer; }
.collapse-icon { color: var(--color-neutral); transition: transform 0.3s ease; }
.collapse-icon.is-collapsed { transform: rotate(-90deg); }
.account-status-section {
  max-height: 500px; overflow: hidden;
  transition: max-height 0.4s ease-in-out, padding 0.4s ease-in-out;
  padding: 0 1.5rem 1.5rem 1.5rem;
}
.account-status-section.is-collapsed { max-height: 0; padding-top: 0; padding-bottom: 0; }
.account-status-list { list-style: none; padding: 0; margin: 0; display: flex; flex-direction: column; gap: 1rem; }
.account-status-item {
  display: flex; align-items: center; font-size: 0.9rem;
  color: var(--color-text-primary); cursor: pointer;
}
.status-dot {
    width: 10px; height: 10px; border-radius: 50%;
    margin-right: 0.85rem; flex-shrink: 0;
    animation: pulse-dot 2.5s infinite cubic-bezier(0.4, 0, 0.6, 1);
}
.status-dot.active { background-color: var(--color-success); }
.status-dot.attention { background-color: var(--color-warning); }
.status-dot.error { background-color: var(--color-danger); }
.account-mk-logo {
    width: 16px; height: 16px; object-fit: contain;
    border-radius: 4px; margin-right: 0.5rem; flex-shrink: 0;
}
.account-status-item .account-nickname {
    overflow: hidden; text-overflow: ellipsis; white-space: nowrap;
}
@keyframes pulse-dot {
  0%, 100% { transform: scale(1); opacity: 1; }
  50% { transform: scale(1.2); opacity: 0.7; }
}
.add-account-button {
    width: 100%; display: flex; align-items: center; justify-content: center;
    gap: 0.5rem; margin-top: 1.5rem; padding: 0.5rem; font-size: 0.9rem;
    color: var(--color-text-secondary); background-color: transparent;
    border: 1px dashed var(--color-border); border-radius: 8px; cursor: pointer; transition: all 0.2s;
    text-decoration: none;
}
.add-account-button:hover { color: var(--color-primary); border-color: var(--color-primary); background-color: #f0f0f8; }
.retry-button { background: var(--color-primary); color: white; border: none; padding: 0.5rem 1rem; border-radius: 6px; cursor: pointer; }
.retry-button:hover { background: var(--color-primary-hover); }
.status-list-skeleton { display: flex; flex-direction: column; gap: 1rem; }
.skeleton-item { display: flex; align-items: center; }
.skeleton-dot { width: 10px; height: 10px; border-radius: 50%; margin-right: 0.85rem; background-color: #e5e7eb; animation: pulse-bg 1.5s infinite; }
.skeleton-text { width: 80%; height: 14px; background-color: #e5e7eb; border-radius: 4px; animation: pulse-bg 1.5s infinite; }

.status-list-message {
  text-align: center;
  font-size: 0.875rem;
  color: var(--color-text-secondary);
  padding: 1rem 0;
}

.admin-metrics-section {
  padding: 0 1rem 1.25rem 1rem;
}
/* Seis trilhas: os cartões de canal ocupam duas (três por linha) e os de
   status ocupam três (dois por linha). */
.metrics-grid {
  display: grid;
  grid-template-columns: repeat(6, minmax(0, 1fr));
  gap: 0.5rem;
}
.metrics-grid > * { grid-column: span 3; }
.metrics-grid > .is-channel { grid-column: span 2; }
/* Cartão em LINHA (ícone + número + rótulo) em vez de coluna centralizada: na
   largura da sidebar o layout antigo quebrava rótulos curtos no meio, virando
   "Usuários / Online" e "Novos / (Mês)" em duas linhas. */
.metric-item {
  display: flex;
  align-items: center;
  gap: 0.4rem;
  min-width: 0;
  padding: 0.5rem 0.55rem;
  border: 1px solid #e8ecf3;
  border-radius: 9px;
  background-color: #f9fafb;
  text-align: left;
}
/* Canal: logo e número na primeira linha, rótulo curto embaixo. */
.metric-item.is-channel {
  flex-wrap: wrap;
  justify-content: center;
  row-gap: 0.2rem;
  padding: 0.45rem 0.35rem;
}
.metric-item.is-channel .metric-label {
  flex-basis: 100%;
  text-align: center;
}
.metric-logo,
.metric-icon {
  display: grid;
  place-items: center;
  width: 17px;
  height: 17px;
  flex: 0 0 auto;
}
.metric-logo { object-fit: contain; }
.metric-icon svg { width: 100%; height: 100%; }
.metric-icon.is-ok { color: #059669; }
.metric-icon.is-warn { color: #d97706; }
.metric-value {
  font-size: 1rem;
  font-weight: 800;
  font-variant-numeric: tabular-nums;
  color: #2563eb;
  line-height: 1;
}
.metric-value.has-errors {
  color: #d97706;
}
.metric-label {
  min-width: 0;
  overflow: hidden;
  color: var(--color-text-secondary);
  font-size: 0.66rem;
  font-weight: 600;
  line-height: 1.15;
  text-overflow: ellipsis;
  white-space: nowrap;
}
.metric-item-skeleton {
  background-color: #f3f4f6;
  border-radius: 8px;
  padding: 0.75rem;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  animation: pulse-bg 1.5s infinite;
}
.skeleton-value {
  width: 50%;
  height: 24px;
  background-color: #e5e7eb;
  border-radius: 4px;
  margin-bottom: 0.5rem;
}
.skeleton-label {
  width: 80%;
  height: 12px;
  background-color: #e5e7eb;
  border-radius: 4px;
}
@keyframes pulse-bg {
  50% { opacity: 0.6; }
}

.global-tooltip {
    position: fixed;
    transform: translateY(-50%);
    background-color: var(--color-text-primary);
    color: var(--color-bg);
    padding: 0.5rem 0.75rem;
    border-radius: 6px;
    font-size: 0.8rem;
    z-index: 2000;
    pointer-events: none;
    display: flex; flex-direction: column; gap: 0.25rem;
    transition: opacity 0.2s;
    box-shadow: 0 4px 12px rgba(0,0,0,0.15);
}
/* O bloco antigo de até 768px saiu daqui: ele empurrava o menu para
   left: -250px e só voltava com a classe `is-open`, que nada aplica. Em
   celular o botão do menu escurecia a tela e a gaveta ficava fora dela.
   A gaveta é toda definida no bloco de 1024px acima. */

/* Em tela de toque o hover não sai sozinho: o balão da conta ficaria preso
   em cima do conteúdo depois do toque. O status já está na bolinha. */
@media (hover: none) {
  .global-tooltip { display: none; }
}
</style>
