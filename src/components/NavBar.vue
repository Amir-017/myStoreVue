<script setup>
import { defineProps, onMounted, onUnmounted, ref } from "vue";
import { RouterLink } from "vue-router";

const props = defineProps({
  totalStock: Number,
});

const mobileOpen = ref(false);
function toggleMobile() {
  mobileOpen.value = !mobileOpen.value;
}

onMounted(() => console.log("NavBar mounted"));
onUnmounted(() => console.log("NavBar unmounted"));
</script>

<template>
  <nav class="bg-white shadow-md">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
      <div class="flex items-center justify-between h-16">
        <div class="flex items-center gap-4">
          <RouterLink to="/" class="flex items-center gap-2">
            <svg
              xmlns="http://www.w3.org/2000/svg"
              class="h-8 w-8 text-indigo-600"
              fill="none"
              viewBox="0 0 24 24"
              stroke="currentColor"
            >
              <path
                stroke-linecap="round"
                stroke-linejoin="round"
                stroke-width="2"
                d="M3 7l6 6-6 6M21 7l-6 6 6 6"
              />
            </svg>
            <span class="font-semibold text-lg text-gray-800">MyStore</span>
          </RouterLink>

          <div class="hidden md:flex md:items-center md:space-x-6">
            <RouterLink to="/" class="text-gray-700 hover:text-indigo-600"
              >Home</RouterLink
            >
            <RouterLink
              :to="`/product/1`"
              class="text-gray-700 hover:text-indigo-600"
              >Product</RouterLink
            >
            <RouterLink to="/about" class="text-gray-700 hover:text-indigo-600"
              >About</RouterLink
            >
          </div>
        </div>

        <div class="flex items-center gap-4">
          <div class="hidden sm:flex items-center gap-3">
            <div class="text-sm text-gray-600">Total Stock</div>
            <div
              class="bg-indigo-600 text-white text-sm px-3 py-1 rounded-full"
            >
              {{ props.totalStock ?? 0 }}
            </div>
          </div>

          <button
            @click="toggleMobile"
            class="md:hidden inline-flex items-center justify-center p-2 rounded-md text-gray-600 hover:bg-gray-100"
            aria-label="Toggle menu"
          >
            <svg
              v-if="!mobileOpen"
              xmlns="http://www.w3.org/2000/svg"
              class="h-6 w-6"
              fill="none"
              viewBox="0 0 24 24"
              stroke="currentColor"
            >
              <path
                stroke-linecap="round"
                stroke-linejoin="round"
                stroke-width="2"
                d="M4 6h16M4 12h16M4 18h16"
              />
            </svg>
            <svg
              v-else
              xmlns="http://www.w3.org/2000/svg"
              class="h-6 w-6"
              fill="none"
              viewBox="0 0 24 24"
              stroke="currentColor"
            >
              <path
                stroke-linecap="round"
                stroke-linejoin="round"
                stroke-width="2"
                d="M6 18L18 6M6 6l12 12"
              />
            </svg>
          </button>
        </div>
      </div>
    </div>

    <div v-show="mobileOpen" class="md:hidden border-t border-gray-100">
      <div class="px-2 pt-2 pb-3 space-y-1 sm:px-3">
        <RouterLink
          to="/"
          class="block px-3 py-2 rounded-md text-base font-medium text-gray-700 hover:bg-gray-50"
          >Home</RouterLink
        >
        <RouterLink
          :to="`/product/1`"
          class="block px-3 py-2 rounded-md text-base font-medium text-gray-700 hover:bg-gray-50"
          >Product</RouterLink
        >
        <RouterLink
          to="/about"
          class="block px-3 py-2 rounded-md text-base font-medium text-gray-700 hover:bg-gray-50"
          >About</RouterLink
        >
        <div class="mt-2 px-3 flex items-center justify-between">
          <div class="text-sm text-gray-600">Total Stock</div>
          <div class="bg-indigo-600 text-white text-sm px-3 py-1 rounded-full">
            {{ props.totalStock ?? 0 }}
          </div>
        </div>
      </div>
    </div>
  </nav>
</template>
