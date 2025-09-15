<script setup>
import { ref, onMounted } from 'vue';
import { useRoute } from 'vue-router';

const route = useRoute();
const product = ref(null);
const loading = ref(true);
const error = ref(null);
const activeImage = ref(null);

onMounted(async () => {
    const productId = route.params.id;
    console.log('ID du produit:', productId);
    try {
        const response = await fetch(`https://dummyjson.com/products/${productId}`);
        if (!response.ok) {
            throw new Error(`Erreur!!! statut: ${response.status}`);
        }
        product.value = await response.json();
        activeImage.value = product.value?.images?.[0];
        loading.value = false;
    } catch (e) {
        error.value = e.message;
        console.error('Erreur lors de la récupération des infos du produit:', e);
    }
});
</script>

<template>
    <div v-if="loading" class="loading">Chargement du produit...</div>
    <div v-if="error" class="error">Erreur: {{ error }}</div>
    <div v-if="product" class="product-detail">
        <div class="product-main-info">

            <div class="product-gallery">
                <div class="main-image">
                    <img :src="activeImage" :alt="product.title">
                </div>
                <div class="thumbnail-images">
                    <img v-for="(image, index) in product.images" :key="image" :src="image"
                        :alt="`${product.title} - image ${index + 1}`" class="thumbnail-item"
                        :class="{ active: image === activeImage }" @click="activeImage = image">
                </div>
            </div>


            <div class="product-content">
                <span v-if="product.category" class="product-category-tag">{{ product.category }}</span>
                <h1>{{ product.title }}</h1>
                <p class="product-brand" v-if="product.brand">Marque : <strong>{{ product.brand }}</strong></p>

                <div class="product-rating-main" v-if="product.rating">
                    <span class="rating-value">{{ product.rating.toFixed(1) }}</span> / 5
                    <span class="review-count">({{ product.reviews.length }} avis)</span>
                </div>

                <p class="product-description">{{ product.description }}</p>

                <div class="product-price-container">
                    <p class="product-price">{{ product.price }} €</p>
                    <p v-if="product.discountPercentage" class="product-discount">
                        <strong>-{{ product.discountPercentage }}%</strong>
                    </p>
                </div>
                <p v-if="product.stock" class="product-stock"
                    :class="{ 'low-stock': product.stock < 50, 'in-stock': product.stock >= 50 }">
                    {{ product.availabilityStatus }} ({{ product.stock }} en stock)
                </p>

                <button class="add-to-cart-btn">Ajouter au panier</button>
            </div>
        </div>


        <div class="product-additional-details">
            <div class="details-section">
                <h3>Détails et Spécifications</h3>
                <ul>
                    <li v-if="product.sku"><strong>SKU:</strong> {{ product.sku }}</li>
                    <li v-if="product.weight"><strong>Poids:</strong> {{ product.weight }}g</li>
                    <li v-if="product.dimensions"><strong>Dimensions:</strong> {{ product.dimensions.width }} x {{
                        product.dimensions.height }} x {{ product.dimensions.depth }} cm</li>
                    <li v-if="product.minimumOrderQuantity"><strong>Quantité minimale:</strong> {{
                        product.minimumOrderQuantity }}</li>
                </ul>
            </div>
            <div class="details-section">
                <h3>Garantie et Livraison</h3>
                <ul>
                    <li v-if="product.warrantyInformation"><strong>Garantie:</strong> {{ product.warrantyInformation }}
                    </li>
                    <li v-if="product.shippingInformation"><strong>Livraison:</strong> {{ product.shippingInformation }}
                    </li>
                    <li v-if="product.returnPolicy"><strong>Politique de retour:</strong> {{ product.returnPolicy }}
                    </li>
                </ul>
            </div>
            <div v-if="product.meta.barcode" class="details-section barcode-section">
                <h3>Codes</h3>
                <img :src="product.meta.qrCode" alt="QR Code" class="qr-code">
                <p><strong>Code-barres:</strong> {{ product.meta.barcode }}</p>
            </div>
        </div>


        <div class="product-tags">
            <strong>Tags:</strong>
            <span v-for="tag in product.tags" :key="tag" class="tag-item">{{ tag }}</span>
        </div>


        <div class=" product-reviews">
            <h2>Avis des clients</h2>
            <div v-if="product.reviews && product.reviews.length > 0" class="reviews-list">
                <div v-for="review in product.reviews" :key="review.reviewerEmail + review.date" class="review-card">
                    <div class="review-header">
                        <div class="review-rating">
                            <span class="rating-value">{{ review.rating }}</span> / 5
                        </div>
                        <div class="reviewer-info">
                            <span class="reviewer-name">{{ review.reviewerName }}</span>
                            <span class="review-date">{{ new Date(review.date).toLocaleDateString('fr-FR') }}</span>
                        </div>
                    </div>
                    <p class="review-comment">"{{ review.comment }}"</p>
                </div>
            </div>
            <p v-else>Il n'y a pas encore d'avis pour ce produit.</p>
        </div>
    </div>
