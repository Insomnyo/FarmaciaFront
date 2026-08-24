<template>
  <div class="login-wrap">
    <div class="login-card">

      <!-- Logo -->
      <div style="text-align:center;margin-bottom:2rem;">
        <div class="logo" style="justify-content:center;font-size:32px;">
          <span class="logo-dot"></span>Farmacia
        </div>
        <div class="logo-sub" style="text-align:center;margin-top:4px;">GESTIÓN DE STOCK</div>
      </div>

      <div class="card-title">INICIAR SESIÓN</div>

      <!-- Mensaje de error -->
      <div v-if="error" class="alert-box" style="margin-bottom:1rem;">
        ⚠ {{ error }}
      </div>

      <!-- Formulario -->
      <div class="form-group" style="margin-bottom:1rem;">
        <label>Usuario</label>
        <input
          type="text"
          v-model="form.usuario"
          placeholder="Ingresá tu usuario"
          @keyup.enter="iniciarSesion"
          :disabled="cargando"
          autocomplete="username"
        >
      </div>

      <div class="form-group" style="margin-bottom:1.5rem;">
        <label>Contraseña</label>
        <input
          :type="mostrarPassword ? 'text' : 'password'"
          v-model="form.password"
          placeholder="Ingresá tu contraseña"
          @keyup.enter="iniciarSesion"
          :disabled="cargando"
          autocomplete="current-password"
        >
        <span
          style="font-size:11px;color:var(--text2);cursor:pointer;margin-top:4px;display:inline-block;"
          @click="mostrarPassword = !mostrarPassword"
        >
          {{ mostrarPassword ? 'Ocultar contraseña' : 'Mostrar contraseña' }}
        </span>
      </div>

      <button
        class="btn btn-primary"
        style="width:100%;justify-content:center;padding:12px;"
        @click="iniciarSesion"
        :disabled="cargando"
      >
        {{ cargando ? 'Ingresando...' : 'Ingresar' }}
      </button>

      <p style="text-align:center;color:var(--text3);font-size:12px;margin-top:1.5rem;">
        Sistema de Gestión de Farmacia · FAR.0.3
      </p>

    </div>
  </div>
</template>

<script>
export default {
  name: 'SeccionLogin',
  emits: ['login-exitoso'],
  data() {
    return {
      form: { usuario: '', password: '' },
      error: '',
      cargando: false,
      mostrarPassword: false,
    }
  },
  methods: {
    async iniciarSesion() {
      this.error = ''

      if (!this.form.usuario || !this.form.password) {
        this.error = 'Completá usuario y contraseña'
        return
      }

      this.cargando = true
      try {
        const res = await fetch('http://localhost:3000/api/auth/login', {
          method: 'POST',
          headers: { 'Content-Type': 'application/json' },
          body: JSON.stringify(this.form),
        })

        const data = await res.json()

        if (!res.ok) {
          this.error = data.error || 'Error al iniciar sesión'
          return
        }

        // Guarda el token en sessionStorage (dura hasta cerrar el navegador)
        sessionStorage.setItem('token', data.token)
        sessionStorage.setItem('nombre', data.nombre)
        sessionStorage.setItem('usuario', data.usuario)

        // Avisa a App.vue que el login fue exitoso
        this.$emit('login-exitoso', {
          token:   data.token,
          nombre:  data.nombre,
          usuario: data.usuario,
        })

      } catch (err) {
        this.error = 'No se pudo conectar con el servidor'
        console.error(err)
      } finally {
        this.cargando = false
      }
    },
  },
}
</script>

<style scoped>
.login-wrap {
  min-height: 100vh;
  display: flex;
  align-items: center;
  justify-content: center;
  background: var(--bg);
  padding: 1rem;
}

.login-card {
  background: var(--bg2);
  border: 1px solid var(--border-o);
  border-radius: 14px;
  padding: 2.5rem;
  width: 100%;
  max-width: 420px;
}
</style>
