<template>
  <section class="dashboard">
    <h2>Bienvenido, ingrese su nombre y confirme su reserva</h2>

    <div class="field">
      <label>Nombre:</label>
      <input v-model="nombre" type="text" placeholder="Escribe tu nombre" />
    </div>

    <p class="saludo">
      Hola, <strong>{{ nombre }}</strong>
    </p>

    <p class="contador">
      Contador: <strong>{{ contador }}</strong>
    </p>

    <button @click="incrementar">Reservar</button>
  </section>

  <TarjetaUsuario :nombre="nombre" :contador="contador" @reset="reiniciar" />
</template>

<script>
import TarjetaUsuario from "./TarjetaUsuario.vue";

export default {
  name: "UsuarioDashboard",
  components: { TarjetaUsuario },
  data() {
    return {
      nombre: "",
      contador: 0,
    }
  },
  methods: {
    incrementar() {
      this.contador++
    },
    reiniciar() {
      this.contador = 0
    }
  }
}
</script>

<style scoped>
.dashboard {
  background-color: #ffffff;
  padding: 30px;
  border-radius: 14px;
  width: 420px;
  box-shadow: 0 8px 25px rgba(0, 0, 0, 0.05);
}

h2 {
  font-weight: 400;
  color: #5f8f6f;
  margin-bottom: 25px;
  text-align: center;
}

.field {
  display: flex;
  align-items: center;
  gap: 12px;
  margin-bottom: 20px;
}

label {
  color: #6fa685;
  font-size: 14px;
  min-width: 60px;
}

input {
  flex: 1;
  padding: 8px 10px;
  border: 1px solid #d8e6dc;
  border-radius: 8px;
  background-color: #f9fcfa;
  outline: none;
  transition: all 0.2s ease;
  color: #2e4f3e;
}

input::placeholder {
  color: #9bb9a5;
}

input:focus {
  border-color: #a5d6a7;
  background-color: #ffffff;
}

.saludo {
  text-align: center;
  color: #6fa685;
  margin: 15px 0;
  font-weight: 300;
}

.contador {
  text-align: center;
  color: #5f8f6f;
  font-weight: 300;
}

strong {
  color: #2e4f3e;
  font-weight: 500;
}

button {
  display: block;
  margin: 20px auto 0 auto;
  background-color: #a5d6a7;
  color: #2e4f3e;
  border: none;
  padding: 8px 18px;
  border-radius: 20px;
  font-size: 14px;
  cursor: pointer;
  transition: background-color 0.2s ease;
}

button:hover {
  background-color: #81c784;
}
</style>
