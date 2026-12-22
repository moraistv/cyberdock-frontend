<template>
  <svg viewBox="0 0 24 24" width="20" height="20" fill="none" stroke="currentColor" stroke-width="1.7" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
    <path :d="paths[name] || paths.pulse" />
  </svg>
</template>

<script setup>
/* global defineProps */
defineProps({ name: String });

const paths = {
  overview: 'M4 4h6v6H4zM14 4h6v6h-6zM4 14h6v6H4zM14 14h6v6h-6z',
  wallet: 'M20 8V6a2 2 0 0 0-2-2H5a2 2 0 0 0-2 2v12a2 2 0 0 0 2 2h13a2 2 0 0 0 2-2v-2M3 8h17a1 1 0 0 1 1 1v6a1 1 0 0 1-1 1h-5a4 4 0 0 1 0-8m.5 4h.01',
  truck: 'M3 5h12v12H3zM15 9h4l3 4v4h-7M6 17a2 2 0 1 0 4 0m7 0a2 2 0 1 0 4 0',
  users: 'M15 21v-2a4 4 0 0 0-4-4H7a4 4 0 0 0-4 4v2m10-13a4 4 0 1 1-8 0 4 4 0 0 1 8 0m8 13v-2a4 4 0 0 0-3-3.87M16 4.13a4 4 0 0 1 0 7.74',
  package: 'm3 7 9-4 9 4v10l-9 4-9-4zM3 7l9 4 9-4m-9 4v10M7.5 5l9 4',
  storage: 'M3 21V8l9-5 9 5v13H3m4 0V11h10v10M7 15h10M7 18h10',
  clock: 'M22 12a10 10 0 1 1-20 0 10 10 0 0 1 20 0M12 6v6l4 2',
  pulse: 'M3 12h4l3-7 4 14 3-7h4',
  target: 'M22 12a10 10 0 1 1-20 0 10 10 0 0 1 20 0m-4 0a6 6 0 1 1-12 0 6 6 0 0 1 12 0m-4 0a2 2 0 1 1-4 0 2 2 0 0 1 4 0',
  expense: 'M5 3h14v18l-3-2-4 2-4-2-3 2zM8 7h8M8 11h8m-8 4h4',
  bars: 'M3 3v18h18M7 17v-4m5 4V9m5 8V5',
  donut: 'M11 3a9 9 0 1 0 10 10H11zM14 3v7h7a8 8 0 0 0-7-7',
  rank: 'M3 6h17M3 12h12M3 18h7',
  trend: 'm3 17 6-6 4 4 8-9m-6 0h6v6',
  flow: 'M3 8h17m-4-4 4 4-4 4m5 4H4m4-4-4 4 4 4',
  percent: 'm5 19 14-14M8 7a2 2 0 1 1-4 0 2 2 0 0 1 4 0m12 10a2 2 0 1 1-4 0 2 2 0 0 1 4 0',
  alert: 'M10.3 4.7a2 2 0 0 1 3.4 0l7.8 13.2A2 2 0 0 1 19.8 21H4.2a2 2 0 0 1-1.7-3.1zM12 9v4m0 4h.01',
  calendar: 'M4 5h16v15H4zM4 9h16M8 3v4m8-4v4M8 13h3m2 3h3',
  refresh: 'M21 4v6h-6M21 10a9 9 0 1 0-.9 7',
  plus: 'M12 5v14M5 12h14',
  settings: 'M4 6h16M4 12h16M4 18h16M8 4v4m8 2v4M9 16v4',
  arrow: 'M4 12h16m-6-6 6 6-6 6',
  back: 'M20 12H4m6-6-6 6 6 6',
  close: 'm6 6 12 12M18 6 6 18',
  search: 'M21 21l-4.3-4.3M19 11a8 8 0 1 1-16 0 8 8 0 0 1 16 0Z',
  edit: 'm13.5 6.5 4 4M4 20l4.5-.9 11-11a2.8 2.8 0 0 0-4-4l-11 11L4 20Z',
  check: 'm5 12 4 4L19 6',
  checkCircle: 'M22 12a10 10 0 1 1-20 0 10 10 0 0 1 20 0Zm-15 0 3 3 7-7',
  block: 'M22 12a10 10 0 1 1-20 0 10 10 0 0 1 20 0ZM5 5l14 14',
  history: 'M3 4v6h6M3.5 10A9 9 0 1 1 5 17m7-10v5l3 2',
  folder: 'M3 6h6l2 2h10v11H3z',
  tree: 'M4 4v12h8M4 9h8m0-3h7v6h-7zM12 14h7v6h-7z',
  card: 'M3 5h18v14H3zM3 10h18M6 15h4',
  bank: 'm3 8 9-5 9 5H3Zm2 3v6m5-6v6m4-6v6m5-6v6M3 21h18',
};
</script>
