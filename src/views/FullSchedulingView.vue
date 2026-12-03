<template>
  <div class="full-shell">
    <SidebarComponent />
    <div class="full-workspace">
      <TopbarComponent />
      <main class="full-main">
        <header class="full-heading">
          <div><h1>Agendamento Full</h1>
            <p>{{ admin ? 'Gerencie a preparação e o despacho dos agendamentos.' : 'Solicite o envio de produtos ao Full e acompanhe cada etapa.' }}</p>
          </div>
          <div class="actions">
            <button type="button" @click="showAlerts = !showAlerts" :aria-expanded="showAlerts">Notificações{{ unread ? ` (${unread})` : '' }}</button>
            <button v-if="admin" type="button" @click="rulesOpen = !rulesOpen" :aria-expanded="rulesOpen">Regras de agendamento</button>
            <button v-else type="button" class="primary" @click="toggleCreate">{{ creating ? 'Fechar solicitação' : 'Novo agendamento' }}</button>
          </div>
        </header>

        <p v-if="error" class="error" role="alert">{{ error }}</p>
        <p v-if="feedback" class="feedback" role="status">{{ feedback }}</p>

        <section v-if="showAlerts" class="panel" aria-label="Notificações do Full">
          <h2>Notificações</h2>
          <p v-if="!alerts.length" class="muted">Nenhuma notificação recebida.</p>
          <ul class="stack">
            <li v-for="alert in alerts" :key="alert.event_id">
              <button type="button" class="alert-row" :class="{ unread: !alert.read_at }" @click="openAlert(alert)">
                <span>{{ statuses[alert.status] }} · {{ shortId(alert.request_id) }}</span><small>{{ dateTime(alert.created_at) }}</small>
              </button>
            </li>
          </ul>
        </section>

        <form v-if="admin && rulesOpen" class="panel flow" @submit.prevent="saveRules">
          <h2>Regras de agendamento</h2>
          <div class="fields">
            <label>Dias para antecedência<select v-model="ruleDraft.dayType"><option value="business">Úteis (segunda a sexta)</option><option value="calendar">Corridos</option></select></label>
            <label>Agendamentos por dia<input v-model.number="ruleDraft.dailyCapacity" type="number" min="1" max="10000" required></label>
          </div>
          <div v-for="(band, index) in ruleDraft.bands" :key="index" class="fields band">
            <label>Até quantas unidades<input v-model.number="band.max" type="number" min="1" max="1000000" required></label>
            <label>Dias de antecedência<input v-model.number="band.days" type="number" min="0" max="365" required></label>
            <button type="button" :disabled="ruleDraft.bands.length === 1" @click="ruleDraft.bands.splice(index, 1)">Remover faixa</button>
          </div>
          <div class="actions">
            <button type="button" :disabled="ruleDraft.bands.length >= 30" @click="ruleDraft.bands.push({ max: '', days: '' })">Adicionar faixa</button>
            <button type="submit" class="primary" :disabled="busy">Salvar regras</button>
          </div>
        </form>

        <form v-if="creating && !admin" class="panel flow" @submit.prevent="createRequest">
          <h2>Novo agendamento</h2>
          <p v-if="!rules" class="muted">As regras de agendamento precisam ser configuradas pela CyberDock.</p>
          <label>Buscar produto ou SKU<input v-model="stockSearch" type="search" placeholder="Digite o nome ou SKU"></label>
          <div class="table-scroll">
            <table><thead><tr><th>Produto</th><th>Disponível</th><th>Quantidade para Full</th></tr></thead>
              <tbody><tr v-for="item in visibleStock" :key="item.id">
                <td><strong>{{ item.sku }}</strong><small>{{ item.descricao }}</small></td>
                <td>{{ item.available }}</td>
                <td><input v-model.number="quantities[item.id]" :aria-label="`Quantidade de ${item.sku}`" type="number" min="0" :max="item.available" :disabled="!item.available"></td>
              </tr></tbody>
            </table>
            <p v-if="!visibleStock.length" class="muted">Nenhum produto encontrado.</p>
          </div>
          <p class="muted">{{ units }} unidades selecionadas<span v-if="band"> · Antecedência mínima de {{ band.days }} dia(s)</span></p>
          <div class="fields">
            <label>Data de despacho<input v-model="scheduledDate" type="date" :min="minimumDate || today" required></label>
            <label>Etiquetas dos produtos (PDF)<input type="file" accept="application/pdf,.pdf" required @change="labels = $event.target.files[0]"></label>
          </div>
          <button type="submit" class="primary" :disabled="busy || !band">Confirmar e reservar estoque</button>
        </form>

        <div class="full-grid" :class="{ 'has-detail': detail }">
          <section class="panel flow" aria-label="Lista de agendamentos">
            <h2>{{ admin ? 'Agendamentos' : 'Meus agendamentos' }}</h2>
            <form class="fields" @submit.prevent="applyFilters">
              <label v-if="admin">Cliente<input v-model.trim="filters.client" type="search" placeholder="Nome ou e-mail"></label>
              <label>Status<select v-model="filters.status"><option value="">Todos</option><option v-for="(label, value) in statuses" :key="value" :value="value">{{ label }}</option></select></label>
              <label>De<input v-model="filters.from" type="date" :max="filters.to || undefined"></label>
              <label>Até<input v-model="filters.to" type="date" :min="filters.from || undefined"></label>
              <label class="check"><input v-model="filters.pending" type="checkbox"> Só pendentes</label>
              <button type="submit">Filtrar</button>
            </form>
            <p v-if="loading" role="status">Carregando agendamentos…</p>
            <p v-else-if="!rows.length" class="muted">Nenhum agendamento encontrado.</p>
            <ul v-if="rows.length" class="stack">
              <li v-for="row in rows" :key="row.id">
                <button type="button" class="request-row" :aria-current="detail?.id === row.id ? 'true' : undefined" @click="openDetail(row.id)">
                  <span><strong>{{ shortId(row.id) }}</strong><small v-if="admin">{{ row.client_name }}</small></span>
                  <span><span class="status" :data-status="row.status">{{ statuses[row.status] }}</span><small>{{ displayDate(row.scheduled_date) }}</small></span>
                </button>
              </li>
            </ul>
            <div v-if="page > 1 || total > page * 50" class="actions">
              <button type="button" :disabled="page <= 1" @click="changePage(-1)">Anterior</button><span>Página {{ page }}</span>
              <button type="button" :disabled="total <= page * 50" @click="changePage(1)">Próxima</button>
            </div>
          </section>

          <section v-if="detail" ref="detailsPanel" class="panel flow" aria-label="Detalhes do agendamento" tabindex="-1">
            <header class="full-heading"><div><h2>Agendamento {{ shortId(detail.id) }}</h2><p>Despacho em {{ displayDate(detail.scheduled_date) }}</p></div>
              <button type="button" @click="closeDetail">Fechar</button>
            </header>
            <div class="actions"><span class="status" :data-status="detail.status">{{ statuses[detail.status] }}</span>
              <span v-if="detail.volumes">{{ detail.volumes }} volume(s)</span>
              <span v-if="detail.dispatch_code">Código {{ detail.dispatch_code }}</span></div>
            <p v-if="nextAction" class="muted">{{ nextAction }}</p>
            <div class="table-scroll">
              <table><thead><tr><th>Produto</th><th>Unidades</th></tr></thead>
                <tbody><tr v-for="item in detail.items" :key="item.id"><td><strong>{{ item.sku }}</strong><small>{{ item.descricao }}</small></td><td>{{ item.quantity }}</td></tr></tbody>
              </table>
            </div>
            <details class="fold" open><summary>Documentos e fotos</summary>
              <ul class="stack">
                <li v-for="file in detail.files" :key="file.id">
                  <button type="button" class="alert-row" @click="download(file)"><span>{{ fileNames[file.kind] }}<small>{{ file.filename }}</small></span><small>{{ dateTime(file.created_at) }} · Baixar</small></button>
                </li>
              </ul>
            </details>

            <form v-if="action" :key="action" class="operation flow" @submit.prevent="performAction">
              <template v-if="action === 'prepared'">
                <label>Quantidade de volumes<input v-model.number="volumes" type="number" min="1" max="10000" required></label>
                <label>Fotos da preparação (até três, JPEG ou PNG)<input type="file" multiple accept="image/jpeg,image/png" required @change="photos = [...$event.target.files]"></label>
              </template>
              <template v-if="action === 'documents'">
                <label v-for="kind in documentKinds" :key="kind">{{ fileNames[kind] }} (PDF)
                  <input type="file" accept="application/pdf,.pdf" required @change="documents[kind] = $event.target.files[0]">
                </label>
                <p class="muted">Envie {{ detail.volumes }} página(s) no PDF das etiquetas, uma por volume.</p>
              </template>
              <label v-if="action === 'code'">Código de despacho<input v-model.trim="code" maxlength="120" required :disabled="detail.scheduled_date !== today"></label>
              <button type="submit" class="primary" :disabled="busy || (action === 'code' && detail.scheduled_date !== today)">{{ actionLabels[action] }}</button>
            </form>
            <form v-if="canReschedule" class="operation fields" @submit.prevent="submitAction('reschedule', { scheduledDate: newDate })">
              <label>Nova data<input v-model="newDate" type="date" :min="today" required></label>
              <button type="submit" :disabled="busy">Reagendar</button>
            </form>
            <form v-if="exceptionActions.length" class="operation flow" @submit.prevent="submitAction(exceptionAction, { note })">
              <div class="fields">
                <label>Ação operacional<select v-model="exceptionAction" required>
                  <option value="" disabled>Selecione a ação</option>
                  <option v-for="value in exceptionActions" :key="value" :value="value">{{ actionLabels[value] }}</option>
                </select></label>
                <label>Motivo<input v-model.trim="note" maxlength="1500" required></label>
              </div>
              <button type="submit" :disabled="busy || !exceptionAction">Registrar ação</button>
            </form>
            <details class="fold"><summary>Histórico</summary>
              <ol class="timeline"><li v-for="(event, index) in detail.events" :key="index">
                <strong>{{ statuses[event.status] }}</strong><small>{{ dateTime(event.created_at) }} · {{ event.actor }}</small><p v-if="event.note">{{ event.note }}</p>
              </li></ol>
            </details>
          </section>
        </div>
      </main>
    </div>
  </div>
