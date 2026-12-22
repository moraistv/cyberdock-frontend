<template>
  <div class="shell">
    <SidebarComponent />
    <div class="main">
      <TopbarComponent />
      <main class="dashboard">
        <header class="heading">
          <h1>Dashboard de Gestão</h1>
          <div class="actions">
            <RouterLink class="button" to="/admin/dashboard">Painel operacional <ManagementIcon name="arrow" /></RouterLink>
            <button class="button" type="button" @click="reload" :disabled="loading"><ManagementIcon name="refresh" /> Atualizar</button>
            <button class="button primary" type="button" @click="openForm('expense')" :disabled="!data || !!cliente"><ManagementIcon name="plus" /> Nova despesa</button>
          </div>
        </header>

        <nav class="tabs" aria-label="Áreas da gestão">
          <button v-for="tab in tabs" :key="tab.id" type="button" :aria-pressed="aba === tab.id" @click="aba = tab.id"><ManagementIcon :name="tab.icon" /> {{ tab.title }}</button>
        </nav>
        <nav v-if="aba === 'financeiro' && !cliente" class="finance-nav" aria-label="Áreas do financeiro">
          <button class="button" type="button" :aria-pressed="financeArea === 'despesas'" @click="financeArea = 'despesas'">
            <ManagementIcon name="expense" /> Despesas e resultado
          </button>
          <button class="button" type="button" :aria-pressed="financeArea === 'cadastros'" @click="financeArea = 'cadastros'">
            <ManagementIcon name="settings" /> Cadastros
          </button>
        </nav>
        <section v-if="!catalogView" class="filter-panel" aria-label="Recorte dos indicadores">
          <form class="filters" aria-label="Filtros da gestão" @submit.prevent>
            <label>Competência<input type="month" min="2000-01" max="2099-12" v-model="mes"></label>
            <label>Cliente<select v-model="cliente"><option value="">Todos os clientes</option><option v-for="item in data?.clientes || []" :key="item.uid" :value="item.uid">{{ item.nome }}</option></select></label>
            <template v-if="aba !== 'financeiro'">
              <label>Canal de venda<select v-model="canal" @change="modalidade = ''"><option value="">Todos os canais</option><option value="ML">Mercado Livre</option><option>Shopee</option><option>TikTok</option></select></label>
              <label>Modalidade de envio<select v-model="modalidade"><option value="">Todas as modalidades</option><option v-for="item in data?.vendas.opcoes || []" :key="item">{{ item }}</option></select></label>
            </template>
            <button v-if="cliente || canal || modalidade" class="button" type="button" @click="clearFilters"><ManagementIcon name="close" /> Limpar filtros</button>
          </form>
          <div class="filter-context">
            <p v-if="mes === today.slice(0, 7)" class="period-note">Mês em andamento · até {{ dateLabel(today) }}</p>
            <details><summary>Como os filtros se aplicam</summary><p>{{ aba === 'financeiro' ? 'Receitas e despesas usam a competência. Recebimentos seguem a data da baixa.' : 'Canal e modalidade filtram pedidos, despachos e GMV. Faturas e Full seguem competência e cliente. Armazenamento apresenta a ocupação atual.' }}</p></details>
          </div>
        </section>

        <p v-if="notice" class="notice" role="status">{{ notice }}</p>
        <template v-if="catalogView">
          <p v-if="catalogError" class="error" role="alert">
            {{ catalogError }} <button class="button" type="button" @click="loadCatalog"><ManagementIcon name="refresh" /> Tentar novamente</button>
          </p>
          <FinanceCadastros v-else :items="catalog" @alterado="updateCatalog" />
        </template>
        <p v-else-if="error" class="error" role="alert">{{ error }}</p>
        <p v-else-if="loading" class="loading" role="status">Carregando indicadores…</p>

        <template v-if="!catalogView && data && !loading && !error">
          <div class="cards">
            <article v-for="card in cards" :key="card.label" class="metric" :data-tone="card.tone">
              <span class="metric-head"><i class="metric-icon"><ManagementIcon :name="metricIcon(card.label)" /></i>{{ card.label }}</span><strong>{{ card.value }}</strong><p>{{ card.detail }}</p>
            </article>
          </div>

          <template v-if="aba === 'visao'">
            <div class="split wide">
              <ManagementChart title="Evolução do faturamento" subtitle="Últimas seis competências" :rows="historico" color="#0da9bc" money compare :height="252" />
              <ManagementChart title="Composição do faturamento" type="donut" :rows="mix" money :height="252" />
            </div>
            <div class="cards spaced">
              <article v-for="card in quick" :key="card.label" class="metric" :data-tone="card.tone">
                <span class="metric-head"><i class="metric-icon"><ManagementIcon :name="metricIcon(card.label)" /></i>{{ card.label }}</span><strong>{{ card.value }}</strong><p>{{ card.detail }}</p>
              </article>
            </div>
            <section class="panel">
              <header class="section-title"><h2>Armazenamento, expedição e serviços avulsos</h2><span>Itens lançados nas faturas</span></header>
              <div v-if="data.composicao.length" class="table-wrap">
                <table><thead><tr><th>Serviço</th><th>Clientes</th><th>Quantidade cobrada</th><th>Valor médio por unidade</th><th>Receita</th></tr></thead>
                  <tbody><tr v-for="item in data.composicao" :key="item.tipo + item.nome"><th scope="row">{{ item.nome }}</th><td>{{ count(item.clientes) }}</td><td>{{ count(item.quantidade) }}</td><td>{{ money(ratio(item.valor, item.quantidade)) }}</td><td><strong>{{ money(item.valor) }}</strong></td></tr></tbody>
                </table>
              </div><p v-else class="empty">Nenhum serviço lançado nesta competência.</p>
            </section>
          </template>

          <template v-if="aba === 'financeiro'">
            <div class="split wide">
              <ManagementChart title="Despesas por categoria" type="ranking" :rows="expenseGroups" color="#d85a4f" money />
              <ManagementChart title="Faturamento × orçado" :rows="historico.slice(-3)" money compare />
            </div>
            <div class="cards spaced">
              <article v-for="card in cashCards" :key="card.label" class="metric" :data-tone="card.tone"><span class="metric-head"><i class="metric-icon"><ManagementIcon :name="metricIcon(card.label)" /></i>{{ card.label }}</span><strong>{{ card.value }}</strong><p>{{ card.detail }}</p></article>
            </div>
            <section v-if="!cliente" class="panel">
              <header class="section-title"><div><h2>Despesas da competência</h2><p class="expense-period">{{ labelMonth(mes) }}</p></div><button class="button" type="button" @click="openForm('settings')"><ManagementIcon name="settings" /> Metas e dados do mês</button></header>
              <div class="expense-totals">
                <span><ManagementIcon name="expense" /> Total <strong>{{ money(expenseTotal) }}</strong></span>
                <span><ManagementIcon name="clock" /> Em aberto <strong>{{ money(expenseOpen) }}</strong></span>
                <span><ManagementIcon name="wallet" /> Pagas <strong>{{ money(expenseTotal - expenseOpen) }}</strong></span>
              </div>
              <div v-if="data.despesas.length" class="table-wrap">
                <table><thead><tr><th>Despesa</th><th>Classificação</th><th>Vencimento</th><th>Pagamento</th><th>Valor</th><th>Ações</th></tr></thead>
                  <tbody><tr v-for="item in data.despesas" :key="item.id">
                    <th scope="row">{{ item.descricao }}</th>
                    <td>{{ item.categoria }}<small v-if="item.subcategoria" class="expense-detail">{{ item.subcategoria }}</small></td>
                    <td>{{ dateLabel(item.vencimento) }}</td>
                    <td><span class="payment-status" :data-state="item.pagamento ? 'paid' : item.vencimento && item.vencimento < today ? 'late' : 'open'">{{ item.pagamento ? dateLabel(item.pagamento) : item.vencimento && item.vencimento < today ? 'Vencida' : 'Em aberto' }}</span>
                      <small v-if="item.forma || item.banco" class="expense-detail">{{ [item.forma, item.banco].filter(Boolean).join(' · ') }}</small></td>
                    <td><strong>{{ money(item.valor) }}</strong></td>
                    <td class="row-actions">
                      <button v-if="!item.pagamento" class="button compact secondary-accent" type="button" @click="openForm('payment', item)"><ManagementIcon name="checkCircle" /> Dar baixa</button>
                      <button class="button compact destructive" type="button" @click="openForm('cancel', item)"><ManagementIcon name="block" /> Cancelar</button>
                    </td>
                  </tr></tbody>
                </table>
              </div><p v-else class="empty">Nenhuma despesa lançada nesta competência.</p>
            </section>
          </template>

          <template v-if="aba === 'operacao'">
            <div class="split">
              <ManagementChart title="Pacotes por data de despacho" :subtitle="'Data disponível em ' + count(sales.comData) + ' pacotes do recorte'" :rows="dispatchDaily" color="#0da9bc" empty="Nenhum pacote com data de despacho registrada no recorte." />
              <ManagementChart title="Peças de Full montadas por dia" subtitle="Montagens registradas no Agendamento Full" :rows="fullDaily" />
            </div>
            <div class="split three">
              <ManagementChart title="Pacotes despachados por modalidade" type="donut" :rows="modes" />
              <ManagementChart title="Pedidos por canal" type="donut" :rows="channels" />
              <ManagementChart title="Coletas CyberSegura por mês" subtitle="Quantidade faturada" :rows="collectionHistory" color="#10a87d" empty="Nenhum item CyberSegura identificado nas faturas do recorte." />
            </div>
            <p class="filter-note">Os despachos consideram os pedidos vendidos na competência. Gráfico diário e SLA usam as datas de despacho disponíveis no Mercado Livre.</p>
          </template>

          <template v-if="aba === 'clientes'">
            <div class="split wide">
              <ManagementChart title="Receita por cliente" type="ranking" :rows="rankedClients.slice(0, 10)" money />
              <ManagementChart title="Pedidos por conta de venda" type="ranking" :rows="accounts" color="#e5a122" />
            </div>
            <div class="split">
              <ManagementChart title="Receita de armazenagem × demais serviços" type="donut" :rows="recurrent" money />
              <section class="panel">
                <header class="section-title"><h2>Armazenamento por cliente</h2><span>Ocupação atual</span></header>
                <p v-if="storageError" class="error" role="alert">{{ storageError }}</p>
                <div v-else-if="storageClients.length" class="table-wrap storage-table">
                  <table><thead><tr><th>Cliente</th><th>Consumido</th><th>Contratado</th></tr></thead><tbody>
                    <tr v-for="item in storageClients" :key="item.uid"><th scope="row">{{ item.name }}</th><td>{{ volume(item.consumedVolume) }}</td><td>{{ volume(item.contractedVolume) }}</td></tr>
                  </tbody></table>
                </div><p v-else class="empty">Sem dados de armazenamento para este recorte.</p>
              </section>
            </div>
          </template>
        </template>

        <dialog ref="dialog" class="dialog" @close="clearForm">
          <form v-if="formType" @submit.prevent="save">
            <header class="dialog-title">
              <span class="dialog-icon" :class="{ 'is-destructive': formType === 'cancel' }"><ManagementIcon :name="formIcons[formType]" /></span>
              <div><h2>{{ formTitles[formType] }}</h2><p>{{ labelMonth(formType === 'expense' ? draft.mes : mes) }}</p></div>
              <button class="button compact" type="button" aria-label="Fechar" @click="dialog.close()" :disabled="saving"><ManagementIcon name="close" /></button>
            </header>
            <div v-if="formType === 'expense'" class="dialog-fields">
              <label>Descrição<input v-model.trim="draft.descricao" maxlength="180" required></label>
              <label>Competência da despesa<input v-model="draft.mes" type="month" required></label>
              <label>Categoria<select v-model="draft.categoria_id" required @change="draft.subcategoria_id = null">
                <option :value="null" disabled>Selecione a categoria</option>
                <option v-for="item in activeCatalog('categoria')" :key="item.id" :value="item.id">{{ item.nome }}</option>
              </select></label>
              <label>Subcategoria<select v-model="draft.subcategoria_id" :disabled="!subcategories.length">
                <option :value="null">Sem subcategoria</option>
                <option v-for="item in subcategories" :key="item.id" :value="item.id">{{ item.nome }}</option>
              </select></label>
              <label>Valor (R$)<input v-model="draft.valor" type="number" min="0.01" max="9999999999.99" step="0.01" required></label>
              <label>Vencimento<input v-model="draft.vencimento" type="date"></label>
              <label>Pagamento<input v-model="draft.pagamento" type="date" :max="today"></label>
              <p v-if="!activeCatalog('categoria').length" class="catalog-prompt">Adicione uma categoria para classificar a despesa. <button type="button" class="button compact" @click="openCatalog"><ManagementIcon name="settings" /> Abrir cadastros</button></p>
            </div>
            <div v-else-if="formType === 'settings'" class="dialog-fields">
              <label>Faturamento orçado (R$)<input v-model="draft.orcamento" type="number" min="0" max="9999999999.99" step="0.01"></label>
              <label>Distribuição do resultado (%)<input v-model="draft.distribuicao" type="number" min="0" max="100" step="0.01"></label>
              <label>Saldo informado (R$)<input v-model="draft.saldo" type="number" max="9999999999.99" step="0.01"></label>
              <label>Data do saldo<input v-model="draft.saldo_data" type="date" :required="draft.saldo !== '' && draft.saldo != null" :max="today"></label>
              <label>Avisos prévios<input v-model="draft.avisos_previos" type="number" min="0" max="1000000" step="1"></label>
            </div>
            <div v-else>
              <p>{{ draft.descricao }} · {{ money(draft.valor) }}</p>
              <label v-if="formType === 'payment'">Data do pagamento<input v-model="draft.pagamento" type="date" required :max="today"></label>
              <p v-else>Confirme para retirar esta despesa dos totais da competência.</p>
            </div>
            <div v-if="formType === 'expense' || formType === 'payment'" class="dialog-fields payment-options">
              <label>Forma de pagamento<select v-model="draft.forma_id">
                <option :value="null">Não informada</option>
                <option v-for="item in activeCatalog('forma', draft.forma_id)" :key="item.id" :value="item.id">{{ item.nome }}</option>
              </select></label>
              <label>Banco ou conta<select v-model="draft.banco_id">
                <option :value="null">Não informado</option>
                <option v-for="item in activeCatalog('banco', draft.banco_id)" :key="item.id" :value="item.id">{{ item.nome }}</option>
              </select></label>
            </div>
            <p v-if="formError" class="error" role="alert">{{ formError }}</p>
            <footer>
              <button type="button" class="button" @click="dialog.close()" :disabled="saving"><ManagementIcon name="back" /> Voltar</button>
              <button type="submit" class="button primary" :class="{ 'confirm-destructive': formType === 'cancel' }" :disabled="saving">
                <ManagementIcon :name="formType === 'cancel' ? 'block' : 'check'" /> {{ saving ? 'Salvando…' : formActions[formType] }}
              </button>
            </footer>
          </form>
        </dialog>
      </main>
    </div>
  </div>
