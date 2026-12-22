<template>
  <section class="registry">
    <header class="registry-header">
      <span class="registry-icon"><ManagementIcon name="settings" /></span>
      <div><h2>Cadastros financeiros</h2><p>Organize a classificação das despesas e as opções usadas nas baixas.</p></div>
    </header>
    <nav aria-label="Tipos de cadastro">
      <button v-for="group in groups" :key="group.tipo" type="button" :aria-pressed="tipo === group.tipo"
        :disabled="saving" @click="select(group.tipo)">
        <ManagementIcon :name="group.icon" /> {{ group.label }}
      </button>
    </nav>
    <div class="registry-body">
      <div class="registry-search">
        <label class="registry-search-field">
          <ManagementIcon name="search" />
          <input v-model.trim="busca" type="search" placeholder="Buscar por nome" aria-label="Buscar cadastro">
        </label>
        <button class="registry-button primary" type="button" :disabled="saving" @click="edit()">
          <ManagementIcon name="plus" /> Adicionar
        </button>
      </div>
      <form v-if="draft" class="registry-form" @submit.prevent="save">
        <label v-if="tipo === 'subcategoria' && !draft.id">Categoria
          <select v-model="draft.categoria_id" required :disabled="saving">
            <option :value="null" disabled>Selecione</option>
            <option v-for="item in categories" :key="item.id" :value="item.id">{{ item.nome }}</option>
          </select>
        </label>
        <label>Nome<input v-model.trim="draft.nome" maxlength="80" required :disabled="saving"></label>
        <div class="registry-actions">
          <button class="registry-button" type="button" :disabled="saving" @click="draft = null"><ManagementIcon name="close" /> Cancelar</button>
          <button class="registry-button primary" type="submit" :disabled="saving"><ManagementIcon name="check" /> {{ saving ? 'Salvando…' : 'Salvar' }}</button>
        </div>
      </form>
      <p v-if="error" class="registry-error" role="alert">{{ error }}</p>
      <ul v-if="filtered.length" class="registry-list">
        <li v-for="item in filtered" :key="item.id">
          <div><strong>{{ item.nome }}</strong><small v-if="item.categoria_id">{{ parentName(item.categoria_id) }}</small></div>
          <span class="registry-state" :data-active="item.ativo">{{ item.ativo ? 'Ativo' : 'Inativo' }}</span>
          <div class="registry-actions">
            <button class="registry-button" type="button" :disabled="saving" @click="edit(item)"><ManagementIcon name="edit" /> Editar</button>
            <button class="registry-button" :class="item.ativo ? 'muted' : 'positive'" type="button" :disabled="saving"
              @click="persist({ ...item, ativo: !item.ativo })">
              <ManagementIcon :name="item.ativo ? 'block' : 'checkCircle'" /> {{ item.ativo ? 'Inativar' : 'Ativar' }}
            </button>
          </div>
        </li>
      </ul>
      <p v-else class="registry-empty">{{ busca ? 'Nenhum cadastro encontrado.' : 'Nenhum cadastro neste grupo.' }}</p>
    </div>
  </section>
</template>

<script setup>
/* global defineProps, defineEmits */
import { computed, ref } from 'vue';
import ManagementIcon from './ManagementIcon.vue';
import { useApi } from '../composables/useApi';

const props = defineProps({ items: { type: Array, required: true } });
const emit = defineEmits(['alterado']);
const api = useApi();
const groups = [
  { tipo: 'categoria', label: 'Categorias', icon: 'folder' },
  { tipo: 'subcategoria', label: 'Subcategorias', icon: 'tree' },
  { tipo: 'forma', label: 'Formas de pagamento', icon: 'card' },
  { tipo: 'banco', label: 'Bancos e contas', icon: 'bank' },
];
const tipo = ref('categoria');
const busca = ref('');
const draft = ref(null);
const saving = ref(false);
const error = ref('');
const categories = computed(() => props.items.filter((item) => item.tipo === 'categoria' && item.ativo));
const filtered = computed(() => props.items.filter((item) =>
  item.tipo === tipo.value && item.nome.toLocaleLowerCase('pt-BR').includes(busca.value.toLocaleLowerCase('pt-BR'))));
const parentName = (id) => props.items.find((item) => item.id === id)?.nome;

function select(value) {
  tipo.value = value;
  busca.value = '';
  draft.value = null;
  error.value = '';
}

