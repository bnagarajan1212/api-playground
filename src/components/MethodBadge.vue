<template>
  <span class="badge" :class="method.toLowerCase()">{{ method }}</span>
</template>

<script setup>
defineProps({ method: String })
</script>

<style scoped>
.badge {
  font-family: var(--mono);
  font-size: 11px;
  font-weight: 600;
  padding: 2px 7px;
  border-radius: 4px;
  letter-spacing: 0.04em;
}
.get    { background: var(--blue-dim);   color: var(--blue);   border: 1px solid rgba(96,165,250,0.2); }
.post   { background: var(--green-dim);  color: var(--green);  border: 1px solid rgba(74,222,128,0.2); }
.put    { background: var(--yellow-dim); color: var(--yellow); border: 1px solid rgba(250,204,21,0.2); }
.patch  { background: var(--yellow-dim); color: var(--orange); border: 1px solid rgba(251,146,60,0.2); }
.delete { background: var(--red-dim);    color: var(--red);    border: 1px solid rgba(248,113,113,0.2); }
</style>
