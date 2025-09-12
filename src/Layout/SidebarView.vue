<script setup>
import { ref, onMounted } from 'vue';

const categories = ref([]);
const loading = ref(true);
const error = ref(null);

const emit = defineEmits(['category-selected']);

onMounted(async () => {
    try {
        const response = await fetch('https://dummyjson.com/products');
        if (!response.ok) {
            throw new Error(`Erreur!!! statut: ${response.status}`);
        }
        const data = await response.json();
        const allCategories = data.products.filter(product => product.category).map(product => product.category);
        categories.value = [...new Set(allCategories)].sort();
        loading.value = false;
    } catch (e) {
        error.value = e.message;
        console.error('Erreur lors de la récupération des catégories:', e);
        loading.value = false;
    }
});

function selectCategory(category) {
    emit('category-selected', category);
}

</script>


<template>
    <aside class="sidebar">
        <h3>Catégories</h3>
        <div v-if="loading">Chargement...</div>
        <div v-if="error" class="error">{{ error }}</div>
        <div v-if="!loading && !error" class="cat-list">
            <div>

                <label for="all-products"><input type="radio" id="all-products" name="category"
                        @change="selectCategory(null)" checked>Tous les produits</label>
            </div>
            <div v-for="category in categories" :key="category">

                <label :for="category">
                    <input type="radio" :id="category" name="category"
                        @change="selectCategory(category)">{{ category }}</label>
            </div>
        </div>
    </aside>

</template>


<style scoped>
.sidebar {
    width: 200px;
    padding: 1rem;
    background-color: #f4f4f4;
    border-right: 1px solid #c5c5c5;
    min-width: 200px;
}

.sidebar h3 {
    margin-top: 0;
    margin-bottom: 1rem;
    color: #333;
    font-size: 1.5rem;
}

.sidebar .cat-list > div {
    margin-bottom: 1rem;
    display: flex;
    flex-direction: row;
    justify-content: space-between;
    align-items: flex-start;
    gap: 1rem;
}

.sidebar label input {
    margin-right: 0.5rem;
    accent-color: #eb670e;
    width: 20px;
    height: 20px;

}

.sidebar .cat-list label {
    font-size: 1rem;
    color: #555;
    cursor: pointer;
    flex-grow: 1;
}

.sidebar .cat-list label:hover {
    color: #3f0feb;
}

.sidebar .cat-list label:has(input:checked) {
    color: #eb670e;
    font-weight: bold;
}
</style>