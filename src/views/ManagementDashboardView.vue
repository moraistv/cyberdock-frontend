<template>
  <div class="shell">
    <SidebarComponent />
    <div class="main">
      <TopbarComponent />
      <main class="dashboard">
        <header class="heading">
          <div class="hero-title">
            <span class="hero-icon"><ManagementIcon :name="activeTab.icon" /></span>
            <div><h1>Dashboard de Gestão</h1><p>{{ activeTab.description }}</p></div>
          </div>
          <div class="actions">
            <RouterLink class="button" to="/admin/dashboard">Painel operacional <ManagementIcon name="arrow" /></RouterLink>
            <button class="button" type="button" @click="reload" :disabled="loading"><ManagementIcon name="refresh" /> Atualizar</button>
            <button class="button primary" type="button" @click="openForm('expense')" :disabled="!data || !!cliente"><ManagementIcon name="plus" /> Nova despesa</button>
          </div>
        </header>

        <nav class="tabs" aria-label="Áreas da gestão">
          <button v-for="tab in tabs" :key="tab.id" type="button" :aria-pressed="aba === tab.id" @click="aba = tab.id"><ManagementIcon :name="tab.icon" /> {{ tab.title }}</button>
        </nav>
        <section class="filter-panel" aria-label="Recorte dos indicadores">
        <form class="filters" aria-label="Filtros da gestão" @submit.prevent>
          <label>Competência<input type="month" min="2000-01" max="2099-12" v-model="mes"></label>
          <label>Cliente<select v-model="cliente"><option value="">Todos os clientes</option><option v-for="item in data?.clientes || []" :key="item.uid" :value="item.uid">{{ item.nome }}</option></select></label>
          <template v-if="aba !== 'financeiro'">
            <label>Canal de venda<select v-model="canal" @change="modalidade = ''"><option value="">Todos os canais</option><option value="ML">Mercado Livre</option><option>Shopee</option><option>TikTok</option></select></label>
            <label>Modalidade de envio<select v-model="modalidade"><option value="">Todas as modalidades</option><option v-for="item in data?.vendas.opcoes || []" :key="item">{{ item }}</option></select></label>
          </template>
          <button v-if="cliente || canal || modalidade" class="button" type="button" @click="clearFilters"><ManagementIcon name="close" /> Limpar filtros</button>
        </form>
        <p class="filter-note">{{ aba === 'financeiro' ? 'Valores por competência. Recebimentos usam a data da baixa.' : 'Canal e modalidade filtram pedidos, despachos e GMV. Faturas, Full e armazenagem usam competência e cliente conforme a fonte.' }}</p>
        <p v-if="mes === today.slice(0, 7)" class="period-note">Competência em andamento · dados até {{ dateLabel(today) }}</p>
        </section>

        <p v-if="notice" class="notice" role="status">{{ notice }}</p>
        <p v-if="error" class="error" role="alert">{{ error }}</p>
        <p v-if="loading" class="loading" role="status">Carregando indicadores…</p>

        <template v-if="data && !loading && !error">
          <div class="section-heading"><h2>{{ activeTab.title }}</h2><span><ManagementIcon name="calendar" /> {{ labelMonth(data.mes) }}</span></div>
          <div class="cards">
            <article v-for="card in cards" :key="card.label" class="metric" :data-tone="card.tone">
              <span class="metric-head"><i class="metric-icon"><ManagementIcon :name="metricIcon(card.label)" /></i>{{ card.label }}</span><strong>{{ card.value }}</strong><p>{{ card.detail }}</p>
            </article>
          </div>

          <template v-if="aba === 'visao'">
            <div class="split wide">
              <ManagementChart title="Evolução do faturamento" subtitle="Últimas seis competências" :rows="historico" color="#0da9bc" money compare :height="290" />
              <ManagementChart title="Composição do faturamento" type="donut" :rows="mix" money :height="290" />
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
              <header class="section-title"><h2>Despesas da competência</h2><button class="button" type="button" @click="openForm('settings')"><ManagementIcon name="settings" /> Metas e dados do mês</button></header>
              <div v-if="data.despesas.length" class="table-wrap">
                <table><thead><tr><th>Despesa</th><th>Categoria</th><th>Vencimento</th><th>Pagamento</th><th>Valor</th><th>Ações</th></tr></thead>
                  <tbody><tr v-for="item in data.despesas" :key="item.id">
                    <th scope="row">{{ item.descricao }}</th><td>{{ item.categoria }}</td><td>{{ dateLabel(item.vencimento) }}</td><td><span class="payment-status" :data-state="item.pagamento ? 'paid' : item.vencimento && item.vencimento < today ? 'late' : 'open'">{{ item.pagamento ? dateLabel(item.pagamento) : item.vencimento && item.vencimento < today ? 'Vencida' : 'Em aberto' }}</span></td><td>{{ money(item.valor) }}</td>
                    <td class="row-actions"><button v-if="!item.pagamento" class="button compact" type="button" @click="openForm('payment', item)">Dar baixa</button><button class="button compact" type="button" @click="openForm('cancel', item)">Cancelar</button></td>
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
            <header class="dialog-title"><span class="metric-icon"><ManagementIcon :name="formType === 'settings' ? 'settings' : 'expense'" /></span><div><h2>{{ formTitles[formType] }}</h2><p>{{ labelMonth(mes) }}</p></div><button class="button compact" type="button" aria-label="Fechar" @click="dialog.close()" :disabled="saving"><ManagementIcon name="close" /></button></header>
            <div v-if="formType === 'expense'" class="dialog-fields">
              <label>Descrição<input v-model.trim="draft.descricao" maxlength="180" required></label>
              <label>Categoria<input v-model.trim="draft.categoria" list="gestao-categorias" maxlength="80" required></label>
              <datalist id="gestao-categorias"><option v-for="category in categories" :key="category" :value="category" /></datalist>
              <label>Valor (R$)<input v-model="draft.valor" type="number" min="0.01" max="9999999999.99" step="0.01" required></label>
              <label>Vencimento<input v-model="draft.vencimento" type="date"></label>
              <label>Pagamento<input v-model="draft.pagamento" type="date" :max="today"></label>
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
            <p v-if="formError" class="error" role="alert">{{ formError }}</p>
            <footer><button type="button" class="button" @click="dialog.close()" :disabled="saving">Voltar</button><button type="submit" class="button primary" :disabled="saving">{{ saving ? 'Salvando…' : 'Confirmar' }}</button></footer>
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
import { useApi } from '../composables/useApi';
import { useAuth } from '../composables/useAuth';
import { useMasterStorageSummary } from '../composables/useMasterStorageSummary';

