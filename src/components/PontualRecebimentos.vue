<template>
  <div class="recebimentos">
    <div v-if="item.receipts?.length" class="resumo">
      <span>Recebido <strong>{{ formatarMoeda(item.received_amount) }}</strong></span>
      <span>Saldo <strong>{{ formatarMoeda(saldo) }}</strong></span>
      <details>
        <summary><ManagementIcon name="history" /> Histórico</summary>
        <ul>
          <li v-for="receipt in item.receipts" :key="receipt.id">
            {{ formatarData(receipt.received_on) }} · {{ formatarMoeda(receipt.amount) }} ·
            saldo {{ formatarMoeda(receipt.balance_after) }}
          </li>
        </ul>
      </details>
    </div>
    <button v-if="permitido && saldo > 0" class="action" type="button" :disabled="disabled" @click="open">
      <ManagementIcon name="wallet" /> Registrar pagamento
    </button>
    <Teleport to="body">
      <dialog ref="modal" class="receipt-dialog" aria-label="Registrar pagamento" @cancel.prevent="close">
        <form v-if="draft" @submit.prevent="save">
          <header>
            <span class="receipt-icon"><ManagementIcon name="wallet" /></span>
            <div><h2>Registrar pagamento</h2><p>{{ cliente }}</p></div>
          </header>
          <dl>
            <div><dt>Serviço</dt><dd>{{ item.description }}</dd></div>
            <div><dt>Realização</dt><dd>{{ dataRealizacao ? formatarData(dataRealizacao) : 'Não informada' }}</dd></div>
            <div><dt>Valor do serviço</dt><dd>{{ formatarMoeda(item.total_price) }}</dd></div>
            <div><dt>Saldo atual</dt><dd>{{ formatarMoeda(saldo) }}</dd></div>
          </dl>
          <div class="campos">
            <label>Data do recebimento<input v-model="draft.received_on" type="date" :max="hoje" required :disabled="saving"></label>
            <label>Valor recebido (R$)<input v-model="draft.amount" type="number" min="0.01" :max="saldo" step="0.01" required :disabled="saving"></label>
          </div>
          <p class="saldo-previsto">Saldo após o recebimento <strong>{{ formatarMoeda(saldoPrevisto) }}</strong></p>
          <p v-if="error" class="receipt-error" role="alert">{{ error }}</p>
          <footer>
            <button class="action" type="button" :disabled="saving" @click="close"><ManagementIcon name="close" /> Cancelar</button>
            <button class="action primary" type="submit" :disabled="saving"><ManagementIcon name="check" /> {{ saving ? 'Registrando…' : 'Confirmar pagamento' }}</button>
          </footer>
        </form>
      </dialog>
    </Teleport>
  </div>
</template>

<script setup>
/* global defineProps, defineEmits */
import { computed, nextTick, ref } from 'vue';
import ManagementIcon from '@/components/ManagementIcon.vue';
import { useApi } from '@/composables/useApi';
import { dataDeHoje, formatarData, formatarMoeda, isoDeData, paraCentavos } from '@/utils/cobrancaUi';

const props = defineProps({
  item: { type: Object, required: true },
  cliente: { type: String, required: true },
  permitido: Boolean,
  disabled: Boolean,
});
const emit = defineEmits(['registrado']);
const api = useApi();
const hoje = dataDeHoje();
const modal = ref(null);
const draft = ref(null);
const error = ref('');
const saving = ref(false);
const saldo = computed(() => Number(props.item.balance_due ?? props.item.total_price));
const dataRealizacao = computed(() => isoDeData(props.item.service_date || props.item.entry_date));
const saldoPrevisto = computed(() => Math.max(0, paraCentavos(saldo.value) - paraCentavos(draft.value?.amount)) / 100);

async function open() {
  if (!draft.value) draft.value = { request_id: window.crypto.randomUUID(), received_on: hoje, amount: '' };
  error.value = '';
  await nextTick();
  modal.value.showModal();
}

function close() {
  if (!saving.value) modal.value.close();
}

async function save() {
  if (saving.value) return;
  saving.value = true;
  error.value = '';
  try {
    await api.post(`/billing/manual-item/${props.item.id}/receipts`, { ...draft.value });
    draft.value = null;
    modal.value.close();
    emit('registrado');
  } catch (failure) {
    error.value = failure.message;
  } finally {
    saving.value = false;
  }
}
</script>

<style scoped>
.recebimentos, .resumo { display: flex; align-items: center; gap: .5rem 1rem; flex-wrap: wrap; }
.resumo { color: #475569; font-size: .77rem; }
.resumo summary { cursor: pointer; color: #5b39bc; font-weight: 650; }
.resumo summary svg { display: inline-block; width: 14px; height: 14px; vertical-align: -3px; }
.resumo ul { margin: .35rem 0; padding-left: 1rem; }
.resumo li { padding: .2rem 0; }
.action { display: inline-flex; align-items: center; justify-content: center; gap: .4rem; min-height: 34px; padding: .4rem .7rem; border: 1px solid #ddd7ed; border-radius: 8px; background: #fff; color: #5b39bc; font: inherit; font-size: .8rem; font-weight: 680; cursor: pointer; }
.action:hover { background: #f5f1ff; }
.action svg { width: 16px; height: 16px; }
:where(button, summary, input):focus-visible { outline: 2px solid #6944ce; outline-offset: 2px; }
.primary { background: #6944ce; color: #fff; border-color: #6944ce; }
.primary:hover { background: #5636ac; }
.action:disabled { opacity: .6; cursor: wait; }
.receipt-dialog { width: min(510px, calc(100vw - 2rem)); max-height: calc(100dvh - 2rem); margin: auto; box-sizing: border-box; padding: 1.25rem; border: 1px solid #e2e8f0; border-radius: 16px; color: #172036; background: #fff; box-shadow: 0 20px 70px #11182740; }
.receipt-dialog::backdrop { background: #11182779; }
.receipt-dialog header { display: flex; gap: .75rem; align-items: center; }
.receipt-icon { display: grid; place-items: center; width: 40px; height: 40px; border-radius: 10px; background: #f0ebff; color: #5b39bc; }
.receipt-dialog h2 { font-size: 1.125rem; margin: 0; }
.receipt-dialog header p { margin: .15rem 0 0; color: #475569; }
.receipt-dialog dl, .campos { display: grid; grid-template-columns: repeat(auto-fit, minmax(min(10rem, 100%), 1fr)); gap: .65rem; }
.receipt-dialog dl { margin: 1rem 0; background: #f8fafc; padding: .8rem; border-radius: 10px; }
.receipt-dialog dt { color: #475569; font-size: .77rem; }
.receipt-dialog dd { margin: .2rem 0 0; font-weight: 660; overflow-wrap: anywhere; }
.campos label { display: grid; gap: .25rem; font-size: .84rem; }
.campos input { min-width: 0; min-height: 38px; padding: 0 .6rem; border-radius: 8px; border: 1px solid #cbd5e1; font: inherit; color: inherit; }
.saldo-previsto { display: flex; justify-content: space-between; gap: .5rem; margin: .85rem 0; font-size: .85rem; }
.receipt-error { color: #b91c1c; font-size: .82rem; }
.receipt-dialog footer { display: flex; flex-wrap: wrap; justify-content: flex-end; gap: .5rem; }
</style>
