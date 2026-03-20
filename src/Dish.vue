<script setup>
defineProps(['dish']);
</script>

<template>
<div class="col">
    <div class="card" style="width: 18rem;">
    <img :src="dish.image" class="card-img-top">
    <div class="card-body">
    <p class="card-text">{{ dish.name }}</p>
    </div>
    </div>
</div>
</template>

<style scoped>
img {
    height: 200px;
    width: 18rem;
    object-fit: cover;
    border-radius: 8px;
}
.class {
    margin-top: 20px;
}
</style>