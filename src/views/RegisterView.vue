<script setup>
import { ref } from 'vue';
import { useRouter } from 'vue-router';
import usersData from '@/users.json';

const router = useRouter();
const username = ref('');
const password = ref('');
const confirmPassword = ref('');
const errorMessage = ref('');

function submit() {
    if (password.value !== confirmPassword.value) {
        errorMessage.value = "Les mots de passe ne correspondent pas.";
        return;
    }

    let allUsers = JSON.parse(localStorage.getItem('users')) || usersData.users;

    const userExists = allUsers.find(
        u => u.username === username.value
    );

    if (userExists) {
        errorMessage.value = "Ce nom d'utilisateur est déjà pris.";
        return;
    }

    const newUser = {
        id: allUsers.length > 0 ? Math.max(...allUsers.map(u => u.id)) + 1 : 1,
        username: username.value,
        password: password.value
    };
    allUsers.push(newUser);

    localStorage.setItem('users', JSON.stringify(allUsers));

    alert('Inscription réussie ! Vous pouvez maintenant vous connecter.');
    router.push({ name: 'Login' });
}
</script>

<template>
    <div class="register-container">
        <h1>Inscrivez-vous</h1>
        <form @submit.prevent="submit">
            <div class="forinput">
                <label for="username">Nom d'utilisateur</label>
                <input type="text" id="username" v-model="username" required>

                <label for="password">Mot de passe</label>
                <input type="password" id="password" v-model="password" required>

                <label for="confirm-password">Confirmez le mot de passe</label>
                <input type="password" id="confirm-password" v-model="confirmPassword" required>
            </div>

            <p v-if="errorMessage" class="error">{{ errorMessage }}</p>

            <button type="submit">S'inscrire</button>
        </form>
    </div>
    <div>
        <p>Vous disposez déjà d'un compte ?
            <router-link to="/login">Connectez-vous</router-link>
        </p>
    </div>
</template>

<style scoped>
.register-container {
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