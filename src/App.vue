<template>
  <div class="app">

    <!-- Si no hay sesión, muestra el login -->
    <SeccionLogin
      v-if="!sesionActiva"
      @login-exitoso="onLoginExitoso"
    />

    <!-- Si hay sesión, muestra el sistema completo -->
    <template v-else>

      <AppHeader
        :horaActual="horaActual"
        :seccionActiva="seccionActiva"
        :nombreUsuario="nombreUsuario"
        @cambiar-seccion="showSection"
        @cerrar-sesion="cerrarSesion"
      />

      <main class="main">
        <div v-if="cargando" class="empty">Cargando datos del servidor...</div>
        <div v-else-if="errorConexion" class="alert-box">
          ⚠ No se pudo conectar con el servidor ({{ API_URL }}). Verificá que el backend y MySQL estén corriendo.
        </div>

        <template v-else>
          <SeccionDashboard
            v-if="seccionActiva === 'dashboard'"
            :medicamentos="medicamentos"
            :perfumeria="perfumeria"
            :ingresos="ingresos"
            :egresos="egresos"
            :ingresosPerfumeria="ingresosPerfumeria"
            :egresosPerfumeria="egresosPerfumeria"
          />
          <SeccionMedicamentos
            v-if="seccionActiva === 'medicamentos'"
            :medicamentos="medicamentos"
            @eliminar="eliminarMed"
            @editar="guardarEdicionMed"
            @ir-a-registrar="showSection('registrar')"
          />
          <SeccionPerfumeria
            v-if="seccionActiva === 'perfumeria'"
            :perfumeria="perfumeria"
            @eliminar="eliminarPerf"
            @editar="guardarEdicionPerf"
            @ir-a-registrar="showSection('registrar')"
          />
          <SeccionMovimientos
            v-if="seccionActiva === 'movimientos'"
            :medicamentos="medicamentos"
            :perfumeria="perfumeria"
            :ingresos="ingresos"
            :egresos="egresos"
            :ingresosPerfumeria="ingresosPerfumeria"
            :egresosPerfumeria="egresosPerfumeria"
            :nombreUsuario="nombreUsuario"
            @confirmar-compra="confirmarCompra"
            @confirmar-venta="confirmarVenta"
            @confirmar-compra-perf="confirmarCompraPerf"
            @confirmar-venta-perf="confirmarVentaPerf"
            @toast="showToast"
          />
          <SeccionVencimientos
            v-if="seccionActiva === 'vencimientos'"
            :medicamentos="medicamentos"
            :perfumeria="perfumeria"
          />
          <SeccionRegistrar
            v-if="seccionActiva === 'registrar'"
            :medicamentos="medicamentos"
            :perfumeria="perfumeria"
            @registrar-med="agregarMedicamento"
            @registrar-perf="agregarPerfumeria"
            @toast="showToast"
          />
        </template>
      </main>

      <div class="toast" :class="{ show: toastVisible }">{{ toastMsg }}</div>

    </template>
  </div>
</template>

<script>
import SeccionLogin      from './components/SeccionLogin.vue'
import AppHeader         from './components/AppHeader.vue'
import SeccionDashboard  from './components/SeccionDashboard.vue'
import SeccionMedicamentos from './components/SeccionMedicamentos.vue'
import SeccionPerfumeria from './components/SeccionPerfumeria.vue'
import SeccionMovimientos from './components/SeccionMovimientos.vue'
import SeccionVencimientos from './components/SeccionVencimientos.vue'
import SeccionRegistrar  from './components/SeccionRegistrar.vue'

const API_URL = 'http://localhost:3000/api'