</template>

<script setup>
import { computed, nextTick, onMounted, onUnmounted, reactive, ref, watch } from 'vue';
import { useRoute, useRouter } from 'vue-router';
import SidebarComponent from '@/components/SidebarComponent.vue';
import TopbarComponent from '@/components/TopbarComponent.vue';
import { useApi } from '@/composables/useApi';

const api = useApi();
const route = useRoute();
const router = useRouter();
const admin = computed(() => route.path.startsWith('/admin/'));
const statuses = {
  scheduled: 'Agendado', preparing: 'Em preparação', awaiting_documents: 'Aguardando documentos de envio',
  documents_received: 'Documentação recebida', finishing: 'Em finalização', awaiting_code: 'Aguardando código de despacho',
  ready: 'Pronto para despacho', dispatched: 'Despachado', cancelled: 'Cancelado', issue: 'Pendência operacional',
};
const fileNames = {
  product_labels: 'Etiquetas dos produtos', volume_labels: 'Etiquetas dos volumes', invoice: 'Nota fiscal',
  authorization: 'Autorização de entrada', photo: 'Foto da preparação',
};
const documentKinds = ['volume_labels', 'invoice', 'authorization'];
const actionLabels = {
  start: 'Iniciar preparação', prepared: 'Concluir preparação', documents: 'Enviar documentos', review: 'Iniciar conferência',
  labelled: 'Confirmar volumes etiquetados', code: 'Enviar código', dispatch: 'Confirmar despacho', resume: 'Retomar operação',
  cancel: 'Cancelar agendamento', issue: 'Registrar pendência operacional', correct_documents: 'Solicitar correção dos documentos',
};
const operationalActions = { scheduled: 'start', preparing: 'prepared', documents_received: 'review', finishing: 'labelled', ready: 'dispatch', issue: 'resume' };
const clientActions = { awaiting_documents: 'documents', awaiting_code: 'code' };
const pendingMessages = {
  scheduled: 'A equipe da CyberDock precisa iniciar a preparação.',
  preparing: 'A CyberDock está preparando os produtos.',
  awaiting_documents: 'O cliente deve enviar os três documentos de envio.',
  documents_received: 'A CyberDock deve iniciar a conferência dos documentos.',
  finishing: 'A CyberDock deve conferir a documentação e etiquetar os volumes.',
  awaiting_code: 'O cliente deve informar o código no dia do despacho.',
  ready: 'A CyberDock pode despachar os volumes.',
  issue: 'A CyberDock deve resolver a pendência registrada no histórico.',
};
const rows = ref([]);
const page = ref(1);
const total = ref(0);
const filters = reactive({ client: '', status: '', from: '', to: '', pending: false });
let appliedFilters = { ...filters };
let listRequest = 0;
let detailRequest = 0;
const rules = ref(null);
const ruleDraft = reactive({ dayType: 'business', dailyCapacity: '', bands: [{ max: '', days: '' }] });
const rulesOpen = ref(false);
const today = ref('');
const detail = ref(null);
const detailsPanel = ref(null);
const alerts = ref([]);
const unread = computed(() => alerts.value.filter((alert) => !alert.read_at).length);
const showAlerts = ref(route.query.alertas === '1');
watch(() => route.query.alertas, (value) => { if (value === '1') showAlerts.value = true; });
const loading = ref(true);
const busy = ref(false);
const error = ref('');
const feedback = ref('');
const creating = ref(false);
const stock = ref([]);
const stockSearch = ref('');
const quantities = reactive({});
const scheduledDate = ref('');
const labels = ref(null);
let requestId;
const volumes = ref('');
const photos = ref([]);
const documents = reactive({});
const code = ref('');
const newDate = ref('');
const note = ref('');
const exceptionAction = ref('');