</template>

<script setup>
import { computed, nextTick, onBeforeUnmount, ref, watch } from 'vue';
import SidebarComponent from '../components/SidebarComponent.vue';
import TopbarComponent from '../components/TopbarComponent.vue';
import ManagementIcon from '../components/ManagementIcon.vue';
import ManagementChart from '../components/ManagementChart.vue';
import FinanceCadastros from '../components/FinanceCadastros.vue';
import { useApi } from '../composables/useApi';
import { useAuth } from '../composables/useAuth';
import { useMasterStorageSummary } from '../composables/useMasterStorageSummary';

const tabs = [
  { id: 'visao', title: 'Visão geral', icon: 'overview' },
  { id: 'financeiro', title: 'Financeiro', icon: 'wallet' },
  { id: 'operacao', title: 'Operação', icon: 'truck' },
  { id: 'clientes', title: 'Clientes', icon: 'users' },
];
const formTitles = { expense: 'Nova despesa', settings: 'Metas e dados do mês', payment: 'Registrar pagamento', cancel: 'Cancelar despesa' };
const formIcons = { expense: 'expense', settings: 'settings', payment: 'wallet', cancel: 'block' };
const formActions = { expense: 'Salvar despesa', settings: 'Salvar metas', payment: 'Confirmar baixa', cancel: 'Cancelar despesa' };
const { token } = useAuth();
const api = useApi();
const { summary: storage, error: storageError, isLoading: storageLoading, fetchSummary, cancelSummary } = useMasterStorageSummary();
const today = new Intl.DateTimeFormat('sv-SE', { timeZone: 'America/Sao_Paulo' }).format();
const mes = ref(today.slice(0, 7));
const cliente = ref('');
const canal = ref('');
const modalidade = ref('');
const aba = ref('visao');
const financeArea = ref('despesas');
const catalogView = computed(() => aba.value === 'financeiro' && !cliente.value && financeArea.value === 'cadastros');
const catalog = ref([]);
const catalogError = ref('');
const activeCatalog = (tipo, retained = null) => catalog.value.filter((item) => item.tipo === tipo && (item.ativo || item.id === retained));
const subcategories = computed(() => activeCatalog('subcategoria').filter((item) => item.categoria_id === draft.value.categoria_id));
const expenseTotal = computed(() => (data.value?.despesas || []).reduce((sum, item) => sum + Math.round(item.valor * 100), 0) / 100);
const expenseOpen = computed(() => (data.value?.despesas || []).reduce((sum, item) => sum + (item.pagamento ? 0 : Math.round(item.valor * 100)), 0) / 100);
const data = ref(null);
const loading = ref(true);
const error = ref('');
const notice = ref('');
const dialog = ref(null);
const formType = ref('');
const draft = ref({});
const saving = ref(false);
const formError = ref('');
let controller;

