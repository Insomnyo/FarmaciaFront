<template>
  <div>
    <div class="section-header">
      <div>
        <div class="section-title">PERFUMERÍA</div>
        <div class="section-sub">Catálogo de productos de perfumería</div>
      </div>
      <button class="btn btn-primary btn-sm" @click="$emit('ir-a-registrar')">+ Nuevo</button>
    </div>

    <div class="filter-row">
      <input type="text" placeholder="Buscar por nombre, código..." v-model="search">
      <select v-model="filterEstado">
        <option value="">Todos los estados</option>
        <option value="ok">Stock normal</option>
        <option value="bajo">Stock bajo</option>
        <option value="agotado">Agotado</option>
      </select>
    </div>

    <div class="card" style="padding:0;overflow:hidden;">
      <div class="table-wrap">
        <table>
          <thead>
            <tr><th>Código</th><th>Nombre</th><th>Marca</th><th>Stock</th><th>Vencimiento</th><th>Estado</th><th>Acciones</th></tr>
          </thead>
          <tbody>
            <tr v-if="productosFiltrados.length === 0">
              <td colspan="7"><div class="empty">Sin resultados</div></td>
            </tr>
            <tr v-for="p in productosFiltrados" :key="p.id">
              <td><code style="font-size:11px;color:var(--orange)">{{ p.codigo }}</code></td>
              <td><b style="font-weight:500">{{ p.nombre }}</b><br><span style="font-size:11px;color:var(--text2)">{{ p.descripcion }}</span></td>
              <td style="color:var(--text2)">{{ p.marca }}</td>
              <td>
                {{ p.stock }} uds.
                <div class="stock-bar" style="margin-top:4px">
                  <div class="stock-fill" :class="getBarCls(p)" :style="{ width: Math.min(100, Math.round(p.stock / (p.stock_min || 1) * 100)) + '%' }"></div>
                </div>
              </td>
              <td style="font-size:12px">{{ p.vencimiento || 'Sin vencimiento' }}</td>
              <td>
                <span class="badge" :class="getEstadoStock(p).cls">{{ getEstadoStock(p).label }}</span>
                <span v-if="p.vencimiento" class="badge" :class="getEstadoVenc(getDiasVenc(p.vencimiento)).cls" style="margin-top:4px;display:block;width:fit-content">{{ getEstadoVenc(getDiasVenc(p.vencimiento)).label }}</span>
              </td>
              <td style="display:flex;gap:6px;flex-wrap:wrap;">
                <button class="btn btn-secondary btn-sm" @click="abrirEdicion(p)">Editar</button>
                <button class="btn btn-danger btn-sm" @click="$emit('eliminar', p.id)">Eliminar</button>
              </td>
            </tr>
          </tbody>
        </table>
      </div>
    </div>

    <!-- MODAL EDICIÓN -->
    <div v-if="editModal.visible" style="position:fixed;inset:0;background:rgba(0,0,0,0.7);z-index:200;display:flex;align-items:center;justify-content:center;">
      <div style="background:var(--bg2);border:1px solid var(--border-o);border-radius:12px;padding:2rem;width:100%;max-width:560px;max-height:90vh;overflow-y:auto;">
        <div style="font-family:'Rajdhani',sans-serif;font-size:18px;font-weight:600;color:var(--orange);letter-spacing:2px;margin-bottom:1.5rem;">EDITAR PRODUCTO</div>
        <div class="form-grid">
          <div class="form-group">
            <label>Código de barras</label>
            <input type="text" v-model="editModal.data.codigo">
          </div>
          <div class="form-group">
            <label>Nombre *</label>
            <input type="text" v-model="editModal.data.nombre">
          </div>
          <div class="form-group">
            <label>Marca</label>
            <input type="text" v-model="editModal.data.marca">
          </div>
          <div class="form-group">
            <label>Descripción</label>
            <input type="text" v-model="editModal.data.descripcion">
          </div>
          <div class="form-group">
            <label>Precio ($)</label>
            <input type="number" v-model="editModal.data.precio" min="0" step="0.01">
          </div>
          <div class="form-group">
            <label>Stock mínimo</label>
            <input type="number" v-model="editModal.data.stock_min" min="0">
          </div>
          <div class="form-group">
            <label>Fecha de vencimiento (opcional)</label>
            <input type="date" v-model="editModal.data.vencimiento">
          </div>
          <div class="form-group">
            <label>Categoría</label>
            <select v-model="editModal.data.categoria">
              <option value="">Seleccionar...</option>
              <option>Higiene personal</option>
              <option>Pañales</option>
              <option>Cosmética</option>
              <option>Cuidado bucal</option>
              <option>Cuidado del cabello</option>
              <option>Otros</option>
            </select>
          </div>
        </div>
        <div class="btn-row">
          <button class="btn btn-primary" @click="guardarEdicion">Guardar cambios</button>
          <button class="btn btn-secondary" @click="editModal.visible = false">Cancelar</button>
        </div>
      </div>
    </div>
  </div>
</template>

<script>
export default {
  name: 'SeccionPerfumeria',
  props: { perfumeria: Array },
  emits: ['eliminar', 'editar', 'ir-a-registrar'],
  data() {
    return {
      search: '',
      filterEstado: '',
      editModal: { visible: false, data: {} },
    }
  },
  computed: {
    productosFiltrados() {
      return this.perfumeria.filter(p => {
        const q = this.search.toLowerCase()
        const match = p.nombre.toLowerCase().includes(q) || p.codigo.includes(q) || (p.marca || '').toLowerCase().includes(q)
        const est = this.getEstadoStock(p)
        const estMatch = !this.filterEstado ||
          (this.filterEstado === 'ok' && est.label === 'Normal') ||
          (this.filterEstado === 'bajo' && est.label === 'Stock bajo') ||
          (this.filterEstado === 'agotado' && est.label === 'Agotado')
        return match && estMatch
      })
    },
  },
  methods: {
    getDiasVenc(fecha) {
      if (!fecha) return null
      const hoy = new Date(); hoy.setHours(0, 0, 0, 0)
      return Math.ceil((new Date(fecha) - hoy) / (1000 * 60 * 60 * 24))
    },
    getEstadoStock(p) {
      if (p.stock === 0) return { label: 'Agotado', cls: 'badge-danger' }
      if (p.stock <= p.stock_min) return { label: 'Stock bajo', cls: 'badge-warn' }
      return { label: 'Normal', cls: 'badge-ok' }
    },
    getEstadoVenc(dias) {
      if (dias === null) return { label: 'Sin vencimiento', cls: 'badge-ok' }
      if (dias < 0) return { label: 'Vencido', cls: 'badge-danger' }
      if (dias <= 30) return { label: 'Crítico', cls: 'badge-danger' }
      if (dias <= 90) return { label: 'Próximo', cls: 'badge-warn' }
      return { label: 'Vigente', cls: 'badge-ok' }
    },
    getBarCls(p) {
      const pct = p.stock_min > 0 ? Math.round(p.stock / p.stock_min * 100) : 100
      return p.stock === 0 ? 'low' : pct < 50 ? 'low' : pct < 100 ? 'mid' : 'high'
    },
    abrirEdicion(p) {
      this.editModal.data = { ...p }
      this.editModal.visible = true
    },
    guardarEdicion() {
      this.$emit('editar', { ...this.editModal.data })
      this.editModal.visible = false
    },
  },
}
</script>
