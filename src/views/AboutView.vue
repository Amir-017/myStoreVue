<script setup>
import { onMounted, onUnmounted } from "vue"

onMounted(() => console.log("AboutView mounted"))
onUnmounted(() => console.log("AboutView unmounted"))
</script>

<template>
  <div class="p-8">
    <h1>Amir — Vue Course ITI</h1>
    <p>
      This is a multi-page SPA store built using Vue Router,
      Props, Emits, and Lifecycle Hooks.
    </p>
  </div>
</template>