<script setup>
import { ref, computed, onMounted, onUnmounted } from "vue"
import { RouterView } from "vue-router"
import NavBar from "./components/NavBar.vue"

const products = ref([
  {
    id: 1,
    name: "Cozy Sneakers",
    description: "High-quality sneakers that go with everything you wear.",
    image: "https://picsum.photos/id/21/300/300",
    badge: "NEW",
    price: 120,
    discount: 20,
    stock: 10,
    tags: ["Fashion", "Casual", "Sport"]
  },
  {
    id: 2,
    name: "Running Shoes",
    description: "Built for speed and comfort on any terrain.",
    image: "https://picsum.photos/id/22/300/300",
    badge: "",
    price: 90,
    discount: 10,
    stock: 5,
    tags: ["Sport", "Running"]
  },
  {
    id: 3,
    name: "Casual Boots",
    description: "Rugged boots for everyday adventures.",
    image: "https://picsum.photos/id/23/300/300",
    badge: "SALE",
    price: 150,
    discount: 0,
    stock: 8,
    tags: ["Casual", "Winter"]
  },
  {
    id: 4,
    name: "Flip Flops",
    description: "Light and breezy for sunny days.",
    image: "https://picsum.photos/id/24/300/300",
    badge: "",
    price: 30,
    discount: 50,
    stock: 20,
    tags: ["Summer", "Casual"]
  }
])

const handleBuy = (id) => {
  const product = products.value.find(p => p.id === id)
  if (product && product.stock > 0) {
    product.stock--
  }
}

const totalStock = computed(() =>
  products.value.reduce((total, p) => total + p.stock, 0)
)

onMounted(() => console.log("App mounted"))
onUnmounted(() => console.log("App unmounted"))
</script>

<template>
  <NavBar :totalStock="totalStock" />

  <RouterView 
    :products="products" 
    @buy="handleBuy" 
  />
</template>