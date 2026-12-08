<template>
  <v-app-bar
    color="warning"
    :elevation="0"
    :height="xs ? 72 : smAndDown ? 56 : 44"
    order="-1"
  >
    <div class="migration-banner-content px-4 text-body-2 font-weight-medium">
      <v-icon icon="mdi-alert" size="small" class="mr-2 flex-shrink-0" />
      <span>
        Este sistema está sendo migrado para
        <a
          href="https://ti.pp.ifms.edu.br/printers"
          target="_blank"
          rel="noopener noreferrer"
          class="migration-banner-link"
          >https://ti.pp.ifms.edu.br/printers</a
        >
        e será desativado em breve.
      </span>
    </div>
  </v-app-bar>
</template>

<script lang="ts" setup>
import { useDisplay } from 'vuetify'

const { xs, smAndDown } = useDisplay()
</script>

<style scoped>
.migration-banner-content {
  width: 100%;
  display: flex;
  align-items: center;
  justify-content: center;
  text-align: center;
  line-height: 1.3;
}

.migration-banner-link {
  color: inherit;
  font-weight: 700;
  text-decoration: underline;
}
</style>
