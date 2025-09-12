<script setup>
import { ref, watch, defineProps } from 'vue'
import { RouterLink } from 'vue-router'

const props = defineProps({
    selectedCategory: {
        type: String,
        default: null
    }
});

const products = ref([]);
const loading = ref(true);
const error = ref(null);

async function fetchProducts(category) {
    loading.value = true;
    error.value = null;
    products.value = [];
    try {
        const url = category
            ? `https://dummyjson.com/products/category/${category}`
            : 'https://dummyjson.com/products';
        const response = await fetch(url);
        if (!response.ok) {
            throw new Error(`Erreur!!! statut: ${response.status}`);
        }
        const data = await response.json();
        products.value = data.products;
        loading.value = false;
    } catch (e) {
        error.value = e.message;
        console.error('Erreur lors de la récupération des produits:', e);
    }
}

function addToCart(product) {
    console.log('Ajout au panier:', product.title);

}

watch(() => props.selectedCategory, (newCategory) => {
    fetchProducts(newCategory);
}, { immediate: true });

</script>


<template>
    <div v-if="loading" class="loading">Chargement des produits...</div>
    <div v-if="error" class="error">Erreur: {{ error }}</div>
    <div v-if="!loading && !error && products.length === 0" class="no-products">
        Aucun produit trouvé dans cette catégorie.
    </div>
    <main v-if="!loading && !error && products.length > 0" class="product-grid">
        <RouterLink v-for="product in products" :key="product.id" :to="`/product/${product.id}`"
            class="product-card-link">
            <div class="product-card">
                <div class="product-thumbnail">
                    <span class="product-category">{{ product.category }}</span><img :src="product.thumbnail"
                        :alt="product.title" class="product-image">
                    <div class="product-discount-badge">{{ product.discountPercentage }}%</div>
                </div>
                <div class="product-info">
                    <h2 class="product-title">{{ product.title }}</h2>
                    <p class="product-description">{{ product.description }}</p>
                    <div class="product-footer">
                        <div class="product-tags">

                            <span v-for="tag in product.tags">{{ tag }}</span>
                        </div>

                        <div class="product-shop">

                            <span class="product-price">{{ product.price }} €</span>
                            <button @click.prevent="addToCart(product)" class="add-to-cart-btn">Ajouter au
                                panier</button>
                        </div>
                    </div>
                </div>
            </div>
        </RouterLink>
    </main>
</template>


<style scoped>
.loading,
.error,
.no-products {
    text-align: center;
    padding: 2rem;
    font-size: 1.2rem;
    width: 100%;
}

.error {
    color: red;
}

.product-grid {
    display: flex;
    flex-wrap: wrap;
    gap: 2rem;
    padding: 2rem;
    flex-grow: 1;
    justify-content: center;
}

.product-card-link {
    text-decoration: none;
    color: inherit;
    display: flex;
    flex: 0 1 350px;

}

.product-card {
    border: 1px solid #e0e0e0;
    border-radius: 8px;
    overflow: hidden;
    box-shadow: 0 4px 6px rgba(0, 0, 0, 0.1);
    transition: transform 0.3s ease, box-shadow 0.3s ease;
    display: flex;
    flex-direction: column;
    background-color: #fff;
    width: 100%;
    position: relative;
}

.product-card:hover {
    transform: translateY(-10px) scale(1.05);

    box-shadow: 0 6px 12px rgba(0, 0, 0, 0.15);
}

.product-card::before {
    background-color: #2c0ba8;
    position: absolute;
    left: 75%;
    top: 0;
    border-bottom-left-radius: 60%;
    border-bottom-right-radius: 60%;
    width: 50%;
    height: 20%;
    z-index: 1;
    content: "";
    opacity: 0;
    transition: opacity 1s ease-in-out;
}

.product-card:hover::before {
    opacity: 0.5;
}

.product-thumbnail {
    position: relative;
    width: 100%;
    height: 325px;
    overflow: hidden;
}

.product-image {
    width: 100%;
    object-fit: cover;
}

.product-info {
    padding: 1rem;
    flex-grow: 1;
    display: flex;
    flex-direction: column;
}

.product-title {
    font-size: 1.25rem;
    font-weight: bold;
    margin-bottom: 0.5rem;
    color: #333;
}

.product-description {
    font-size: 0.9rem;
    color: #666;
    flex-grow: 1;
    margin-bottom: 1rem;
    line-height: 1.4;
}

.product-footer {
    display: flex;
    flex-direction: column;
    gap: 1rem;
    margin-top: auto;
}

.product-tags {
    display: flex;
    flex-wrap: wrap;
    gap: 0.5rem;
}

.product-tags span {
    background-color: #eee;
    padding: 0.25rem 0.5rem;
    border-radius: 4px;
    font-size: 0.75rem;
    color: #555;
}

.product-shop {
    display: flex;
    justify-content: space-between;
    align-items: center;
    gap: 1rem;
}



.product-price {
    font-size: 1.2rem;
    font-weight: bold;
    color: #eb8b0e;
}

.add-to-cart-btn {
    background-color: #f58822;
    color: white;
    border: none;
    padding: 1rem;
    border-radius: 8px;
    cursor: pointer;
    transition: background-color 1s ease-in-out;
}

.add-to-cart-btn:hover {
    background-color: #0ba80b;
}

.product-category {
    position: absolute;
    top: 30px;
    left: 10px;
    color: white;
    background-color: #eb8b0e;
    padding: 10px 8px;
    border-radius: 8px;
    font-size: 1rem;
    z-index: 10;
    font-weight: bold;
}

.product-thumbnail .product-discount-badge {
    position: absolute;
    top: 30px;
    right: 10px;
    background-color: #ff4d4d;
    color: white;
    padding: 5px 10px;
    border-radius: 15px;
    font-size: 0.9rem;
    font-weight: bold;
    z-index: 10;
    opacity: 0;
    transition: opacity 1s ease-in-out;
}

.product-card:hover .product-discount-badge {
    opacity: 1;
}
.product-card:hover .product-thumbnail{
    transform: scale(1.05);
    box-shadow: 0 6px 12px rgba(0, 0, 0, 0.15);

}
</style>
