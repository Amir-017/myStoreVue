<script setup>
import { defineProps, onMounted, onUnmounted } from "vue";
import { useRouter } from "vue-router";

const props = defineProps({
  product: Object,
});

const router = useRouter();

const goToProduct = (e) => {
  if (e && e.stopPropagation) e.stopPropagation();
  if (!props.product) return;
  router.push({ name: "product", params: { id: props.product.id } });
};
onUnmounted(() => console.log(`ProductCard unmounted ${props.product.id}`));
</script>

<template>
  <div class="bg-white rounded-2xl shadow-md hover:shadow-xl transition duration-300 overflow-hidden group ">

    <!-- Image -->
    <div class="relative bg-gray-100 h-56 C overflow-hidden flex justify-content-center align-items-center rounded w-full">
      <img
        :src="product.image"
        class="h-full w-full  group-hover:scale-105 transition duration-300"
      />

      <!-- Badge -->
      <span
        v-if="product.badge"
        class="absolute top-3 left-3 bg-red-500 text-white text-xs font-bold px-3 py-1 rounded-full shadow"
      >
        {{ product.badge }}
      </span>
    </div>

    <!-- Content -->
    <div class="p-5">

      <h3 class="text-lg font-semibold mb-2 line-clamp-1 text-black">
        {{ product.name }}
      </h3>

      <p class="text-blue-600 font-bold text-xl mb-4">
        ${{ product.price }}
      </p>

      <button
        @click="goToProduct"
        class="w-full py-2 rounded-xl font-semibold text-white bg-indigo-600 hover:bg-indigo-700 transition duration-300"
      >
        View Product
      </button>

    </div>

  </div>
</template>