const moneyFormat = new Intl.NumberFormat('pt-BR', { style: 'currency', currency: 'BRL' });
const numberFormat = new Intl.NumberFormat('pt-BR', { maximumFractionDigits: 2 });
const money = (value) => value == null ? '—' : moneyFormat.format(value);
const count = (value) => value == null ? '—' : numberFormat.format(value);
const volume = (value) => value == null ? '—' : count(value) + ' m³';
const pct = (value) => value == null ? '—' : count(value) + '%';
const ratio = (a, b) => a != null && b > 0 ? a / b : null;
const percent = (a, b) => b > 0 && a != null ? a / b * 100 : null;
const dateLabel = (value) => value ? value.slice(0, 10).split('-').reverse().join('/') : '—';
const monthFormat = new Intl.DateTimeFormat('pt-BR', { month: 'short', year: '2-digit', timeZone: 'UTC' });
const labelMonth = (value) => monthFormat.format(new Date(value + '-01T00:00:00Z'));
const total = (items, key) => items.reduce((sum, item) => sum + (Number(item[key]) || 0), 0);
const card = (label, value, detail, tone = 'violet') => ({ label, value, detail, tone });
const metricIcons = {
  "Faturamento no mês": "wallet",
  "Faturamento por competência": "wallet",
  "Resultado registrado": "trend",
  "Clientes com faturamento": "users",
  "Armazenamento consumido": "storage",
  "Pacotes despachados": "truck",
  "Peças de Full montadas": "package",
  "Coletas CyberSegura": "truck",
  "A despachar hoje": "clock",
  "Despachados hoje": "truck",
  "SLA de despacho em 24h": "clock",
  "Despesas no mês": "expense",
  "Atingimento do orçado": "target",
  "Distribuição estimada": "percent",
  "Concentração do maior cliente": "donut",
  "Ticket médio de armazenamento": "storage",
  "Vendas dos clientes (GMV)": "bars",
  "Avisos prévios": "alert",
  "Contas a receber": "flow",
  "Recebido no mês": "wallet",
  "Inadimplência": "alert",
  "Saldo informado": "wallet"
};
const metricIcon = (label) => metricIcons[label] || "pulse";
const selected = computed(() => data.value?.financeiro.at(-1) || {});
const sales = computed(() => data.value?.vendas.totais || {});
const full = computed(() => data.value?.full || []);
const metas = computed(() => data.value?.metas || {});
const historico = computed(() => (data.value?.financeiro || []).map((m) => ({ nome: labelMonth(m.mes), valor: m.receita, orcado: m.orcamento })));
const storageClients = computed(() => storage.value.clients.filter((item) => !cliente.value || item.uid === cliente.value));
const storageNumbers = computed(() => {
  if (storageLoading.value || storageError.value) return { used: null, contracted: null };
  if (cliente.value && !storageClients.value.length) return { used: null, contracted: null };
  return { used: total(storageClients.value, 'consumedVolume'), contracted: total(storageClients.value, 'contractedVolume') };
});
const resultado = computed(() => selected.value.receita == null || selected.value.despesas == null
  ? null : selected.value.receita - selected.value.despesas);
