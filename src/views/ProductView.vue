<script setup>
import { defineProps, computed, onMounted, onUnmounted } from "vue";
import { useRoute } from "vue-router";
import ProductDetails from "../components/ProductDetails.vue";
import ProductCard from "../components/ProductCard.vue";

const props = defineProps({
  products: Array,
});

const route = useRoute();
const productId = computed(() => Number(route.params.id));

const product = computed(() =>
  (props.products || []).find((p) => p.id === productId.value),
);

const relatedProducts = computed(() =>
  (props.products || []).filter((p) => p.id !== productId.value),
);

const emit = defineEmits(["buy"]);

const relayBuy = (id) => {
  emit("buy", id);
};

onMounted(() => console.log(`ProductView mounted for ID: ${productId}`));
onUnmounted(() => console.log("ProductView unmounted"));
</script>

<template>
  <div class="p-4">
    <ProductDetails :product="product" @buy="relayBuy" />

    <section class="max-w-7xl mx-auto mt-8">
      <div class="flex items-center justify-between">
        <div>
          <h2 class="text-2xl font-semibold text-gray-300">Related Products</h2>
          <p class="text-sm text-gray-500">
            Items you may like based on this product
          </p>
        </div>
      </div>

      <div class="mt-6">
        <div
          class="grid grid-cols-1 sm:grid-cols-2 md:grid-cols-3 lg:grid-cols-4 gap-6"
        >
          <ProductCard
            v-for="item in relatedProducts"
            :key="item.id"
            :product="item"
          />
        </div>
      </div>
    </section>
  </div>
</template>
