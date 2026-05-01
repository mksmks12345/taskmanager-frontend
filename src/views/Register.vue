<template>
  <div class="auth-container">
    <div class="auth-box">
      <h2>Регистрация</h2>
      <p class="error" v-if="error">{{ error }}</p>
      <p class="success" v-if="success">{{ success }}</p>
      <input v-model="username" placeholder="Логин" />
      <input v-model="password" type="password" placeholder="Пароль" />
      <button @click="register">Зарегистрироваться</button>
      <p>Уже есть аккаунт? <router-link to="/login">Войти</router-link></p>
    </div>
  </div>
</template>

<script>
import api from '../api/index.js'

export default {
  data() {
    return { username: '', password: '', error: '', success: '' }
  },
  methods: {
    async register() {
      try {
        await api.post('/api/auth/register', {
          username: this.username,
          password: this.password
        })
        this.success = 'Успешно! Теперь войдите.'
        this.error = ''
        setTimeout(() => this.$router.push('/login'), 1500)
      } catch (e) {
        this.error = 'Пользователь уже существует'
      }
    }
  }
}
</script>

<style scoped>
.auth-container {
  display: flex;
  justify-content: center;
  align-items: center;
  height: 100vh;
}
.auth-box {
  background: white;
  padding: 40px;
  border-radius: 12px;
  box-shadow: 0 4px 20px rgba(0,0,0,0.1);
  width: 360px;
  display: flex;
  flex-direction: column;
  gap: 16px;
}
h2 { color: #333; text-align: center; }
input {
  padding: 12px;
  border: 1px solid #ddd;
  border-radius: 8px;
  font-size: 14px;
}
button {
  padding: 12px;
  background: #42b883;
  color: white;
  border: none;
  border-radius: 8px;
  font-size: 16px;
  cursor: pointer;
  font-weight: bold;
}
button:hover { background: #369870; }
.error { color: red; font-size: 14px; }
.success { color: green; font-size: 14px; }
p { text-align: center; font-size: 14px; }
a { color: #42b883; }
</style>