const rankedClients = computed(() => (data.value?.clientes || []).filter((item) => item.receita > 0 && (!cliente.value || item.uid === cliente.value))
  .map((item) => ({ nome: item.nome, valor: item.receita, armazenamento: item.armazenamento })).sort((a, b) => b.valor - a.valor));
const mix = computed(() => grouped(data.value?.composicao || [], (item) => ({
  storage: 'Armazenamento', shipment: 'Expedição', manual: 'Serviços avulsos',
}[item.tipo] || 'Outras receitas')).filter(({ valor }) => valor > 0));
const storageRevenue = computed(() => mix.value.find(({ nome }) => nome === 'Armazenamento')?.valor || 0);
const recurrent = computed(() => [
  { nome: 'Armazenamento', valor: storageRevenue.value },
  { nome: 'Demais serviços', valor: (selected.value.receita || 0) - storageRevenue.value },
].filter(({ valor }) => valor > 0));
const expenseGroups = computed(() => grouped(data.value?.despesas || [], (item) => item.categoria));
const modes = computed(() => (data.value?.vendas.modalidades || []).filter(({ valor }) => valor > 0));
const channels = computed(() => (data.value?.vendas.canais || []).map((item) => ({ ...item, nome: item.nome === 'ML' ? 'Mercado Livre' : item.nome })));
const accounts = computed(() => (data.value?.vendas.contas || []).map((item) => ({ ...item, nome: item.nome + ' · ' + item.canal })));
const collections = computed(() => (data.value?.coletas || []).find((item) => item.mes === data.value?.mes));
const collectionHistory = computed(() => (data.value?.coletas || []).map(({ mes, quantidade }) => ({ nome: labelMonth(mes), valor: quantidade })));
const dispatchDaily = computed(() => (data.value?.vendas.despachos || []).map(({ dia, quantidade }) => ({ nome: dateLabel(dia).slice(0, 5), valor: quantidade })));
const fullDaily = computed(() => full.value.map(({ dia, pecas }) => ({ nome: dateLabel(dia).slice(0, 5), valor: pecas })));
const quick = computed(() => [
  card('Pacotes despachados', count(sales.value.despachados), sales.value.semId ? count(sales.value.semId) + ' pedidos contabilizados sem ID de pacote' : 'Pedidos vendidos na competência', 'cyan'),
  card('Peças de Full montadas', count(total(full.value, 'pecas')), count(total(full.value, 'montagens')) + ' montagens registradas'),
  card('Coletas CyberSegura', count(collections.value?.quantidade), collections.value ? money(collections.value.valor) + ' faturados' : 'Sem item identificado na competência', 'green'),
  card('A despachar hoje', count(sales.value.aDespacharHoje), 'Prazo de despacho no recorte', 'orange'),
]);

