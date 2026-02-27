<template>
  <main class="app">
    <h1>FrontTech | Vue</h1>
    <UsuarioDashboard />
  </main>
</template>

<script>
import UsuarioDashboard from './components/UsuarioDashboard.vue'

export default {
  name: 'App',
  components: { UsuarioDashboard }
}
</script>

<style>
body {
  margin: 0;
  background-color: #f4f8f5;
}

.app {
  font-family: 'Segoe UI', sans-serif;
  padding: 60px 20px;
  display: flex;
  flex-direction: column;
  align-items: center;
}

h1 {
  color: #4a7c59;
  font-weight: 400;
  margin-bottom: 40px;
}
</style>