</template>

<style scoped>
.product-detail {
    padding: 2rem;
    max-width: 1200px;
    margin: auto;
}

.product-main-info {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 2rem;
    margin-bottom: 2rem;
}

.product-gallery .main-image img {
    width: 100%;
    max-height: 500px;
    object-fit: contain;
    border-radius: 8px;
    border: 1px solid #eee;
}

.thumbnail-images {
    display: flex;
    gap: 1rem;
    overflow-x: auto;
    padding-bottom: 1rem;
    margin-top: 1rem;
}

.thumbnail-item {
    max-height: 80px;
    border-radius: 4px;
    cursor: pointer;
    border: 2px solid transparent;
    transition: border-color 0.3s ease;
}

.thumbnail-item:hover,
.thumbnail-item.active {
    border-color: #3d0eeb;
}

.product-content h1 {
    margin-top: 0.5rem;
    margin-bottom: 0.5rem;
}

.product-category-tag {
    background-color: #f0f0f0;
    color: #555;
    padding: 0.25rem 0.75rem;
    border-radius: 15px;
    font-size: 0.8rem;
    text-transform: capitalize;
}

.product-brand {
    color: #777;
    margin-bottom: 1rem;
}

.product-rating-main {
    margin-bottom: 1rem;
    color: #eb8b0e;
    font-weight: bold;
}

.review-count {
    color: #777;
    font-weight: normal;
    font-size: 0.9rem;
    margin-left: 0.5rem;
}

.product-description {
    line-height: 1.6;
    margin-bottom: 1.5rem;
}

.product-price-container {
    display: flex;
    align-items: baseline;
    gap: 1rem;
    margin-bottom: 1rem;
}

.product-price {
    font-size: 2rem;
    font-weight: bold;
    color: #333;
}

.product-discount {
    background-color: #ff4d4d;
    color: white;
    padding: 0.25rem 0.5rem;
    border-radius: 4px;
    font-size: 0.9rem;
}

.product-stock {
    font-weight: bold;
    margin-bottom: 1.5rem;
}

.in-stock {
    color: #0ba80b;
}

.low-stock {
    color: #eb8b0e;
}

.product-additional-details {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
    gap: 2rem;
    background-color: #fafafa;
    padding: 2rem;
    border-radius: 8px;
    margin: 2rem 0;
}

.details-section h3 {
    margin-top: 0;
    margin-bottom: 1rem;
    border-bottom: 2px solid #eee;
    padding-bottom: 0.5rem;
}

.details-section ul {
    list-style: none;
    padding: 0;
    margin: 0;
    display: grid;
    gap: 0.8rem;
}

.barcode-section .qr-code {
    width: 100px;
    height: 100px;
    margin-bottom: 1rem;
}

.product-tags {
    margin-top: 2rem;
    display: flex;
    align-items: center;
    flex-wrap: wrap;
    gap: 0.5rem;
}

.tag-item {
    background-color: #eee;
    padding: 0.25rem 0.75rem;
    border-radius: 15px;
    font-size: 0.8rem;
    color: #555;
}

.add-to-cart-btn {
    background-color: #3d0eeb;
    color: white;
    border: none;
    padding: 1rem;
    border-radius: 8px;
    cursor: pointer;
    transition: background-color 0.3s ease;
    margin-top: 1rem;
}

.add-to-cart-btn:hover {
    background-color: #0ba80b;
}

.loading,
.error {
    text-align: center;
    padding: 2rem;
    font-size: 1.2rem;
}

.error {
    color: red;
}

.product-reviews {
    margin-top: 2rem;
    border-top: 1px solid #eee;
    padding-top: 2rem;
}

.product-reviews h2 {
    margin-bottom: 1.5rem;
}

.reviews-list {
    display: grid;
    gap: 1.5rem;
}

.review-card {
    background-color: #f9f9f9;
    border: 1px solid #e0e0e0;
    border-radius: 8px;
    padding: 1.5rem;
    box-shadow: 0 2px 4px rgba(0, 0, 0, 0.05);
}

.review-header {
    display: flex;
    justify-content: space-between;
    align-items: center;
    margin-bottom: 1rem;
}

.review-rating {
    font-weight: bold;
    font-size: 1.1rem;
    color: #eb8b0e;
}

.reviewer-info {
    text-align: right;
}

.reviewer-name {
    font-weight: bold;
    display: block;
    color: #333;
}

.review-date {
    font-size: 0.85rem;
    color: #777;
}

.review-comment {
    line-height: 1.6;
    color: #555;
    font-style: italic;
}
</style>