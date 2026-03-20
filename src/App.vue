<script setup>
import Dish from './Dish.vue';
import { computed, ref } from 'vue';

const dishes = [
  { name: 'Burger', cuisine: 'USA', image: '/images/burger.jpeg' }, { name: 'Japanese Curry', cuisine: 'Japan', image: '/images/japanesecurry.jpg' }, { name: 'Sushi', cuisine: 'Japan', image: '/images/sushi.jpg' }, { name: 'Phở', cuisine: 'Vietnam', image: '/images/pho.jpg' }, { name: 'Big Mac Tacos', cuisine: 'Mexiko', image: '/images/tacos.jpg' }, { name: 'Butter Chicken', cuisine: 'Indien', image: '/images/butterchicken.jpg.webp' }, { name: 'Köttbullar mit Kartoffelbrei', cuisine: 'Schweden', image: '/images/koettbullar.jpeg' }, { name: 'Brokkoli Pasta', cuisine: 'Italien', image: '/images/brokkolipasta.jpg' }, { name: 'Döner', cuisine: 'Türkei', image: '/images/doener.jpg' }, { name: 'Kimchi Jjigae', cuisine: 'Korea', image: '/images/kimchijjigae.jpg' }, { name: 'Korean Fried Chicken', cuisine: 'Korea', image: '/images/koreanfriedchicken.jpeg' }, { name: 'Rabokki', cuisine: 'Korea', image: '/images/rabokki.jpg' }, { name: 'Pizza', cuisine: 'Italien', image: '/images/pizza.jpg.avif' }, { name: 'Canh trứng cà chua', cuisine: 'Vietnam', image: '/images/canhcachua.jpeg' }, { name: 'Gochujang Schweinefleisch', cuisine: 'Korea', image: '/images/gochujang.jpeg' }, { name: 'Bibimbap', cuisine: 'Korea', image: '/images/bibimbap.jpg.webp' }, { name: 'Bò xào đậu', cuisine: 'Vietnam', image: '/images/boxaodau.jpg' }, { name: 'Rau muống', cuisine: 'Vietnam', image: '/images/raumuong.jpg' }, { name: 'Fufu', cuisine: 'Ghana', image: '/images/fufu.jpg' }, { name: 'Lasagne Suppe', cuisine: 'Italien', image: '/images/lasagnesuppe.jpg' }, { name: 'Gigi Hadid Pasta', cuisine: 'Italien', image: '/images/gigihadid.jpg' }, { name: 'Kimchi Fried Rice', cuisine: 'Korea', image: '/images/kimchifriedrice.jpg.webp' }, { name: 'Spinat mit Ei', cuisine: 'Deutschland', image: '/images/spinat.jpg' }, { name: 'Senfeier', cuisine: 'Deutschland', image: '/images/senfeier.jpeg' }, { name: 'Kartoffelpuffer', cuisine: 'Deutschland', image: '/images/kartoffelpuffer.jpg' }, { name: 'Bún chả', cuisine: 'Vietnam', image: '/images/buncha.jpg' }, { name: 'Gyros', cuisine: 'Griechenland', image: '/images/gyros.jpg' }
];

const cuisineSelected = ref('alle');
const cuisineFilter = computed(() => 
  dishes.filter(dish => dish.cuisine == cuisineSelected.value));

const cuisines = computed(() =>
  dishes
    .map(d => d.cuisine)
    .filter((cuisine, index, arr) => arr.indexOf(cuisine) === index)
);
</script>

<template>
  <h2>Food Picker</h2>
  <br>
  <label>Choose a cuisine: </label>
  <select v-model="cuisineSelected">
    <option>alle</option>
    <option v-for="dish in cuisines">{{ dish }}</option>
  </select>
  <div class="container-fluid">
  <div class="row mb-4">
  <Dish v-if="cuisineSelected == 'alle'" v-for="dish in dishes" :dish="dish"/>
  <Dish v-else v-for="dish in cuisineFilter" :dish="dish"/>
  </div>
  </div>
</template>

<style scoped>
h2 {
  color: rgb(89, 138, 100);
}
select {
  margin-bottom: 20px;
}
</style>
