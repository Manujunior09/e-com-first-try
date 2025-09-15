<script setup>
import {  RouterLink, RouterView } from 'vue-router'

</script>


<template>
    <nav>
        <div class="logo">
            <h1>HighFive <span class="second">Shop</span></h1>
        </div>
        
        <div class="mainNav">
            <RouterLink to="/">Home</RouterLink>
            <RouterLink to="/products">Products</RouterLink>
            <RouterLink to="/about">About</RouterLink>
        </div>

        <div class="rightSideHeader">
            <RouterLink to="/shop">Panier</RouterLink>
            <RouterLink to="/login">Connexion</RouterLink>
        </div>
    </nav>
    
    <RouterView />


</template>


<style scoped>
nav {
    width: 100%;
    height: 4rem;
    font-size: 1rem;
    text-align: center;
    display: flex;
    background-color: rgba(255, 246, 243, 0.884);
    justify-content: space-between; 
    align-items: center;
    padding: 0 1rem; 
}


.logo h1 {
    font-size: 2.5rem; 
    margin: 0; 
    color: #333; 
    border-bottom: 8px solid #333;
}

.logo h1 span {
    color: #3d0eeb;
    text-decoration: none;
    background-color:rgb(233, 182, 15) ;
}


.mainNav {
    display: flex;
    gap: 1rem; 
}


.rightSideHeader {
    display: flex;
    gap: 1rem; 
}

nav .lien-actif {
    font-weight: bold;
    color: #3d0eeb;
    border-bottom: 2px solid #333;
    padding-bottom: 0.8rem;
    text-decoration: none;
    background-color: bisque;

}

nav a {
    padding: 0 1rem;
    text-decoration: none;
}


.mainNav a:first-of-type,
.rightSideHeader a:first-of-type {
    border-left: none;
}


@media (min-width: 1024px) {
    nav {
        text-align: left;
        font-size: 1rem;
        padding: 1rem 0;
        height: auto; 
        padding: 1rem 2rem; 
    }
}


</style>