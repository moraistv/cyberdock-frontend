<template>
  <section class="management-panel">
    <header><span class="chart-icon"><ManagementIcon :name="type === 'donut' ? 'donut' : type === 'ranking' ? 'rank' : 'bars'" /></span><div><h2>{{ title }}</h2><p v-if="subtitle">{{ subtitle }}</p></div></header>
    <p v-if="!rows.length" class="management-empty"><ManagementIcon name="bars" /> {{ empty }}</p>
    <ul v-else-if="type === 'ranking'" class="rank">
      <li v-for="(item, index) in rows" :key="index">
        <span :title="item.nome">{{ item.nome }}</span>
        <span class="track" aria-hidden="true"><i :style="{ width: width(item.valor), background: color }"></i></span>
        <strong>{{ format(item.valor) }}</strong>
      </li>
    </ul>
    <VueApexCharts v-else :type="type === 'donut' ? 'donut' : 'bar'" :height="height" :options="options" :series="series" />
  </section>
</template>

<script setup>
import { computed } from 'vue';
import ManagementIcon from './ManagementIcon.vue';
import VueApexCharts from 'vue3-apexcharts';

/* global defineProps */
const props = defineProps({
  title: String,
  subtitle: String,
  type: String,
  rows: { type: Array, default: () => [] },
  money: Boolean,
  compare: Boolean,
  color: { type: String, default: '#6950db' },
  height: { type: Number, default: 260 },
  empty: { type: String, default: 'Sem registros neste recorte.' },
});
const palette = ['#6950db', '#0da9bc', '#2c65dd', '#10a87d', '#eea52f', '#e36b4a', '#7783a0'];
const format = (value) => value == null ? '—' : new Intl.NumberFormat('pt-BR', props.money
  ? { style: 'currency', currency: 'BRL' } : { maximumFractionDigits: 1 }).format(value);
const max = computed(() => Math.max(1, ...props.rows.map(({ valor }) => Number(valor) || 0)));
const width = (value) => Math.max(0, value) / max.value * 100 + '%';
const series = computed(() => props.type === 'donut' ? props.rows.map(({ valor }) => Number(valor)) :
  [
    { name: props.compare ? 'Faturamento' : props.title, data: props.rows.map(({ nome, valor }, index) => ({ x: nome, y: valor,
      ...(props.compare && index === props.rows.length - 1 ? { fillColor: '#2c65dd' } : {}),
    })), type: 'bar' },
    ...(props.compare ? [{ name: 'Orçado', data: props.rows.map(({ nome, orcado }) => ({ x: nome, y: orcado })), type: 'line' }] : []),
  ]);
const options = computed(() => ({
  chart: { toolbar: { show: false }, zoom: { enabled: false }, animations: { enabled: false }, fontFamily: 'inherit' },
  colors: props.type === 'donut' ? palette : [props.color, '#e38825'],
  labels: props.rows.map(({ nome }) => nome),
  xaxis: { labels: { rotate: -35, hideOverlappingLabels: true, style: { colors: '#627084' } }, axisBorder: { show: false } },
  yaxis: { labels: { formatter: (value) => new Intl.NumberFormat('pt-BR', { notation: 'compact', maximumFractionDigits: 1 }).format(value) } },
  grid: { borderColor: '#edf0f5' },
  legend: { position: 'bottom', fontSize: '12px', formatter: (name, { seriesIndex }) => {
    if (props.type !== 'donut') return name;
    const total = props.rows.reduce((sum, { valor }) => sum + Number(valor), 0);
    return total ? name + ' ' + Math.round(props.rows[seriesIndex].valor / total * 100) + '%' : name;
  } },
  plotOptions: {
    bar: { borderRadius: 4, columnWidth: '48%' },
    pie: { donut: { size: '67%', labels: { show: true, value: { formatter: format },
      total: { show: true, label: 'Total', formatter: () => format(props.rows.reduce((sum, { valor }) => sum + Number(valor), 0)) } } } },
  },
  stroke: { width: props.type === 'donut' ? 2 : [0, 2], dashArray: props.compare ? [0, 5] : 0 },
  dataLabels: { enabled: false },
  tooltip: { y: { formatter: format } },
}));
</script>

<style scoped>
.management-panel { min-width: 0; border: 1px solid #e4e8f0; border-radius: 16px; padding: 18px; background: #fff; box-shadow: 0 2px 4px #17294506; }
header { display: flex; align-items: center; gap: 10px; margin-bottom: 14px; }
.chart-icon { display: grid; place-items: center; width: 34px; height: 34px; flex: none; color: #5e41cc; background: #f0ebff; border-radius: 10px; }
.chart-icon svg { width: 18px; height: 18px; }
h2 { margin: 0; font-size: 15px; font-weight: 700; }
header p { margin: 3px 0 0; font-size: 12px; font-weight: 500; color: #627084; }
.management-empty { display: grid; justify-items: center; gap: 8px; margin: 0; padding: 24px 8px; color: #627084; font-size: 13px; text-align: center; background: #f6f7fb; border: 1px dashed #e0e4ef; border-radius: 10px; }
.rank { margin: 0; padding: 0; list-style: none; display: grid; gap: 12px; }
.rank li { display: grid; grid-template-columns: minmax(84px, 1fr) minmax(44px, 2fr) max-content; align-items: center; gap: 8px; font-size: 12px; }
.rank li > span:first-child { overflow-wrap: anywhere; }
.track { background: #eef1f6; border-radius: 6px; height: 11px; overflow: hidden; }
.track i { display: block; height: 100%; border-radius: inherit; }
</style>