const tabs = [
  { id: 'visao', title: 'Visão geral', icon: 'overview', description: 'Faturamento, resultado e volume da operação em um só lugar.' },
  { id: 'financeiro', title: 'Financeiro', icon: 'wallet', description: 'Acompanhe o resultado por competência, as despesas e as cobranças.' },
  { id: 'operacao', title: 'Operação', icon: 'truck', description: 'Expedição, montagens de Full, modalidades e canais de venda.' },
  { id: 'clientes', title: 'Clientes', icon: 'users', description: 'Receita, concentração e ocupação de armazenamento por cliente.' },
];
const formTitles = { expense: 'Nova despesa', settings: 'Metas e dados do mês', payment: 'Registrar pagamento', cancel: 'Cancelar despesa' };
const categories = ['Folha salarial', 'Licenças de software', 'Contabilidade', 'Embalagem', 'Alimentação', 'Infraestrutura', 'Benefícios', 'Veículos', 'Impostos', 'Outras despesas'];
const { token } = useAuth();
const api = useApi();
const { summary: storage, error: storageError, isLoading: storageLoading, fetchSummary, cancelSummary } = useMasterStorageSummary();
const today = new Intl.DateTimeFormat('sv-SE', { timeZone: 'America/Sao_Paulo' }).format();
const mes = ref(today.slice(0, 7));
const cliente = ref('');
const canal = ref('');
const modalidade = ref('');
const aba = ref('visao');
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
const activeTab = computed(() => tabs.find(({ id }) => id === aba.value));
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

async function openForm(type, item) {
  notice.value = '';
  formError.value = '';
  formType.value = type;
  draft.value = type === 'settings' ? { ...metas.value } : item ? { ...item, pagamento: type === 'payment' ? today : item.pagamento } : {};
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
      await api.post('/management/despesas', { ...values, mes: mes.value, valor: numeric(values.valor) });
      notice.value = 'Despesa registrada.';
      aba.value = 'financeiro';
    } else if (formType.value === 'settings') {
      await api.put('/management/metas/' + mes.value, {
        orcamento: numeric(values.orcamento), distribuicao: numeric(values.distribuicao), saldo: numeric(values.saldo),
        saldo_data: values.saldo_data || null, avisos_previos: numeric(values.avisos_previos),
      });
      notice.value = 'Dados da competência atualizados.';
    } else {
      const pagar = formType.value === 'payment';
      await api.patch('/management/despesas/' + values.id, { acao: pagar ? 'pagar' : 'cancelar', pagamento: values.pagamento });
      notice.value = pagar ? 'Pagamento registrado.' : 'Despesa cancelada.';
    }
    dialog.value.close();
    await reload();
  } catch (failure) {
    formError.value = failure.message;
  } finally {
    saving.value = false;
  }
}
watch([token, mes, cliente, canal, modalidade], reload, { immediate: true });
watch(token, (value) => { if (value) fetchSummary(); }, { immediate: true });
watch(cliente, () => { modalidade.value = ''; });
onBeforeUnmount(() => { controller?.abort(); cancelSummary(); });
</script>

