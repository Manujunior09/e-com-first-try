<script setup>
import { ref } from 'vue';
import ProductsParts from '@/Components/ProductsParts.vue';
import SidebarView from '@/Layout/SidebarView.vue';
import FunShow from '@/Components/funShow.vue';

const selectedCategory = ref(null);

function handleCategorySelected(category) {
    selectedCategory.value = category;
}

</script>


<template>
    <FunShow />

    <div class="products-layout">
        <SidebarView @category-selected="handleCategorySelected" />
        <ProductsParts :selected-category="selectedCategory" />
    </div>
</template>


<style scoped>
.products-layout {
    display: flex;
}
</style>