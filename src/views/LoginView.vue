<script setup>
import { ref } from 'vue';
import { useRouter } from 'vue-router';
import usersData from '@/users.json';

const router = useRouter();
const username = ref('');
const password = ref('');
const errorMessage = ref('');

function submit() {
    // Récupérer les utilisateurs depuis le localStorage ou initialiser avec les données de users.json
    const allUsers = JSON.parse(localStorage.getItem('users')) || usersData.users;

    const user = allUsers.find(
        u => u.username === username.value && u.password === password.value
    );

    if (user) {
        localStorage.setItem('token', true);
        localStorage.setItem('user', JSON.stringify(user));
        router.push({ name: 'About' });
    } else {

        errorMessage.value = "Nom d'utilisateur ou mot de passe incorrect";
    }
}
</script>

<template>
    <div class="login-container">
        <h1>Connectez-vous</h1>
        <div class="forinput">
            <label for="username">Nom d'utilisateur</label>
            <input type="text" id="username" v-model="username">

            <label for="password">Mot de passe</label>
            <input type="password" id="password" v-model="password">
        </div>

        <p v-if="errorMessage" class="error">{{ errorMessage }}</p>

        <button @click="submit">Connexion</button>
    </div>

    <div>
    <p>Vous n'avez pas de compte ? 
        <router-link to="/register">Inscrivez-vous</router-link>
    </p>
    </div>
</template>

<style scoped>
.login-container {
    max-width: 400px;
    margin: 50px auto;
    padding: 20px;
    background-color: #f9f9f9;
    border-radius: 8px;
    box-shadow: 0 2px 4px rgba(0, 0, 0, 0.1);
}

.forinput {
    display: flex;
    flex-direction: column;
    margin-bottom: 20px;
}

.forinput label {
    text-align: left;
    margin-top: 15px;
    margin-bottom: 5px;
    font-weight: bold;
}

.forinput input {
    padding: 10px;
    border: 1px solid #ddd;
    border-radius: 4px;
}

.forinput input:focus {
    outline: none;
    border-color: #4caf50;
}

.error {
    color: #f44336;
    margin-bottom: 15px;
}

button {
    padding: 10px 20px;
    background-color: #4caf50;
    color: white;
    border: none;
    border-radius: 4px;
    cursor: pointer;
    font-size: 16px;
}

button:hover {
    background-color: #45a049;
    transform: scale(1.02);
}
</style>