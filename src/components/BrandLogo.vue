<template>
  <span class="brand-logo" v-html="logoSvg"></span>
</template>

<script setup>
import logoSvg from './theraspace-logo.svg?raw'
</script>

<style scoped>
.brand-logo {
  --logo-accent: #66adad;
  --logo-secondary: #a7a2cc;
  display: block;
  width: 100%;
  color: inherit;
}

.brand-logo :deep(svg) {
  display: block;
  width: 100%;
  height: auto;
}

.brand-logo :deep(path) {
  fill: currentColor;
}

.brand-logo :deep(path[fill="#66adad"]),
.brand-logo :deep(path[fill="#65abac"]) {
  fill: var(--logo-accent);
}

.brand-logo :deep(path[fill="#a7a2cc"]) {
  fill: var(--logo-secondary);
}

:global(.theme-pink) .brand-logo,
:global(.theme-red) .brand-logo {
  --logo-accent: var(--primary);
  --logo-secondary: var(--muted);
}

:global(.theme-dark) .brand-logo {
  --logo-accent: #80cbcb;
  --logo-secondary: #bfb9e8;
}
</style>