export default {
  name: 'App',
  components: {
    SeccionLogin, AppHeader, SeccionDashboard, SeccionMedicamentos,
    SeccionPerfumeria, SeccionMovimientos, SeccionVencimientos, SeccionRegistrar,
  },
  data() {
    return {
      API_URL,
      sesionActiva:  false,
      nombreUsuario: '',
      token:         '',
      seccionActiva: 'dashboard',
      horaActual:    '--:--',
      toastMsg:      '',
      toastVisible:  false,
      cargando:      true,
      errorConexion: false,
      medicamentos:         [],
      perfumeria:           [],
      ingresos:             [],
      egresos:              [],
      ingresosPerfumeria:   [],
      egresosPerfumeria:    [],
      // ESP32 Scanner
      esp32Ws:               null,
      esp32Ip:               '192.168.X.X',
      ultimoCodigoEscaneado: '',
    }
  },
  methods: {
    // ── Sesión ──────────────────────────────────────────────────
    onLoginExitoso(data) {
      this.token         = data.token
      this.nombreUsuario = data.nombre
      this.sesionActiva  = true
      this.cargarDatos()
    },

    cerrarSesion() {
      sessionStorage.removeItem('token')
      sessionStorage.removeItem('nombre')
      sessionStorage.removeItem('usuario')
      this.token         = ''
      this.nombreUsuario = ''
      this.sesionActiva  = false
      this.medicamentos  = []
      this.perfumeria    = []
      this.ingresos      = []
      this.egresos       = []
      this.ingresosPerfumeria  = []
      this.egresosPerfumeria   = []
    },

    // ── Headers con token para todos los fetch ──────────────────
    authHeaders() {
      return {
        'Content-Type':  'application/json',
        'Authorization': `Bearer ${this.token}`,
      }
    },

    showSection(id) { this.seccionActiva = id },

    showToast(msg) {
      this.toastMsg     = msg
      this.toastVisible = true
      setTimeout(() => { this.toastVisible = false }, 3000)
    },

    // ── Carga inicial ───────────────────────────────────────────
    async cargarDatos() {
      this.cargando      = true
      this.errorConexion = false
      try {
        const headers = { 'Authorization': `Bearer ${this.token}` }
        const [rMed, rPerf, rIng, rEgr, rIngP, rEgrP] = await Promise.all([
          fetch(`${API_URL}/medicamentos`,                  { headers }),
          fetch(`${API_URL}/perfumeria`,                    { headers }),
          fetch(`${API_URL}/historial-ingresos`,            { headers }),
          fetch(`${API_URL}/historial-egresos`,             { headers }),
          fetch(`${API_URL}/historial-ingresos-perfumeria`, { headers }),
          fetch(`${API_URL}/historial-egresos-perfumeria`,  { headers }),
        ])
        if (!rMed.ok || !rPerf.ok || !rIng.ok || !rEgr.ok || !rIngP.ok || !rEgrP.ok)
          throw new Error('Error del servidor')
        this.medicamentos       = await rMed.json()
        this.perfumeria         = await rPerf.json()
        this.ingresos           = await rIng.json()
        this.egresos            = await rEgr.json()
        this.ingresosPerfumeria = await rIngP.json()
        this.egresosPerfumeria  = await rEgrP.json()
      } catch (err) {
        console.error(err)
        this.errorConexion = true
      } finally {
        this.cargando = false
      }
    },

    // ── Medicamentos ────────────────────────────────────────────
    async agregarMedicamento(med) {
      try {
        const res  = await fetch(`${API_URL}/medicamentos`, { method: 'POST', headers: this.authHeaders(), body: JSON.stringify(med) })
        const data = await res.json()
        if (!res.ok) { this.showToast(data.error || 'Error al registrar'); return }
        this.medicamentos.push(data)
        this.showToast('Medicamento registrado correctamente')
      } catch { this.showToast('No se pudo conectar con el servidor') }
    },
    async eliminarMed(id) {
      if (!confirm('¿Eliminar este medicamento?')) return
      try {
        const res  = await fetch(`${API_URL}/medicamentos/${id}`, { method: 'DELETE', headers: this.authHeaders() })
        const data = await res.json()
        if (!res.ok) { this.showToast(data.error || 'Error al eliminar'); return }
        this.medicamentos = this.medicamentos.filter(m => m.id !== id)
        this.showToast('Medicamento eliminado')
      } catch { this.showToast('No se pudo conectar con el servidor') }
    },
    async guardarEdicionMed(data) {
      try {
        const res        = await fetch(`${API_URL}/medicamentos/${data.id}`, { method: 'PUT', headers: this.authHeaders(), body: JSON.stringify(data) })
        const actualizado = await res.json()
        if (!res.ok) { this.showToast(actualizado.error || 'Error al actualizar'); return }
        const idx = this.medicamentos.findIndex(m => m.id === data.id)
        if (idx !== -1) this.medicamentos[idx] = actualizado
        this.showToast('Medicamento actualizado correctamente')
      } catch { this.showToast('No se pudo conectar con el servidor') }
    },

    // ── Perfumería ──────────────────────────────────────────────
    async agregarPerfumeria(prod) {
      try {
        const res  = await fetch(`${API_URL}/perfumeria`, { method: 'POST', headers: this.authHeaders(), body: JSON.stringify(prod) })
        const data = await res.json()
        if (!res.ok) { this.showToast(data.error || 'Error al registrar'); return }
        this.perfumeria.push(data)
        this.showToast('Producto de perfumería registrado correctamente')
      } catch { this.showToast('No se pudo conectar con el servidor') }
    },
    async eliminarPerf(id) {
      if (!confirm('¿Eliminar este producto?')) return
      try {
        const res  = await fetch(`${API_URL}/perfumeria/${id}`, { method: 'DELETE', headers: this.authHeaders() })
        const data = await res.json()
        if (!res.ok) { this.showToast(data.error || 'Error al eliminar'); return }
        this.perfumeria = this.perfumeria.filter(p => p.id !== id)
        this.showToast('Producto eliminado')
      } catch { this.showToast('No se pudo conectar con el servidor') }
    },
    async guardarEdicionPerf(data) {
      try {
        const res        = await fetch(`${API_URL}/perfumeria/${data.id}`, { method: 'PUT', headers: this.authHeaders(), body: JSON.stringify(data) })
        const actualizado = await res.json()
        if (!res.ok) { this.showToast(actualizado.error || 'Error al actualizar'); return }
        const idx = this.perfumeria.findIndex(p => p.id === data.id)
        if (idx !== -1) this.perfumeria[idx] = actualizado
        this.showToast('Producto actualizado correctamente')
      } catch { this.showToast('No se pudo conectar con el servidor') }
    },

    // ── Compras medicamentos ────────────────────────────────────
    async confirmarCompra(comp) {
      try {
        const res  = await fetch(`${API_URL}/compras`, { method: 'POST', headers: this.authHeaders(), body: JSON.stringify(comp) })
        const data = await res.json()
        if (!res.ok) { this.showToast(data.error || 'Error al confirmar'); return }
        this.showToast(data.mensaje)
        await this.cargarDatos()
      } catch { this.showToast('No se pudo conectar con el servidor') }
    },

    // ── Ventas medicamentos ─────────────────────────────────────
    async confirmarVenta(venta) {
      try {
        const res  = await fetch(`${API_URL}/ventas`, { method: 'POST', headers: this.authHeaders(), body: JSON.stringify(venta) })
        const data = await res.json()
        if (!res.ok) { this.showToast(data.error || 'Error al confirmar'); return }
        this.showToast(data.mensaje)
        await this.cargarDatos()
      } catch { this.showToast('No se pudo conectar con el servidor') }
    },

    // ── Compras perfumería ──────────────────────────────────────
    async confirmarCompraPerf(comp) {
      try {
        const res  = await fetch(`${API_URL}/movimientos-perfumeria/compras`, { method: 'POST', headers: this.authHeaders(), body: JSON.stringify(comp) })
        const data = await res.json()
        if (!res.ok) { this.showToast(data.error || 'Error al confirmar'); return }
        this.showToast(data.mensaje)
        await this.cargarDatos()
      } catch { this.showToast('No se pudo conectar con el servidor') }
    },

    // ── Ventas perfumería ───────────────────────────────────────
    async confirmarVentaPerf(venta) {
      try {
        const res  = await fetch(`${API_URL}/movimientos-perfumeria/ventas`, { method: 'POST', headers: this.authHeaders(), body: JSON.stringify(venta) })
        const data = await res.json()
        if (!res.ok) { this.showToast(data.error || 'Error al confirmar'); return }
        this.showToast(data.mensaje)
        await this.cargarDatos()
      } catch { this.showToast('No se pudo conectar con el servidor') }
    },

    // ── ESP32 Scanner ───────────────────────────────────────────
    conectarEsp32Scanner() {
      const url = `ws://${this.esp32Ip}/ws`
      this.esp32Ws = new WebSocket(url)
      this.esp32Ws.onopen    = () => { this.showToast('Lector BR-400 inalámbrico conectado ✓') }
      this.esp32Ws.onmessage = (event) => {
        try {
          const data = JSON.parse(event.data)
          if (data.tipo === 'barcode' && data.codigo) {
            this.ultimoCodigoEscaneado = data.codigo
          }
        } catch (e) { console.error('Error del scanner:', e) }
      }
      this.esp32Ws.onclose = () => { setTimeout(() => this.conectarEsp32Scanner(), 5000) }
    },

    updateClock() {
      this.horaActual = new Date().toLocaleTimeString('es-AR', { hour: '2-digit', minute: '2-digit', second: '2-digit' })
    },
  },

  mounted() {
    this.updateClock()
    setInterval(this.updateClock, 1000)
    this.conectarEsp32Scanner()

    // Verifica si ya había una sesión activa (por si recarga la página)
    const token   = sessionStorage.getItem('token')
    const nombre  = sessionStorage.getItem('nombre')
    if (token && nombre) {
      this.token         = token
      this.nombreUsuario = nombre
      this.sesionActiva  = true
      this.cargarDatos()
    }
  },
}
</script>

