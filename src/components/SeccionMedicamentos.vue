<template>
  <div>
    <div class="section-header">
      <div>
        <div class="section-title">MEDICAMENTOS</div>
        <div class="section-sub">Catálogo de productos registrados</div>
      </div>
      <button class="btn btn-primary btn-sm" @click="$emit('ir-a-registrar')">+ Nuevo</button>
    </div>

    <div class="filter-row">
      <input type="text" placeholder="Buscar por nombre, código..." v-model="searchMed">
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
            <tr>
              <th>Código</th><th>Nombre</th><th>Laboratorio</th><th>Stock</th><th>Vencimiento</th><th>Estado</th><th>Acciones</th>
            </tr>
          </thead>
          <tbody>
            <tr v-if="medicamentosFiltrados.length === 0">
              <td colspan="7"><div class="empty">Sin resultados</div></td>
            </tr>
            <tr v-for="m in medicamentosFiltrados" :key="m.id">
              <td><code style="font-size:11px;color:var(--orange)">{{ m.codigo }}</code></td>
              <td><b style="font-weight:500">{{ m.nombre }}</b><br><span style="font-size:11px;color:var(--text2)">{{ m.presentacion }}</span></td>
              <td style="color:var(--text2)">{{ m.laboratorio }}</td>
              <td>
                {{ m.stock }} uds.
                <div class="stock-bar" style="margin-top:4px">
                  <div class="stock-fill" :class="getBarCls(m)" :style="{ width: Math.min(100, Math.round(m.stock / m.stock_min * 100)) + '%' }"></div>
                </div>
              </td>
              <td style="font-size:12px">{{ m.vencimiento }}</td>
              <td>
                <span class="badge" :class="getEstadoStock(m).cls">{{ getEstadoStock(m).label }}</span><br>
                <span class="badge" :class="getEstadoVenc(getDiasVenc(m.vencimiento)).cls" style="margin-top:4px">{{ getEstadoVenc(getDiasVenc(m.vencimiento)).label }}</span>
              </td>
              <td style="display:flex;gap:6px;flex-wrap:wrap;">
                <button class="btn btn-secondary btn-sm" @click="abrirEdicion(m)">Editar</button>
                <button class="btn btn-danger btn-sm" @click="$emit('eliminar', m.id)">Eliminar</button>
              </td>
            </tr>
          </tbody>
        </table>
      </div>
    </div>

    <!-- MODAL EDICIÓN -->
    <div v-if="editModal.visible" style="position:fixed;inset:0;background:rgba(0,0,0,0.7);z-index:200;display:flex;align-items:center;justify-content:center;">
      <div style="background:var(--bg2);border:1px solid var(--border-o);border-radius:12px;padding:2rem;width:100%;max-width:560px;max-height:90vh;overflow-y:auto;">
        <div style="font-family:'Rajdhani',sans-serif;font-size:18px;font-weight:600;color:var(--orange);letter-spacing:2px;margin-bottom:1.5rem;">EDITAR MEDICAMENTO</div>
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
            <label>Laboratorio</label>
            <input type="text" v-model="editModal.data.laboratorio">
          </div>
          <div class="form-group">
            <label>Presentación</label>
            <input type="text" v-model="editModal.data.presentacion">
          </div>
          <div class="form-group">
            <label>Precio ($)</label>
            <input type="number" v-model="editModal.data.precio" placeholder="0.00" min="0" step="0.01">
          </div>
          <div class="form-group">
            <label>Stock mínimo</label>
            <input type="number" v-model="editModal.data.stock_min" min="0">
          </div>
          <div class="form-group">
            <label>Fecha de vencimiento</label>
            <input type="date" v-model="editModal.data.vencimiento">
          </div>
          <div class="form-group">
            <label>Categoría</label>
            <select v-model="editModal.data.categoria">
              <option value="">Seleccionar...</option>
              <option>Analgésico</option>
              <option>Antibiótico</option>
              <option>Antiinflamatorio</option>
              <option>Antihipertensivo</option>
              <option>Vitamina / Suplemento</option>
              <option>Otro</option>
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
  name: 'SeccionMedicamentos',
  props: {
    medicamentos: Array,
  },
  emits: ['eliminar', 'editar', 'ir-a-registrar'],
  data() {
    return {
      searchMed: '',
      filterEstado: '',
      editModal: { visible: false, data: {} },
    }
  },
  computed: {
    medicamentosFiltrados() {
      return this.medicamentos.filter(m => {
        const q = this.searchMed.toLowerCase()
        const match = m.nombre.toLowerCase().includes(q) || m.codigo.includes(q) || m.laboratorio.toLowerCase().includes(q)
        const est = this.getEstadoStock(m)
        const estMatch = !this.filterEstado ||
          (this.filterEstado === 'ok' && est.label === 'Normal') ||
          (this.filterEstado === 'bajo' && est.label === 'Stock bajo') ||
          (this.filterEstado === 'agotado' && est.label === 'Agotado')
        return match && estMatch
      })
    }
  },
  methods: {
    getDiasVenc(fecha) {
      const hoy = new Date(); hoy.setHours(0, 0, 0, 0)
      return Math.ceil((new Date(fecha) - hoy) / (1000 * 60 * 60 * 24))
    },
    getEstadoStock(m) {
      if (m.stock === 0) return { label: 'Agotado', cls: 'badge-danger' }
      if (m.stock <= m.stock_min) return { label: 'Stock bajo', cls: 'badge-warn' }
      return { label: 'Normal', cls: 'badge-ok' }
    },
    getEstadoVenc(dias) {
      if (dias < 0) return { label: 'Vencido', cls: 'badge-danger', dayCls: 'days-danger' }
      if (dias <= 30) return { label: 'Crítico', cls: 'badge-danger', dayCls: 'days-danger' }
      if (dias <= 90) return { label: 'Próximo', cls: 'badge-warn', dayCls: 'days-warn' }
      return { label: 'Vigente', cls: 'badge-ok', dayCls: 'days-ok' }
    },
    getBarCls(m) {
      const pct = m.stock_min > 0 ? Math.round(m.stock / m.stock_min * 100) : 100
      return m.stock === 0 ? 'low' : pct < 50 ? 'low' : pct < 100 ? 'mid' : 'high'
    },
    abrirEdicion(m) {
      this.editModal.data = { ...m }
      this.editModal.visible = true
    },
    guardarEdicion() {
      this.$emit('editar', { ...this.editModal.data })
      this.editModal.visible = false
    },
  },
}
</script>
