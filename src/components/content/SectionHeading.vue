<script setup lang="ts">
import GradientOrb from '../graphics/GradientOrb.vue'
</script>

<template>
    <div class="section-heading">
        <GradientOrb compact :count="6" :interval="2500" />
        <h3><slot /></h3>
    </div>
</template>

<style scoped>
.section-heading {
    display: flex;
    align-items: center;
    gap: 1.1rem;
    padding-top: 2rem;
}
h3 {
    display: inline-block;
    font-size: 2.5rem;
    font-weight: bold;
    background-image: linear-gradient(110deg, #12c2e9 0%, #c471ed 50%, #f64f59);
    background-clip: text;
    -webkit-background-clip: text;
    -webkit-text-fill-color: transparent;
}
@media screen and (max-width: 500px) {
    h3 {
        font-size: 2rem;
    }
}
</style>