const cards = computed(() => {
  const f = selected.value;
  const s = sales.value;
  const gmv = data.value?.vendas.gmv || {};
  if (aba.value === 'operacao') return [
    quick.value[3],
    card('Despachados hoje', s.comData ? count(s.despachadosHoje) : '—', 'Apenas pacotes com data registrada', 'cyan'),
    quick.value[1],
    card('SLA de despacho em 24h', pct(percent(s.em24h, s.comData)), count(s.comData) + ' de ' + count(s.despachados) + ' pacotes com data', 'green'),
  ];
  if (aba.value === 'financeiro') return [
    card('Faturamento por competência', money(f.receita), f.rascunhos ? money(f.rascunhos) + ' em faturas em aberto para edição' : 'Total das faturas registradas'),
    card('Despesas no mês', money(f.despesas), cliente.value ? 'Despesas registradas para a empresa' : 'Lançamentos ativos da competência', 'orange'),
    card('Atingimento do orçado', pct(percent(f.receita, f.orcamento)), f.orcamento == null ? 'Orçamento a cadastrar' : 'Orçado de ' + money(f.orcamento), 'cyan'),
    card('Distribuição estimada', resultado.value == null || metas.value.distribuicao == null ? '—' : money(Math.max(0, resultado.value) * metas.value.distribuicao / 100),
      metas.value.distribuicao == null ? 'Percentual a cadastrar' : pct(metas.value.distribuicao) + ' do resultado positivo', 'green'),
  ];
  if (aba.value === 'clientes') return [
    card('Clientes com faturamento', count(f.clientes ?? 0), 'Faturas com valor positivo'),
    card('Concentração do maior cliente', cliente.value ? '—' : pct(percent(rankedClients.value[0]?.valor, f.receita)), cliente.value ? 'Disponível no recorte geral' : rankedClients.value[0]?.nome || 'Sem receita no recorte', 'cyan'),
    card('Ticket médio de armazenamento', money(ratio(storageRevenue.value, rankedClients.value.filter((item) => item.armazenamento).length)), 'Valor por cliente faturado em armazenamento', 'green'),
    card('Vendas dos clientes (GMV)', money(gmv.total), count(gmv.comValor) + ' de ' + count(gmv.pedidos) + ' pedidos com valor em BRL', 'orange'),
    card('Avisos prévios', count(metas.value.avisos_previos), 'Quantidade informada para a competência'),
    card('Armazenamento consumido', volume(storageNumbers.value.used), volume(storageNumbers.value.contracted) + ' contratado · ocupação atual', 'cyan'),
  ];
  return [
    card('Faturamento no mês', money(f.receita), f.rascunhos ? money(f.rascunhos) + ' em faturas em aberto para edição' : 'Total das faturas por competência'),
    card('Resultado registrado', money(resultado.value), f.despesas == null ? 'Despesas da competência ainda indisponíveis' : money(f.despesas) + ' em despesas · margem ' + pct(percent(resultado.value, f.receita)), 'green'),
    card('Clientes com faturamento', count(f.clientes ?? 0), 'Faturas com valor positivo', 'cyan'),
    card('Armazenamento consumido', volume(storageNumbers.value.used), volume(storageNumbers.value.contracted) + ' contratado · ocupação atual', 'orange'),
  ];
});
const cashCards = computed(() => [
  card('Contas a receber', money(selected.value.aberto), 'Faturas fechadas ou com cobrança emitida'),
  card('Recebido no mês', money(selected.value.recebido), 'Baixas locais e pagamentos conciliados', 'green'),
  card('Inadimplência', money(selected.value.vencido), count(selected.value.inadimplentes) + ' clientes com fatura vencida', 'orange'),
  card('Saldo informado', money(metas.value.saldo), metas.value.saldo_data ? 'Posição de ' + dateLabel(metas.value.saldo_data) : 'Posição bancária a cadastrar', 'cyan'),
]);

