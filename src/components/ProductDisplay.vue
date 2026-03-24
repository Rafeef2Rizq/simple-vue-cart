<script setup>
import { ref, computed } from "vue";
import ReviewForm from "./ReviewForm.vue";
import ReviewList from "./ReviewList.vue";

import socksGreenImage from "@/assets/images/socks_green.jpeg";
import socksBlueImage from "@/assets/images/socks_blue.jpeg";
const props = defineProps({
  premium: {
    type: Boolean,
    required: true,
  },
});
const emit = defineEmits(["add-to-cart"]);
const inventory = ref(10);
const brand = ref("Vue Mastery");
const selectedVarient = ref(0);
const title = computed(() => {
  return brand.value + " " + product.value;
});
const reviews = ref([]);
const details = ref(["50% cotton", "30% wool", "20% polyester"]);
const varients = ref([
  { id: 223, color: "green", image: socksGreenImage, quantity: 50 },
  { id: 224, color: "blue", image: socksBlueImage, quantity: 0 },
]);
// ref A special reactive variable that lets vue know when it changes
// Reactivity system
const product = ref("Socks");
const addToCart = () => {
  emit("add-to-cart", varients.value[selectedVarient.value].id);
};
const image = computed(() => {
  return varients.value[selectedVarient.value].image;
});
const inStock = computed(() => {
  return varients.value[selectedVarient.value].quantity;
});
const shipping = computed(() => {
  if (props.premium) {
    return "Free";
  } else {
    return 2.99;
  }
});
const addReview = (review) => {
  reviews.value.push(review);
};
const updateVarient = (index) => {
  selectedVarient.value = index;
};
</script>
<template>
  <div class="product-display">
    <div class="product-container">
      <div class="product-image">
        <!-- image here -->
        <!-- v-bind: Dyynamicllay bind an attribute to an expression   -->
        <img :src="image" alt="" />
      </div>
      <div class="product-info">
        <h1>{{ title }}</h1>
        <p v-if="inStock">In Stock</p>
        <p v-else>Out of Stock</p>
        <p>Shipping: {{ shipping }}</p>
        <ul>
          <li v-for="detail in details">{{ detail }}</li>
        </ul>
        <div
          v-for="(varient, index) in varients"
          :key="varient.id"
          @mouseover="updateVarient(index)"
          class="color-circle"
          :style="{ backgroundColor: varient.color }"
        ></div>
        <button
          class="button"
          :class="{ disabledButton: !inStock }"
          @click="addToCart"
          :disabled="!inStock"
        >
          Add to cart
        </button>
      </div>
    </div>
    <ReviewList v-if="reviews.length > 0" :reviews="reviews"></ReviewList>

    <ReviewForm @review-submitted="addReview"></ReviewForm>
  </div>
</template>