const visibleStock = computed(() => {
  const query = stockSearch.value.trim().toLocaleLowerCase('pt-BR');
  return stock.value.filter((item) => [item.sku, item.descricao].some((text) => text?.toLocaleLowerCase('pt-BR').includes(query)));
});
const items = computed(() => stock.value.filter((item) => quantities[item.id] > 0)
  .map((item) => ({ id: item.id, quantity: Number(quantities[item.id]) })));
const units = computed(() => items.value.reduce((sum, item) => sum + item.quantity, 0));
const band = computed(() => units.value && rules.value?.bands.find(({ max }) => units.value <= max));
const minimumDate = computed(() => {
  if (!band.value || !today.value) return '';
  const date = new Date(today.value + 'T00:00:00Z');
  const business = rules.value.dayType === 'business';
  const weekend = () => [0, 6].includes(date.getUTCDay());
  let days = band.value.days;
  while (days > 0) {
    date.setUTCDate(date.getUTCDate() + 1);
    if (!business || !weekend()) days--;
  }
  while (business && weekend()) date.setUTCDate(date.getUTCDate() + 1);
  return date.toISOString().slice(0, 10);
});
const action = computed(() => (admin.value ? operationalActions : clientActions)[detail.value?.status]);
const nextAction = computed(() => pendingMessages[detail.value?.status]);
const canReschedule = computed(() => detail.value?.status === 'scheduled' || (admin.value && detail.value?.status === 'awaiting_code'));
const exceptionActions = computed(() => {
  const status = detail.value?.status;
  if (!status || ['dispatched', 'cancelled'].includes(status)) return [];
  if (!admin.value) return status === 'scheduled' ? ['cancel'] : [];
  return ['cancel', ...(status === 'issue' ? [] : ['issue']),
    ...(['documents_received', 'finishing'].includes(status) ? ['correct_documents'] : [])];
});
const shortId = (id) => '#' + id.slice(0, 8).toUpperCase();
const displayDate = (date) => date.split('-').reverse().join('/');
const dateTime = (date) => new Date(date).toLocaleString('pt-BR');