<style scoped>
.shell { display: flex; min-height: 100vh; background: #f3f4f6; color: #0f172a; font-family: var(--font-sans); }
.main { flex: 1; min-width: 0; }
.dashboard { max-width: 1660px; margin: auto; padding: 26px 30px 40px; }
.heading, .section-title, .actions { display: flex; flex-wrap: wrap; align-items: center; justify-content: space-between; gap: 12px; }
.heading { margin-bottom: 18px; }
h1 { margin: 0; font-size: clamp(1.5rem, 2.15vw, 2rem); letter-spacing: -.025em; }
.heading p:not(.breadcrumb) { margin: 4px 0 0; color: #596679; font-size: 14px; }
.button { display: inline-flex; align-items: center; justify-content: center; min-height: 38px; padding: 7px 12px; border: 1px solid #dbe0ea; border-radius: 9px; background: white; color: #35435a; font-weight: 650; font-size: 13px; text-decoration: none; cursor: pointer; }
.button:hover { border-color: #6950db; color: #5639bf; }
.button:disabled { opacity: .55; cursor: default; }
.primary { background: #694bdb; border-color: #694bdb; color: white; }
.primary:hover { background: #593bc8; color: white; }
.compact { min-height: 32px; padding: 4px 8px; }
.tabs { display: flex; overflow-x: auto; gap: 5px; margin-bottom: 12px; padding: 5px; border: 1px solid #e4e8f0; border-radius: 12px; background: white; }
.tabs button { padding: 9px 14px; border: 0; border-radius: 8px; background: transparent; color: #48576c; white-space: nowrap; font-weight: 650; cursor: pointer; }
.tabs button[aria-pressed=true] { background: #eee9ff; color: #583bc2; }
.filters { display: flex; flex-wrap: wrap; align-items: end; gap: 10px; }
.filters label { flex: 1 1 150px; max-width: 330px; min-width: 0; }
label { min-width: 0; display: grid; gap: 5px; color: #526176; font-size: 12px; font-weight: 650; }
.dashboard :is(input, select) { box-sizing: border-box; height: 40px; min-height: 40px; max-width: 100%; width: 100%; min-width: 0; border: 1px solid #dde3ed; background: #fff; color: #17263d; border-radius: 8px; font: inherit; font-size: 14px; padding: 7px 9px; }
:where(button,a,input,select):focus-visible { outline: 2px solid #6950db; outline-offset: 2px; }
.filter-note, .period-note { color: #58657b; font-size: 12px; margin: 7px 0 12px; }
.period-note { display: inline-flex; margin: 0 0 12px; border-radius: 30px; background: #eee9ff; padding: 4px 10px; color: #583bc2; font-weight: 650; }
.cards { display: grid; grid-template-columns: repeat(4,minmax(0,1fr)); gap: 12px; }
.metric, .panel { min-width: 0; background: white; border: 1px solid #e4e8f0; border-radius: 16px; box-shadow: 0 2px 4px #17294506; padding: 16px 18px; }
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
.dialog { width: min(540px, calc(100% - 32px)); padding: 20px; border: 1px solid #e4e8f0; border-radius: 16px; color: #17263d; box-shadow: 0 20px 60px #17294530; }
.dialog::backdrop { background: #17263d70; }
.dialog header p { margin: 4px 0 16px; color: #5e6a7d; font-size: 13px; }
.dialog-fields { display: grid; gap: 10px; grid-template-columns: repeat(2,minmax(0,1fr)); }
.dialog footer { display: flex; justify-content: flex-end; gap: 8px; margin-top: 16px; }
@media(max-width: 1080px) { .dashboard { padding: 18px; } .cards { grid-template-columns: repeat(2,minmax(0,1fr)); } .three { grid-template-columns: repeat(2,minmax(0,1fr)); } }
@media(max-width: 710px) { .dashboard { padding: 14px 12px 26px; } .actions { justify-content: flex-start; } .split { grid-template-columns: minmax(0,1fr); } .metric { padding: 13px; } }

.heading {
  position: relative; isolation: isolate; overflow: hidden;
  min-height: 122px; padding: 24px 26px; border-radius: 20px;
  background: linear-gradient(112deg,#1b2244 0%,#302461 65%,#4c3494 100%);
  color: #fff; box-shadow: 0 12px 28px #32216b24;
}
.heading::after {
  content: ''; position: absolute; z-index: -1; inset: 0; pointer-events: none;
  background: radial-gradient(ellipse at 100% 0%,#8b6bff45,transparent 52%);
}
.hero-title { display: flex; align-items: center; gap: 15px; min-width: 0; }
.hero-icon { display: grid; place-items: center; width: 52px; height: 52px; flex: none; background: #ffffff17; border: 1px solid #ffffff38; border-radius: 15px; color: #ede6ff; }
.hero-icon svg { width: 25px; height: 25px; }
.heading p:not(.breadcrumb) { color: #ebe6ff; }
.heading .button:not(.primary) { color: #fff; background: #ffffff14; border-color: #ffffff46; }
.heading .button:not(.primary):hover { background: #ffffff27; }
.heading .primary { background: #f6f2ff; color: #432797; border-color: #f6f2ff; }
.heading .primary:hover { background: #e6daff; }
.button { gap: 7px; height: auto; }
.button svg, .tabs svg, .section-heading svg { width: 16px; height: 16px; flex: none; }
.tabs button { display: inline-flex; gap: 8px; align-items: center; }
.tabs button:hover { background: #f5f2fc; color: #583bc2; }
.filter-panel { padding: 12px 14px; margin: 0 0 16px; background: #fff; border: 1px solid #e2e6ef; border-radius: 14px; }
.filter-panel .filter-note { margin: 8px 0 0; }
.period-note { margin: 8px 0 0; }
.section-heading { display: flex; align-items: center; justify-content: space-between; gap: 8px; margin: 12px 0 10px; }
.section-heading > span { display: inline-flex; align-items: center; gap: 6px; color: #526176; font-size: 12px; font-weight: 650; }
.metric { --tone: #5e41cc; --tone-surface: #f0ebff; border: 1px solid #e3e7f0; box-shadow: 0 3px 12px #19285a05; }
.metric[data-tone=cyan] { --tone: #087c94; --tone-surface: #e7f8fb; }
.metric[data-tone=green] { --tone: #0e795c; --tone-surface: #e6f8ef; }
.metric[data-tone=orange] { --tone: #a95b16; --tone-surface: #fff2df; }
.metric-head { display: flex; gap: 9px; align-items: center; min-height: 36px; text-transform: uppercase; letter-spacing: .045em; color: #4d5c71; font-size: 11px; font-weight: 700; }
.metric-icon { display: grid; place-items: center; width: 34px; height: 34px; border-radius: 10px; flex: none; color: var(--tone,#5e41cc); background: var(--tone-surface,#f0ebff); }
.metric-icon svg { width: 19px; height: 19px; }
.metric > strong { margin-block: 10px 4px; line-height: 1.05; }
thead th { background: #f4f6fa; }
tbody tr:hover { background: #faf9ff; }
.payment-status { display: inline-flex; padding: 4px 8px; border-radius: 30px; font-size: 11px; font-weight: 700; background: #f0edf9; color: #5b448a; white-space: nowrap; }
.payment-status[data-state=paid] { color: #116b52; background: #e3f7ec; }
.payment-status[data-state=late] { color: #a42b3c; background: #ffedf0; }
.dialog { padding: 24px; }
.dialog-title { display: flex; align-items: center; gap: 10px; margin-bottom: 16px; }
.dialog .dialog-title p { margin: 4px 0 0; }
.dialog-title .button { margin-left: auto; }
@media(max-width: 710px) {
  .heading { padding: 18px 14px; border-radius: 15px; }
  .hero-icon { width: 40px; height: 40px; }
  .hero-title { gap: 10px; }
  .heading p:not(.breadcrumb) { font-size: 12px; }
  .heading .actions { gap: 6px; }
  .heading .button { min-height: 34px; font-size: 11px; padding: 6px 8px; }
  .metric-head { font-size: 10px; line-height: 1.25; gap: 6px; }
  .metric-icon { width: 28px; height: 28px; border-radius: 8px; }
  .metric-icon svg { width: 16px; height: 16px; }
}
@media (max-width: 370px) {
  .cards { grid-template-columns: minmax(0,1fr); }
}
@media (max-width: 710px) {
  .tabs { display: grid; grid-template-columns: repeat(4,minmax(0,1fr)); gap: 3px; }
  .tabs button { display: grid; justify-items: center; gap: 4px; padding: 8px 2px; font-size: 11px; }
  .dashboard .filters :is(input, select) { font-size: 12px; }
  .dashboard .filters input[type=month] { padding-inline: 6px; }
}
</style>
