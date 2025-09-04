<template>
  <div id="app">
    <h1 class="text-center text-primary mb-4">Entrega Semana 1 - Vue.js</h1>

    <!-- Input para el nombre -->
    <div class="mb-3">
      <label for="nombre" class="form-label">Escribe tu nombre:</label>
      <input
        id="nombre"
        v-model="nombre"
        type="text"
        placeholder="Ejemplo: Wilito"
        class="form-control custom-input"
      />
    </div>

    <!-- Mensajes -->
    <div class="alert alert-info">
      <p><strong>Con propiedad computada:</strong> {{ mensajeBienvenida }}</p>
    </div>
    <div class="alert alert-secondary">
      <p><strong>Con método:</strong> {{ obtenerMensaje() }}</p>
    </div>
  </div>
</template>

<script>
export default {
  name: 'App',
  data() {
    return {
      nombre: '',
    }
  },
  computed: {
    mensajeBienvenida() {
      return this.nombre ? `¡Bienvenido, ${this.nombre}!` : 'Escribe tu nombre para saludarte.'
    },
  },
  methods: {
    obtenerMensaje() {
      return this.nombre ? `¡Bienvenido, ${this.nombre}!` : 'Escribe tu nombre para saludarte.'
    },
  },
}
</script>
