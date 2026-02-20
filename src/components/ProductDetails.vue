<script setup>
import { defineProps, defineEmits, computed, onMounted, onUnmounted } from "vue"

const props = defineProps({
  product: Object
})

const emit = defineEmits(["buy"])

const discountedPrice = computed(() =>
  props.product.price - (props.product.price * props.product.discount / 100)
)

const buyNow = () => {
  emit("buy", props.product.id)
  console.log(props.product.image);
  
}

onMounted(() => console.log("ProductDetails mounted"))
onUnmounted(() => console.log("ProductDetails unmounted"))
</script>

<template>
  <div v-if="product" class="max-w-5xl mx-auto bg-white shadow-lg rounded-2xl overflow-hidden">

    <div class="grid md:grid-cols-2 gap-8 p-8">

      <!-- Product Image -->
      <div class="flex justify-center items-center bg-gray-100 rounded-[3em] p-6">
        <img
          :src="product.image"
          class="w-full max-h-96 object-contain hover:scale-105 transition duration-300 rounded-[3em]"
        />
      </div>

      <!-- Product Info -->
      <div class="flex flex-col justify-between">

        <div>
          <h1 class="text-3xl font-bold mb-3 text-black">
            {{ product.name }}
          </h1>

          <p class="text-gray-600 mb-4 leading-relaxed">
            {{ product.description }}
          </p>

          <!-- Price Section -->
          <div class="mb-4">
            <p class="text-lg text-black">
              Price:
              <span
                :class="product.discount > 0 ? 'line-through text-gray-400 mr-2' : 'font-semibold'"
              >
                ${{ product.price }}
              </span>

              <span
                v-if="product.discount > 0"
                class="text-green-600 font-bold text-xl"
              >
                ${{ discountedPrice }}
              </span>
            </p>
          </div>

          <!-- Stock -->
          <p
            :class="product.stock === 0 ? 'text-red-600 font-semibold' : 'text-green-600 font-medium'"
            class="mb-4"
          >
            Stock: {{ product.stock }}
          </p>

          <!-- Tags -->
          <div class="flex flex-wrap gap-2 mb-6">
            <span
              v-for="tag in product.tags"
              :key="tag"
              class="bg-blue-100 text-blue-700 px-3 py-1 rounded-full text-sm font-medium"
            >
              {{ tag }}
            </span>
          </div>
        </div>

        <!-- Buy Button -->
        <button
          :disabled="product.stock === 0"
          @click="buyNow"
          class="w-full py-3 rounded-xl font-semibold text-white transition duration-300"
          :class="product.stock === 0 
            ? 'bg-gray-400 cursor-not-allowed' 
            : 'bg-blue-600 hover:bg-indigo-700 shadow-md hover:shadow-lg'"
        >
          {{ product.stock === 0 ? "Out of Stock" : "Buy Now" }}
        </button>

      </div>
    </div>

  </div>
</template>