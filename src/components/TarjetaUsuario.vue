<template>
  <section class="card">
    <p class="name">{{ nombre }}</p>
    <p class="count">Contador: <strong>{{ contador }}</strong></p>

    <button class="btn" @click="emitReset">
      Reset
    </button>
  </section>
</template>

<script>
export default {
  name: 'TarjetaUsuario',
  props: {
    nombre: {
      type: String,
      required: true
    },
    contador: {
      type: Number,
      required: true
    }
  },
  methods: {
    emitReset() {
      this.$emit('reset')
    }
  }
}
</script>

<style scoped>
.card {
  margin-top: 18px;
  padding: 16px;
  border-radius: 12px;
  border: 1px solid #d9f2df;
  background-color: #f9fcfa;
  text-align: center;
}

.name {
  margin: 0;
  color: #2e4f3e;
  font-weight: 500;
  font-size: 16px;
}

.count {
  margin: 10px 0 14px 0;
  color: #5f8f6f;
  font-weight: 300;
}

.btn {
  background-color: transparent;
  border: 1px solid #a5d6a7;
  color: #2e4f3e;
  padding: 7px 14px;
  border-radius: 20px;
  cursor: pointer;
  transition: background-color 0.2s ease;
}

.btn:hover {
  background-color: #e7f5ea;
}
</style>