async function loadRules() {
  const data = await api.get('/full/rules');
  rules.value = data.rules;
  today.value = data.today;
  if (data.rules) Object.assign(ruleDraft, JSON.parse(JSON.stringify(data.rules)));
}

async function loadAlerts() {
  alerts.value = await api.get('/full/notifications');
}

async function loadList() {
  const request = ++listRequest;
  const query = new URLSearchParams({ ...appliedFilters, page: String(page.value) });
  loading.value = true;
  try {
    const result = await api.get('/full?' + query);
    if (request === listRequest) {
      rows.value = result.rows;
      total.value = result.total;
    }
  } finally {
    if (request === listRequest) loading.value = false;
  }
}

async function report(fn) {
  try { await fn(); } catch (failure) { error.value = failure.message; }
}

function applyFilters() {
  appliedFilters = { ...filters };
  page.value = 1;
  void report(loadList);
}

function changePage(offset) {
  page.value += offset;
  void report(loadList);
}

async function mutate(fn, message) {
  if (busy.value) return;
  busy.value = true;
  error.value = '';
  feedback.value = '';
  try {
    await fn();
    feedback.value = message;
  } catch (failure) {
    error.value = failure.message;
  } finally {
    busy.value = false;
  }
}

function saveRules() {
  return mutate(async () => {
    await api.put('/full/rules', ruleDraft);
    await loadRules();
  }, 'Regras salvas.');
}

