<script setup>
import { defineProps, onMounted, onUnmounted } from "vue"
import CarouselBanner from "../components/CarouselBanner.vue"
import ProductCard from "../components/ProductCard.vue"

const props = defineProps({
  products: Array
})

onMounted(() =>
  console.log(`HomeView mounted — ${props.products.length} products loaded`)
)
onUnmounted(() => console.log("HomeView unmounted"))
</script>

<template>
  <div>
    <CarouselBanner />

    <div class="grid grid-cols-4 gap-4 p-4">
      <ProductCard
        v-for="product in products"
        :key="product.id"
        :product="product"
      />
    </div>
  </div>
</template>