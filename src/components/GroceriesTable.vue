<template>
  <h1>Boodschappenlijst</h1>
  <table id="table">

    <thead>
      <tr>
        <th>Product</th>
        <th>Prijs</th>
        <th>Hoeveelheid</th>
        <th>Subtotaal</th>
      </tr>
    </thead>

    <tbody>
      <tr v-for="(product, index) in products" :key="index">
        <td>{{ product.name }}</td>
        <td class="price">{{ product.price.toFixed(2) }}</td>
        <td><input type="number" v-model.number="product.quantity" min="0" /></td>
        <td class="price">{{ (product.price * product.quantity).toFixed(2) }}</td>
      </tr>
    </tbody>

    <tfoot>
      <tr>
        <th colspan="3">Totaal</th>
        <td class="price">{{ totalCost.toFixed(2) }}</td>
      </tr>
    </tfoot>

  </table>
</template>


<script setup>
import { computed } from 'vue';

const props = defineProps({
  products: {
    type: Array,
  }
});

const totalCost = computed(() => {
  return props.products.reduce((total, product) => {
    return total + (product.price * product.quantity);
  }, 0);
});
</script>


<style scoped>
table {
  border-collapse: collapse;
}
td, th {
  border: 1px solid #888;
  padding: 10px;
}
th {
  text-align: left;
}
.price {
  text-align: right;
}
</style>