async function toggleCreate() {
  if (creating.value) { creating.value = false; return; }
  labels.value = null;
  creating.value = true;
  await report(async () => { stock.value = await api.get('/full/stock'); });
}

function encodeFile(file) {
  if (!file || file.size > 2 * 1024 * 1024) throw new Error('Envie cada arquivo com até 2 MB.');
  return new Promise((resolve, reject) => {
    const reader = new FileReader();
    reader.onerror = () => reject(new Error('Não foi possível ler o arquivo.'));
    reader.onload = () => resolve({ name: file.name, data: String(reader.result).split(',')[1] });
    reader.readAsDataURL(file);
  });
}

function createRequest() {
  return mutate(async () => {
    requestId ||= crypto.randomUUID();
    const id = requestId;
    await api.post('/full', { id, scheduledDate: scheduledDate.value, items: items.value, labels: await encodeFile(labels.value) });
    requestId = null;
    scheduledDate.value = '';
    creating.value = false;
    for (const key of Object.keys(quantities)) delete quantities[key];
    await Promise.all([loadList(), openDetail(id)]);
  }, 'Agendamento confirmado e estoque reservado.');
}

async function openDetail(id, focus = true) {
  const request = ++detailRequest;
  await report(async () => {
    const data = await api.get('/full/' + id);
    if (request !== detailRequest) return;
    detail.value = data;
    volumes.value = data.volumes || '';
    photos.value = [];
    for (const kind of documentKinds) delete documents[kind];
    code.value = '';
    note.value = '';
    exceptionAction.value = '';
    newDate.value = data.scheduled_date;
    await router.replace({ query: { id } });
    if (focus) {
      await nextTick();
      detailsPanel.value?.focus();
      detailsPanel.value?.scrollIntoView({ block: 'nearest' });
    }
  });
}

function closeDetail() {
  detailRequest++;
  detail.value = null;
  void router.replace({ query: {} });
}

async function openAlert(alert) {
  await openDetail(alert.request_id);
  await report(async () => {
    if (!alert.read_at) {
      await api.patch('/full/notifications/' + alert.event_id);
      window.dispatchEvent(new Event('full-notification-read'));
    }
    await loadAlerts();
  });
}

function performAction() {
  return submitAction(action.value, async () => {
    if (action.value === 'prepared') {
      if (photos.value.length > 3) throw new Error('Envie até três fotos.');
      return { volumes: volumes.value, photos: await Promise.all(photos.value.map(encodeFile)) };
    }
    if (action.value === 'documents') {
      const files = await Promise.all(documentKinds.map(async (kind) => [kind, await encodeFile(documents[kind])]));
      return { documents: Object.fromEntries(files) };
    }
    return action.value === 'code' ? { code: code.value } : {};
  });
}

function submitAction(actionName, payload) {
  return mutate(async () => {
    const id = detail.value.id;
    const extra = typeof payload === 'function' ? await payload() : payload;
    await api.patch('/full/' + id, { ...extra, action: actionName });
    if (detail.value?.id === id) await openDetail(id, false);
    await Promise.all([loadList(), loadAlerts()]);
  }, 'Agendamento atualizado.');
}

async function download(file) {
  await report(async () => {
    const data = await api.get(`/full/${detail.value.id}/files/${file.id}`, { responseType: 'blob' });
    const url = URL.createObjectURL(data);
    const link = document.createElement('a');
    link.href = url;
    link.download = file.filename;
    link.click();
    setTimeout(() => URL.revokeObjectURL(url), 1000);
  });
}

