<template>
  <v-app id="inspire">
    <migration-banner />
    <v-main> <router-view /> </v-main>
  </v-app>
</template>

<script lang="ts" setup>
import MigrationBanner from '@/components/MigrationBanner.vue'
</script>