<style>
@import url('https://fonts.googleapis.com/css2?family=Rajdhani:wght@400;500;600;700&family=DM+Sans:wght@300;400;500&display=swap');
* { box-sizing: border-box; margin: 0; padding: 0; }
:root {
  --bg: #0a0a0a; --bg2: #111111; --bg3: #181818; --bg4: #222222;
  --orange: #FF6B00; --orange2: #FF8C33;
  --border: #2a2a2a; --border-o: rgba(255,107,0,0.3);
  --text: #f0f0f0; --text2: #aaa; --text3: #666;
  --green: #22c55e; --red: #ef4444; --yellow: #eab308;
}
body { background: var(--bg); color: var(--text); font-family: 'DM Sans', sans-serif; min-height: 100vh; }
.app { display: flex; flex-direction: column; min-height: 100vh; }
.header { background: var(--bg2); border-bottom: 1px solid var(--border-o); padding: 0 2rem; display: flex; align-items: center; justify-content: space-between; height: 64px; position: sticky; top: 0; z-index: 100; }
.logo { font-family: 'Rajdhani', sans-serif; font-size: 28px; font-weight: 700; color: var(--orange); letter-spacing: 4px; display: flex; align-items: center; gap: 10px; }
.logo-dot { width: 8px; height: 8px; background: var(--orange); border-radius: 50%; }
.logo-sub { font-size: 10px; color: var(--text2); letter-spacing: 2px; margin-top: -4px; }
.header-right { display: flex; align-items: center; gap: 16px; }
.header-badge { background: rgba(255,107,0,0.1); border: 1px solid var(--border-o); color: var(--orange); font-size: 11px; padding: 4px 10px; border-radius: 4px; letter-spacing: 1px; }
.clock { color: var(--text2); font-size: 13px; font-family: 'Rajdhani', sans-serif; letter-spacing: 1px; }
.nav { background: var(--bg2); border-bottom: 1px solid var(--border); display: flex; padding: 0 2rem; gap: 4px; flex-wrap: wrap; }
.nav-btn { background: none; border: none; color: var(--text2); padding: 14px 20px; cursor: pointer; font-size: 13px; font-family: 'DM Sans', sans-serif; border-bottom: 2px solid transparent; transition: all 0.2s; }
.nav-btn:hover { color: var(--text); }
.nav-btn.active { color: var(--orange); border-bottom-color: var(--orange); }
.main { padding: 2rem; flex: 1; }
.stats { display: grid; grid-template-columns: repeat(auto-fit, minmax(160px, 1fr)); gap: 12px; margin-bottom: 2rem; }
.stat { background: var(--bg2); border: 1px solid var(--border); border-radius: 8px; padding: 1rem 1.25rem; position: relative; overflow: hidden; }
.stat::before { content: ''; position: absolute; top: 0; left: 0; right: 0; height: 2px; background: var(--orange); }
.stat.danger::before { background: var(--red); }
.stat.warn::before { background: var(--yellow); }
.stat.ok::before { background: var(--green); }
.stat-label { font-size: 11px; color: var(--text3); letter-spacing: 1px; text-transform: uppercase; margin-bottom: 8px; }
.stat-value { font-size: 26px; font-weight: 500; font-family: 'Rajdhani', sans-serif; }
.stat-sub { font-size: 11px; color: var(--text2); margin-top: 4px; }
.card { background: var(--bg2); border: 1px solid var(--border); border-radius: 10px; padding: 1.5rem; margin-bottom: 1.5rem; }
.card-title { font-family: 'Rajdhani', sans-serif; font-size: 16px; font-weight: 600; color: var(--orange); letter-spacing: 2px; text-transform: uppercase; margin-bottom: 1.5rem; }
.form-grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(200px, 1fr)); gap: 16px; }
.form-group { display: flex; flex-direction: column; gap: 6px; }
.form-group label { font-size: 12px; color: var(--text2); }
.form-group input, .form-group select { background: var(--bg3); border: 1px solid var(--border); color: var(--text); padding: 10px 12px; border-radius: 6px; font-size: 14px; font-family: 'DM Sans', sans-serif; outline: none; transition: border 0.2s; }
.form-group input:focus, .form-group select:focus { border-color: var(--border-o); }
.form-group select option { background: var(--bg3); }
.btn { border: none; cursor: pointer; font-family: 'DM Sans', sans-serif; font-size: 13px; font-weight: 500; padding: 10px 20px; border-radius: 6px; transition: all 0.2s; display: inline-flex; align-items: center; gap: 8px; }
.btn-primary { background: var(--orange); color: #000; }
.btn-primary:hover { background: var(--orange2); }
.btn-primary:disabled { opacity: 0.6; cursor: not-allowed; }
.btn-secondary { background: transparent; color: var(--orange); border: 1px solid var(--border-o); }
.btn-secondary:hover { background: rgba(255,107,0,0.08); }
.btn-danger { background: transparent; color: var(--red); border: 1px solid rgba(239,68,68,0.3); }
.btn-danger:hover { background: rgba(239,68,68,0.08); }
.btn-sm { padding: 6px 12px; font-size: 12px; }
.btn-row { display: flex; gap: 12px; margin-top: 1.5rem; flex-wrap: wrap; }
.table-wrap { overflow-x: auto; }
table { width: 100%; border-collapse: collapse; font-size: 13px; }
thead { background: var(--bg3); }
th { padding: 12px 16px; text-align: left; color: var(--text2); font-weight: 500; font-size: 11px; letter-spacing: 1px; text-transform: uppercase; border-bottom: 1px solid var(--border); }
td { padding: 12px 16px; border-bottom: 1px solid var(--border); color: var(--text); }
tr:last-child td { border-bottom: none; }
tr:hover td { background: rgba(255,255,255,0.02); }
.badge { display: inline-block; padding: 3px 10px; border-radius: 4px; font-size: 11px; font-weight: 500; }
.badge-ok { background: rgba(34,197,94,0.15); color: #22c55e; border: 1px solid rgba(34,197,94,0.2); }
.badge-warn { background: rgba(234,179,8,0.15); color: #eab308; border: 1px solid rgba(234,179,8,0.2); }
.badge-danger { background: rgba(239,68,68,0.15); color: #ef4444; border: 1px solid rgba(239,68,68,0.2); }
.badge-in { background: rgba(34,197,94,0.15); color: #22c55e; border: 1px solid rgba(34,197,94,0.2); }
.badge-out { background: rgba(255,107,0,0.15); color: var(--orange); border: 1px solid var(--border-o); }
.filter-row { display: flex; gap: 12px; margin-bottom: 1.5rem; flex-wrap: wrap; align-items: center; }
.filter-row input, .filter-row select { background: var(--bg3); border: 1px solid var(--border); color: var(--text); padding: 8px 12px; border-radius: 6px; font-size: 13px; font-family: 'DM Sans', sans-serif; outline: none; }
.filter-row input { flex: 1; min-width: 180px; }
.stock-bar { width: 100%; height: 6px; background: var(--bg4); border-radius: 3px; overflow: hidden; }
.stock-fill { height: 100%; border-radius: 3px; transition: width 0.3s; }
.stock-fill.high { background: var(--green); }
.stock-fill.mid { background: var(--yellow); }
.stock-fill.low { background: var(--red); }
.days-ok { color: var(--green); font-weight: 500; }
.days-warn { color: var(--yellow); font-weight: 500; }
.days-danger { color: var(--red); font-weight: 500; }
.alert-box { background: rgba(239,68,68,0.08); border: 1px solid rgba(239,68,68,0.25); border-radius: 8px; padding: 1rem 1.25rem; margin-bottom: 1.5rem; font-size: 13px; color: #f87171; }
.section-header { display: flex; justify-content: space-between; align-items: center; margin-bottom: 1.5rem; flex-wrap: wrap; gap: 12px; }
.section-title { font-family: 'Rajdhani', sans-serif; font-size: 22px; font-weight: 600; letter-spacing: 2px; }
.section-sub { color: var(--text2); font-size: 13px; margin-top: 2px; }
.empty { text-align: center; padding: 2rem; color: var(--text3); }
.toast { position: fixed; bottom: 2rem; right: 2rem; background: var(--bg2); border: 1px solid var(--border-o); color: var(--text); padding: 12px 20px; border-radius: 8px; font-size: 13px; display: none; z-index: 999; }
.toast.show { display: flex; }
</style>
