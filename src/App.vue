<template>
  <ion-app>
    <ion-router-outlet />
  </ion-app>
</template>

<script setup lang="ts">
import { IonApp, IonRouterOutlet } from '@ionic/vue';
</script>

<style>
:root {
  --walinur-primary: #0d9488;
  --walinur-primary-dark: #0f766e;
  --walinur-bg: #f8fafc;
  --walinur-text: #1e293b;
  --walinur-text-dark: #0f172a;
  --walinur-text-light: #64748b;
  --walinur-text-lighter: #94a3b8;
  --walinur-text-lightest: #e2e8f0;
  --walinur-text-darkest: #1e293b;
  --walinur-text-darker: #334155;
  --walinur-text-darkest: #1e293b;
}
</style>