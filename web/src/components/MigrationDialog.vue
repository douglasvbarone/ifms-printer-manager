<template>
  <v-dialog v-model="open" max-width="520">
    <v-card>
      <v-card-title class="d-flex align-center text-h6 pt-4 px-5">
        <v-icon icon="mdi-alert" color="warning" class="mr-2" />
        Aviso de migração
      </v-card-title>

      <v-card-text class="px-5 pt-2 text-body-1">
        Este sistema está sendo migrado para
        <a
          href="https://ti.pp.ifms.edu.br/printers"
          target="_blank"
          rel="noopener noreferrer"
          class="font-weight-bold text-primary"
          >https://ti.pp.ifms.edu.br/printers</a
        >
        e será desativado em breve.
      </v-card-text>

      <v-card-actions class="px-5 pb-4">
        <v-spacer />
        <v-btn variant="text" @click="open = false">Fechar</v-btn>
        <v-btn
          color="primary"
          variant="flat"
          href="https://ti.pp.ifms.edu.br/printers"
          target="_blank"
          rel="noopener noreferrer"
          append-icon="mdi-open-in-new"
        >
          Acessar novo sistema
        </v-btn>
      </v-card-actions>
    </v-card>
  </v-dialog>
</template>

<script lang="ts" setup>
import { ref } from 'vue'

const open = ref(true)
</script>
