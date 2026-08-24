<template>
  <div>
    <div class="header">
      <div>
        <div class="logo"><span class="logo-dot"></span>Farmacia</div>
        <div class="logo-sub">GESTIÓN DE STOCK</div>
      </div>
      <div class="header-right">
        <span class="header-badge">CÓDIGO DE BARRAS</span>
        <span class="clock">{{ horaActual }}</span>
        <span style="color:var(--text2);font-size:13px;">{{ nombreUsuario }}</span>
        <button class="btn btn-danger btn-sm" @click="$emit('cerrar-sesion')">Cerrar sesión</button>
      </div>
    </div>

    <nav class="nav">
      <button class="nav-btn" :class="{ active: seccionActiva === 'dashboard' }"    @click="$emit('cambiar-seccion', 'dashboard')">Dashboard</button>
      <button class="nav-btn" :class="{ active: seccionActiva === 'medicamentos' }" @click="$emit('cambiar-seccion', 'medicamentos')">Medicamentos</button>
      <button class="nav-btn" :class="{ active: seccionActiva === 'perfumeria' }"   @click="$emit('cambiar-seccion', 'perfumeria')">Perfumería</button>
      <button class="nav-btn" :class="{ active: seccionActiva === 'movimientos' }"  @click="$emit('cambiar-seccion', 'movimientos')">Movimientos</button>
      <button class="nav-btn" :class="{ active: seccionActiva === 'vencimientos' }" @click="$emit('cambiar-seccion', 'vencimientos')">Vencimientos</button>
      <button class="nav-btn" :class="{ active: seccionActiva === 'registrar' }"    @click="$emit('cambiar-seccion', 'registrar')">+ Registrar</button>
    </nav>
  </div>
</template>

<script>
export default {
  name: 'AppHeader',
  props: {
    horaActual:    String,
    seccionActiva: String,
    nombreUsuario: String,
  },
  emits: ['cambiar-seccion', 'cerrar-sesion'],
}
</script>