function grouped(items, name) {
  const values = new Map();
  for (const item of items) values.set(name(item), (values.get(name(item)) || 0) + item.valor);
  return [...values].map(([nome, valor]) => ({ nome, valor })).sort((a, b) => b.valor - a.valor);
}

async function reload() {
  controller?.abort();
  if (!token.value) return;
  if (!/^20\d{2}-(0[1-9]|1[0-2])$/.test(mes.value)) {
    loading.value = false;
    error.value = 'Selecione uma competência válida.';
    return;
  }
  const request = new AbortController();
  controller = request;
  loading.value = true;
  error.value = '';
  try {
    const result = await api.get('/management?' + new URLSearchParams({
      mes: mes.value, cliente: cliente.value, canal: canal.value, modalidade: modalidade.value,
    }), { signal: request.signal });
    if (!request.signal.aborted) data.value = result;
  } catch (failure) {
    if (!request.signal.aborted) error.value = failure.message;
  } finally {
    if (!request.signal.aborted) loading.value = false;
  }
}

function clearFilters() {
  cliente.value = '';
  canal.value = '';
  modalidade.value = '';
}

async function loadCatalog() {
  catalogError.value = '';
  try {
    catalog.value = await api.get('/management/cadastros');
  } catch (failure) {
    catalogError.value = failure.message;
  }
}

function updateCatalog(item) {
  catalog.value = [...catalog.value.filter((current) => current.id !== item.id), item].sort(
    (a, b) => Number(b.ativo) - Number(a.ativo) || a.nome.localeCompare(b.nome, 'pt-BR')
  );
  reload();
}

function openCatalog() {
  dialog.value.close();
  aba.value = 'financeiro';
  financeArea.value = 'cadastros';
}

async function openForm(type, item) {
  notice.value = '';
  formError.value = '';
  formType.value = type;
  draft.value = type === 'settings' ? { ...metas.value }
    : item ? { ...item, pagamento: type === 'payment' ? today : item.pagamento }
      : { mes: mes.value, categoria_id: null, subcategoria_id: null, forma_id: null, banco_id: null };
  await nextTick();
  dialog.value.showModal();
}

function clearForm() {
  formType.value = '';
  draft.value = {};
  formError.value = '';
}

async function save() {
  if (saving.value) return;
  saving.value = true;
  formError.value = '';
  const values = draft.value;
  const numeric = (value) => value == null || value === '' ? null : Number(value);
  try {
    if (formType.value === 'expense') {
      await api.post('/management/despesas', { ...values, valor: numeric(values.valor) });
      notice.value = 'Despesa registrada.';
      aba.value = 'financeiro';
      financeArea.value = 'despesas';
    } else if (formType.value === 'settings') {
      await api.put('/management/metas/' + mes.value, {
        orcamento: numeric(values.orcamento), distribuicao: numeric(values.distribuicao), saldo: numeric(values.saldo),
        saldo_data: values.saldo_data || null, avisos_previos: numeric(values.avisos_previos),
      });
      notice.value = 'Dados da competência atualizados.';
    } else {
      const pagar = formType.value === 'payment';
      await api.patch('/management/despesas/' + values.id, {
        acao: pagar ? 'pagar' : 'cancelar', pagamento: values.pagamento, forma_id: values.forma_id, banco_id: values.banco_id,
      });
      notice.value = pagar ? 'Pagamento registrado.' : 'Despesa cancelada.';
    }
    dialog.value.close();
    if (formType.value === 'expense' && values.mes !== mes.value) mes.value = values.mes;
    else await reload();
  } catch (failure) {
    formError.value = failure.message;
  } finally {
    saving.value = false;
  }
}
watch([token, mes, cliente, canal, modalidade], reload, { immediate: true });
watch(token, (value) => { if (value) fetchSummary(); }, { immediate: true });
watch(token, (value) => { if (value) loadCatalog(); }, { immediate: true });
watch(cliente, () => { modalidade.value = ''; });
onBeforeUnmount(() => { controller?.abort(); cancelSummary(); });
</script>

