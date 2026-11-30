<template>
  <div class="guide-links">
    <v-btn
      v-for="link in links"
      :key="link.icon"
      variant="outlined"
      :prepend-icon="link.icon"
      :href="link.url"
      @click.prevent="BrowserService.OpenURL(link.url)"
    >
      {{ link.label }}
    </v-btn>
  </div>
</template>

<script setup lang="ts">
import { computed } from 'vue'
import * as BrowserService from '~~bindings/github.com/smegg99/s99wails/v2/services/browser/service.js'
import { documentURL, type DocumentLocale } from '~/utils/documents'

const { language } = defineProps<{ language: DocumentLocale }>()
const { t } = useI18n()
const links = computed(() => [
  { icon: 'mdi-open-in-new', label: t('common.about.onlineVersion'), url: documentURL('guide', language) },
  { icon: 'mdi-github', label: 'GitHub', url: `https://github.com/smegg99/SmeggTuner/blob/main/docs/usage/${language}.md` },
])
</script>

<style scoped>
.guide-links { display: flex; flex-wrap: wrap; align-items: center; gap: var(--gap); }
</style>
