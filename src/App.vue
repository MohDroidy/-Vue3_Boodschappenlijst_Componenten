<template>
  <GroceriesTable :products="products" />
</template>

<script setup>
import { ref } from 'vue';
import GroceriesTable from './components/GroceriesTable.vue';

const products = ref([
  { name: 'Rijst', price: 1.00, quantity: 0 },
  { name: 'Broccoli', price: 0.99, quantity: 0 },
  { name: 'Koekjes', price: 1.20, quantity: 0 },
  { name: 'Noten', price: 2.99, quantity: 0 }
]);
</script>

<style>
body {
  font-family: sans-serif;
}
</style>