function edit(item = null) {
  error.value = '';
  if (!item && tipo.value === 'subcategoria' && !categories.value.length) {
    error.value = 'Cadastre uma categoria ativa antes de adicionar a subcategoria.';
    return;
  }
  draft.value = item ? { ...item } : { tipo: tipo.value, nome: '', categoria_id: null };
}

async function persist(item) {
  if (saving.value) return;
  saving.value = true;
  error.value = '';
  try {
    const saved = item.id ? await api.patch(`/management/cadastros/${item.id}`, item)
      : await api.post('/management/cadastros', item);
    emit('alterado', saved);
    if (!item.id || draft.value?.id === item.id) draft.value = null;
  } catch (failure) {
    error.value = failure.message;
  } finally {
    saving.value = false;
  }
}

const save = () => persist(draft.value);
</script>

<style scoped>
.registry { background: #fff; border: 1px solid #e3e6ee; border-radius: 14px; overflow: hidden; }
.registry-header { display: flex; gap: .8rem; align-items: center; padding: 1.15rem 1.25rem; }
.registry-icon { display: grid; place-items: center; background: #eee9ff; color: #603ac0; width: 40px; height: 40px; border-radius: 11px; }
h2 { margin: 0; font-size: 1.1rem; }
p { margin: .2rem 0 0; color: #566276; font-size: .85rem; }
nav { display: flex; flex-wrap: wrap; gap: .35rem; padding: 0 1.25rem .8rem; border-bottom: 1px solid #e9ecf3; }
nav button, .registry-button { display: inline-flex; justify-content: center; align-items: center; gap: .35rem; padding: .45rem .65rem; min-height: 36px; border: 1px solid #dfe3ec; border-radius: 8px; background: #fff; color: #304058; font: inherit; font-size: .82rem; font-weight: 650; cursor: pointer; }
nav button svg, .registry-button svg { width: 16px; height: 16px; flex: none; }
nav button[aria-pressed="true"] { background: #f0ebff; border-color: #dbcef9; color: #5732af; }
.primary { background: #6841c6; color: #fff; border-color: #6841c6; }
.registry-button:not(.primary):hover, nav button:hover { background: #f6f3fc; border-color: #cbbbec; }
.registry-button.muted { color: #596579; }
.registry-button.positive { color: #14654f; }
:where(button, input, select):focus-visible { outline: 2px solid #6944ce; outline-offset: 2px; }
button:disabled { opacity: .58; cursor: wait; }
.registry-body { padding: .8rem 1.25rem 1.15rem; }
.registry-search, .registry-actions, .registry-form { display: flex; flex-wrap: wrap; align-items: center; gap: .5rem; }
.registry-search { justify-content: space-between; }
.registry-search input, .registry-form input, .registry-form select { box-sizing: border-box; min-height: 36px; border: 1px solid #cfd6e1; border-radius: 8px; background: #fff; padding: .35rem .65rem; color: #26364b; font: inherit; font-size: .85rem; }
.registry-search-field { position: relative; flex: 1 1 13rem; width: auto; max-width: 25rem; }
.registry-search-field svg { position: absolute; inset: 50% auto auto .7rem; transform: translateY(-50%); width: 16px; height: 16px; color: #657188; pointer-events: none; }
.registry-search .registry-search-field input { width: 100%; padding-inline-start: 2.15rem; }
.registry-form { margin-top: .75rem; align-items: end; padding: .7rem; background: #f7f8fc; border-radius: 9px; }
.registry-form label { display: grid; gap: .2rem; flex: 1 1 120px; min-width: 0; color: #34445b; font-size: .8rem; }
.registry-list { margin: .6rem 0 0; padding: 0; list-style: none; }
.registry-list li { display: grid; grid-template-columns: minmax(100px, 1fr) auto auto; align-items: center; gap: .6rem; padding: .65rem 0; border-bottom: 1px solid #edf0f5; font-size: .88rem; overflow-wrap: anywhere; }
.registry-list small { display: block; color: #566276; margin-top: .15rem; }
.registry-state { background: #eef1f5; color: #475569; border-radius: 999px; padding: .2rem .5rem; font-size: .75rem; }
.registry-state[data-active="true"] { background: #e3f7ef; color: #12674e; }
.registry-empty, .registry-error { margin-top: .9rem; }
.registry-error { color: #ab2336; }
@media(max-width: 525px) { .registry-list li { grid-template-columns: minmax(100px,1fr) auto; } .registry-list .registry-actions { grid-column: 1 / -1; } }
</style>