let poll;
onMounted(() => {
  void report(async () => {
    await Promise.all([loadRules(), loadList(), loadAlerts()]);
    if (typeof route.query.id === 'string') await openDetail(route.query.id, false);
  });
  poll = setInterval(() => void report(async () => {
    if (document.visibilityState !== 'visible') return;
    await loadAlerts();
    const rulesData = await api.get('/full/rules');
    today.value = rulesData.today;
  }), 30000);
});
onUnmounted(() => clearInterval(poll));
</script>

<style scoped>
.full-shell { display: flex; min-height: 100vh; background: #f4f7fb; color: #0f172a; }
.full-workspace { display: flex; flex: 1; flex-direction: column; min-width: 0; }
.full-main { display: grid; align-content: start; gap: 18px; width: 100%; max-width: 1560px; margin: 0 auto; padding: clamp(14px, 2.5vw, 32px); box-sizing: border-box; }
.full-heading, .actions { display: flex; align-items: center; justify-content: space-between; flex-wrap: wrap; gap: 10px; }
.full-heading p, .muted, small { color: #475569; }
h1, h2, p, ul, ol { margin: 0; }
h1 { font-size: clamp(1.45rem, 2.5vw, 2rem); }
h2 { font-size: 1.12rem; }
.full-grid { display: grid; gap: 18px; align-items: start; min-width: 0; }
.full-grid.has-detail { grid-template-columns: repeat(2, minmax(0, 1fr)); }
.panel { min-width: 0; padding: clamp(14px, 2vw, 22px); background: white; border: 1px solid #dbe5f1; border-radius: 14px; }
.flow { display: grid; gap: 14px; }
.fields { display: flex; flex-wrap: wrap; gap: 10px; align-items: end; }
.fields label { flex: 1 1 130px; min-width: 0; }
label { display: grid; gap: 5px; font-size: .89rem; font-weight: 600; }
label.check { display: flex; align-items: center; gap: 7px; min-height: 38px; }
input, button, select { font: inherit; }
input, select, button { box-sizing: border-box; min-width: 0; min-height: 38px; border: 1px solid #c9d7e7; border-radius: 8px; background: #fff; color: inherit; padding: 7px 10px; }
input[type="file"] { width: 100%; }
input[type="checkbox"] { min-height: auto; }
button { cursor: pointer; font-weight: 650; }
button:disabled { cursor: not-allowed; opacity: .54; }
button:not(:disabled):hover { border-color: #2563a8; }
.primary { justify-self: start; background: #175d9e; border-color: #175d9e; color: white; }
.table-scroll { overflow: auto; max-height: 360px; }
table { width: 100%; text-align: left; border-collapse: collapse; }
td, th { border-bottom: 1px solid #e2e8f0; padding: 9px; }
th { background: #f3f7fc; font-size: .86rem; }
td input { width: 100%; max-width: 110px; }
small { display: block; margin-top: 3px; overflow-wrap: anywhere; font-size: .8rem; }
.stack { list-style: none; padding: 0; display: grid; gap: 6px; }
.request-row, .alert-row { width: 100%; display: flex; justify-content: space-between; align-items: center; gap: 8px; text-align: left; }
.request-row[aria-current], .unread { background: #edf6ff; border-color: #8eb3d9; }
.request-row > :last-child { text-align: right; }
.status { display: inline-block; background: #eef5ff; color: #234f81; border-radius: 10px; padding: 4px 8px; font-size: .8rem; font-weight: 650; }
.status[data-status="dispatched"], .feedback { background: #e5f5ec; color: #165236; }
.status[data-status="issue"], .status[data-status="cancelled"], .error { color: #8a2822; background: #fff0ed; }
.error, .feedback { padding: 10px; border-radius: 8px; }
.operation, .fold { border-top: 1px solid #e2e8f0; padding-top: 12px; }
summary { cursor: pointer; font-weight: 650; margin-bottom: 8px; }
.timeline { display: grid; gap: 10px; padding-left: 22px; }
.timeline p { overflow-wrap: anywhere; }
@media (max-width: 1080px) {
  .full-grid.has-detail { grid-template-columns: minmax(0, 1fr); }
}
</style>
