<script setup>
import { onMounted, onUnmounted } from "vue"

onMounted(() => console.log("CarouselBanner mounted"))
onUnmounted(() => console.log("CarouselBanner unmounted"))
</script>

<template>
  <div class="relative w-full h-64 md:h-96 overflow-hidden rounded-2xl shadow-lg">


    <div class="absolute inset-0 transition-opacity duration-1000 opacity-100">
      <img
        src="https://picsum.photos/id/1011/800/400"
        class="w-full h-full object-cover"
      />
      <div class="absolute bottom-5 left-5 bg-black bg-opacity-50 text-white p-3 rounded">
        Big Sale Today!
      </div>
    </div>


  </div>
</template>