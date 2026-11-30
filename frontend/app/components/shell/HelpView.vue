<!-- app/components/shell/HelpView.vue -->
<!-- The guide as a room of its own: a compact window has no place for a dialog over it, and a room is
     left the way every other one is, by its neighbour's key. -->
<template>
  <ShellRoomPage>
    <ShellDocumentArticle
      v-model:language="language"
      kind="guide"
      :title="title"
    />
    <template #footer>
      <ShellGuideLinks :language="language" />
    </template>
  </ShellRoomPage>
</template>

<script setup lang="ts">
import { useDocument } from '~/composables/useDocument'

const { language, title } = useDocument('guide')
</script>
