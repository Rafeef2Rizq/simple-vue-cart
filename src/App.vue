<script setup>
import { ref } from "vue";
import ProductDisplay from "./components/ProductDisplay.vue";

// ref A special reactive variable that lets vue know when it changes
// Reactivity system
const cart = ref([]);
const premium = ref(false);
const updateCart = (id) => {
  cart.value.push(id);
};
</script>
<template>
  <div class="nav-bar"></div>
  <div class="cart">Cart {{ cart.length }}</div>
  <ProductDisplay :premium="premium" @add-to-cart="updateCart"></ProductDisplay>
</template>