<style scoped>
.finance-nav { display:flex; flex-wrap:wrap; gap:.45rem; margin:1rem 0; }
.finance-nav .button[aria-pressed="true"] { background:#eee8fd; color:#5732af; border-color:#dbcdf6; }
.button.secondary-accent { color:#583bc2; }
.button.destructive { color:#526078; }
.button.destructive:hover { color:#9d2941; border-color:#efbfc7; background:#fff5f6; }
.expense-period { color:#59657a; font-size:.8rem; margin:.25rem 0 0; }
.expense-totals { display:flex; flex-wrap:wrap; gap:.55rem; margin:0 0 .9rem; }
.expense-totals span { display:flex; align-items:center; gap:.45rem; padding:.4rem .65rem; background:#f5f3fc; color:#45346d; border-radius:8px; font-size:.8rem; }
.expense-totals svg { width:16px; height:16px; }
.expense-detail { display:block; margin-top:.25rem; color:#59657a; font-size:.77rem; }
.catalog-prompt { grid-column:1 / -1; color:#5e4b88; margin:0; font-size:.82rem; }
.payment-options { margin-top:.65rem; }
.dialog-fields select { width:100%; min-height:38px; padding:.35rem .6rem; border:1px solid #cbd5e1; border-radius:8px; background:#fff; color:inherit; font:inherit; }
.shell { display: flex; min-height: 100vh; background: #f3f4f6; color: #0f172a; font-family: var(--font-sans); }
.main { flex: 1; min-width: 0; }
.dashboard { max-width: 1660px; margin: auto; padding: 20px 26px 34px; }
.heading, .section-title, .actions { display: flex; flex-wrap: wrap; align-items: center; justify-content: space-between; gap: 12px; }
.heading { margin-bottom: 12px; }
h1 { margin: 0; font-size: clamp(1.375rem, 1.9vw, 1.75rem); letter-spacing: -.025em; }
.button { display: inline-flex; align-items: center; justify-content: center; min-height: 36px; padding: 6px 10px; border: 1px solid #dbe0ea; border-radius: 9px; background: white; color: #35435a; font-weight: 650; font-size: 13px; text-decoration: none; cursor: pointer; }
.button:hover { border-color: #6950db; color: #5639bf; }
.button:disabled { opacity: .55; cursor: default; }
.primary { background: #694bdb; border-color: #694bdb; color: white; }
.primary:hover { background: #593bc8; color: white; }
.compact { min-height: 32px; padding: 4px 8px; }
.tabs { display: flex; gap: 16px; margin-bottom: 12px; border-bottom: 1px solid #dce2ec; }
.tabs button { display: inline-flex; align-items: center; gap: 7px; padding: 10px 4px; margin-bottom: -1px; border: 0; border-bottom: 2px solid transparent; background: transparent; color: #48576c; white-space: nowrap; font: inherit; font-size: 13px; font-weight: 600; cursor: pointer; }
.tabs button[aria-pressed=true] { border-color: #694bdb; color: #583bc2; }
.filters { display: flex; flex-wrap: wrap; align-items: end; gap: 10px; }
.filters label { flex: 1 1 150px; max-width: 330px; min-width: 0; }
label { min-width: 0; display: grid; gap: 5px; color: #526176; font-size: 12px; font-weight: 650; }
.dashboard :is(input, select) { box-sizing: border-box; height: 40px; min-height: 40px; max-width: 100%; width: 100%; min-width: 0; border: 1px solid #dde3ed; background: #fff; color: #17263d; border-radius: 8px; font: inherit; font-size: 14px; padding: 7px 9px; }
:where(button,a,input,select):focus-visible { outline: 2px solid #6950db; outline-offset: 2px; }
.filter-note { color: #58657b; font-size: 12px; margin: 7px 0 12px; }
.cards { display: grid; grid-template-columns: repeat(4,minmax(0,1fr)); gap: 12px; }
.metric, .panel { min-width: 0; background: white; border: 1px solid #e4e8f0; border-radius: 10px; padding: 14px 15px; }
.metric > strong { display: block; margin: 5px 0 4px; font-size: clamp(1.3rem, 2vw, 2rem); letter-spacing: -.025em; overflow-wrap: anywhere; font-variant-numeric: tabular-nums; }
.metric p { margin: 0; font-size: 12px; color: #5e6a7d; }
.split { display: grid; grid-template-columns: repeat(2,minmax(0,1fr)); gap: 12px; margin: 12px 0; }
.wide { grid-template-columns: minmax(0, 1.6fr) minmax(0, 1fr); }
.three { grid-template-columns: repeat(3,minmax(0,1fr)); }
.spaced { margin-bottom: 12px; }
.panel { margin-top: 12px; }
.split > .panel { margin-top: 0; }
.section-title { margin-bottom: 12px; }
h2 { margin: 0; font-size: 15px; }
.section-title span, .empty { font-size: 13px; color: #5e6a7d; }
.table-wrap { overflow: auto; }
.storage-table { max-height: 330px; }
table { width: 100%; border-collapse: collapse; text-align: left; font-size: 13px; }
th, td { padding: 9px; border-bottom: 1px solid #edf0f5; }
thead th { font-size: 11px; text-transform: uppercase; color: #5e6a7d; }
.row-actions { display: flex; flex-wrap: wrap; gap: 5px; }
.notice,.error,.loading { border-radius: 8px; padding: 10px 12px; font-size: 14px; }
.notice { background: #e4fbef; color: #125f48; }
.error { background: #fff0f0; color: #9e2536; }
.loading { color: #4b596f; background: white; }
.dialog { width: min(540px, calc(100% - 32px)); max-height: calc(100dvh - 32px); margin: auto; padding: 20px; border: 1px solid #e4e8f0; border-radius: 16px; color: #17263d; box-shadow: 0 20px 60px #17294530; }
.dialog::backdrop { background: #17263d70; }
.dialog header p { margin: 4px 0 16px; color: #5e6a7d; font-size: 13px; }
.dialog-fields { display: grid; gap: 10px; grid-template-columns: repeat(2,minmax(0,1fr)); }
.dialog footer { display: flex; justify-content: flex-end; gap: 8px; margin-top: 16px; }
@media(max-width: 1080px) { .dashboard { padding: 18px; } .cards { grid-template-columns: repeat(2,minmax(0,1fr)); } .three { grid-template-columns: repeat(2,minmax(0,1fr)); } }
@media(max-width: 710px) { .dashboard { padding: 14px 12px 26px; } .actions { justify-content: flex-start; } .split { grid-template-columns: minmax(0,1fr); } .metric { padding: 13px; } }

.button { gap: 6px; box-sizing: border-box; }
.button svg, .tabs svg { width: 15px; height: 15px; flex: none; }
.tabs button:hover { color: #583bc2; }
.filter-panel { padding: 10px 12px; margin-bottom: 12px; background: #fff; border: 1px solid #e2e6ef; border-radius: 10px; }
.filter-context { display: flex; flex-wrap: wrap; justify-content: space-between; gap: 4px 14px; margin-top: 8px; color: #58657b; font-size: 11px; }
.filter-context p { margin: 0; }
.filter-context details { margin-left: auto; max-width: 100%; }
.filter-context details[open] { flex: 1 0 100%; }
.filter-context details p { margin-top: 4px; }
.filter-context summary { cursor: pointer; }
.metric { --tone: #5e41cc; }
.metric[data-tone=cyan] { --tone: #087c94; }
.metric[data-tone=green] { --tone: #0e795c; }
.metric[data-tone=orange] { --tone: #a95b16; }
.metric-head { display: flex; gap: 7px; align-items: flex-start; flex-direction: row-reverse; justify-content: space-between; color: #4d5c71; font-size: 12px; line-height: 1.3; font-weight: 650; }
.metric-icon { display: grid; place-items: center; flex: none; color: var(--tone,#5e41cc); }
.metric-icon svg { width: 16px; height: 16px; }
.metric > strong { margin-block: 7px 4px; line-height: 1.05; }
thead th { background: #f4f6fa; }
tbody tr:hover { background: #faf9ff; }
.payment-status { display: inline-flex; padding: 4px 8px; border-radius: 30px; font-size: 11px; font-weight: 700; background: #f0edf9; color: #5b448a; white-space: nowrap; }
.payment-status[data-state=paid] { color: #116b52; background: #e3f7ec; }
.payment-status[data-state=late] { color: #a42b3c; background: #ffedf0; }
.dialog { padding: 24px; }
.dialog-title { display: flex; align-items: center; gap: 10px; margin-bottom: 16px; }
.dialog-icon { display:grid; place-items:center; width:40px; height:40px; flex:none; border-radius:10px; color:#583bc2; background:#f0eaff; }
.dialog-icon.is-destructive { color:#9d2941; background:#fff0f2; }
.button.primary.confirm-destructive { background:#a72c43; border-color:#a72c43; color:white; }
.dialog .dialog-title p { margin: 4px 0 0; }
.dialog-title .button { margin-left: auto; }
@media (max-width: 370px) {
  .cards { grid-template-columns: minmax(0,1fr); }
}
@media (max-width: 710px) {
  .tabs { display: grid; grid-template-columns: repeat(4,minmax(0,1fr)); gap: 3px; }
  .tabs button { display: grid; justify-items: center; gap: 4px; padding: 8px 2px; font-size: 11px; }
  .heading .actions { gap: 5px; }
  .heading .button { font-size: 11px; min-height: 34px; padding: 5px 7px; }
  .dashboard .filters :is(input, select) { font-size: 12px; }
  .dashboard .filters input[type=month] { padding-inline: 6px; }
}
</style>
