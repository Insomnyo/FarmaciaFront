<template>
  <div>
    <div class="section-header">
      <div>
        <div class="section-title">MOVIMIENTOS</div>
        <div class="section-sub">Ingresos y salidas de stock por comprobante</div>
      </div>
      <div style="display:flex;gap:8px;flex-wrap:wrap;">
        <!-- Toggle: sección activa (medicamentos o perfumería) -->
        <button class="btn btn-sm" @click="seccion = 'medicamentos'"
          :style="seccion === 'medicamentos' ? 'background:var(--orange);color:#000' : 'background:transparent;color:var(--orange);border:1px solid var(--border-o)'">
          💊 Medicamentos
        </button>
        <button class="btn btn-sm" @click="seccion = 'perfumeria'"
          :style="seccion === 'perfumeria' ? 'background:var(--orange);color:#000' : 'background:transparent;color:var(--orange);border:1px solid var(--border-o)'">
          🧴 Perfumería
        </button>
        <!-- Toggle: tipo de comprobante -->
        <button class="btn btn-primary btn-sm" @click="compMode = 'compra'" :style="compMode === 'compra' ? '' : 'opacity:0.6'">📥 Compra / Ingreso</button>
        <button class="btn btn-secondary btn-sm" @click="compMode = 'venta'" :style="compMode === 'venta' ? '' : 'opacity:0.6'">📤 Venta / Egreso</button>
      </div>
    </div>

    <!-- ══════════════ COMPROBANTE COMPRA ══════════════ -->
    <div v-if="compMode === 'compra'" class="card">
      <div class="card-title">Comprobante de Compra — {{ seccion === 'medicamentos' ? 'Medicamentos' : 'Perfumería' }}</div>
      <div class="form-grid">
        <div class="form-group"><label>Número de comprobante *</label><input type="text" v-model="comp.numero" placeholder="Ej: 0001-00012345"></div>
        <div class="form-group">
          <label>Tipo de comprobante *</label>
          <select v-model="comp.tipo">
            <option value="">Seleccionar...</option>
            <option>Factura A</option><option>Factura B</option><option>Factura C</option><option>Remito</option>
          </select>
        </div>
        <div class="form-group"><label>Fecha *</label><input type="date" v-model="comp.fecha"></div>
        <div class="form-group"><label>Proveedor *</label><input type="text" v-model="comp.proveedor" placeholder="Nombre del proveedor"></div>
      </div>

      <div style="margin-top:1.5rem;">
        <div style="font-family:'Rajdhani',sans-serif;font-size:14px;color:var(--orange);letter-spacing:2px;margin-bottom:1rem;">DETALLE DE PRODUCTOS</div>
        <div style="display:grid;grid-template-columns:1fr 1fr auto auto;gap:10px;align-items:end;margin-bottom:10px;">
          <div class="form-group" style="margin:0"><label>Código de barras</label><input type="text" ref="compBarcodeInput" v-model="compLinea.barcode" @input="autocompletarComp" @keyup.enter="onEscaneoComp" placeholder="Escanear..."></div>
          <div class="form-group" style="margin:0"><label>Producto</label><input type="text" v-model="compLinea.nombre" readonly style="color:var(--text2)" placeholder="Se completa solo"></div>
          <div class="form-group" style="margin:0"><label>Cantidad</label><input type="number" v-model="compLinea.cantidad" placeholder="0" min="1" style="width:90px"></div>
          <button class="btn btn-secondary btn-sm" @click="agregarLineaComp" style="align-self:flex-end">+ Agregar</button>
        </div>
        <div v-if="comp.detalle.length === 0" class="empty" style="padding:1rem;border:1px dashed var(--border);border-radius:6px;text-align:center;">Sin productos agregados</div>
        <div v-else class="card" style="padding:0;overflow:hidden;margin-bottom:0;">
          <table>
            <thead><tr><th>Código</th><th>Producto</th><th>Cantidad</th><th></th></tr></thead>
            <tbody>
              <tr v-for="(l, i) in comp.detalle" :key="i">
                <td><code style="font-size:11px;color:var(--orange)">{{ l.barcode }}</code></td>
                <td>{{ l.nombre }}</td>
                <td style="color:var(--green);font-weight:500">+{{ l.cantidad }}</td>
                <td><button class="btn btn-danger btn-sm" @click="comp.detalle.splice(i,1)">✕</button></td>
              </tr>
            </tbody>
          </table>
        </div>
      </div>
      <div class="btn-row">
        <button class="btn btn-primary" @click="confirmarCompra">✔ Confirmar ingreso</button>
        <button class="btn btn-secondary" @click="limpiarComp">Limpiar</button>
      </div>
    </div>

    <!-- ══════════════ COMPROBANTE VENTA ══════════════ -->
    <div v-if="compMode === 'venta'" class="card">
      <div class="card-title">Comprobante de Venta — {{ seccion === 'medicamentos' ? 'Medicamentos' : 'Perfumería' }}</div>
      <div class="form-grid">
        <div class="form-group"><label>Número de comprobante *</label><input type="text" v-model="venta.numero" placeholder="Ej: 0001-00054321"></div>
        <div class="form-group">
          <label>Tipo de comprobante *</label>
          <select v-model="venta.tipo">
            <option value="">Seleccionar...</option>
            <option>Ticket</option><option>Factura A</option><option>Factura B</option><option>Factura C</option>
          </select>
        </div>
        <div class="form-group"><label>Fecha *</label><input type="date" v-model="venta.fecha"></div>
        <div class="form-group"><label>Cliente</label><input type="text" v-model="venta.cliente" placeholder="Consumidor Final"></div>
      </div>

      <div style="margin-top:1.5rem;">
        <div style="font-family:'Rajdhani',sans-serif;font-size:14px;color:var(--orange);letter-spacing:2px;margin-bottom:1rem;">PRODUCTOS VENDIDOS</div>
        <div style="display:grid;grid-template-columns:1fr 1fr auto auto;gap:10px;align-items:end;margin-bottom:10px;">
          <div class="form-group" style="margin:0"><label>Código de barras</label><input type="text" ref="ventaBarcodeInput" v-model="ventaLinea.barcode" @input="autocompletarVenta" @keyup.enter="onEscaneoVenta" placeholder="Escanear..."></div>
          <div class="form-group" style="margin:0"><label>Producto</label><input type="text" v-model="ventaLinea.nombre" readonly style="color:var(--text2)" placeholder="Se completa solo"></div>
          <div class="form-group" style="margin:0"><label>Cantidad</label><input type="number" v-model="ventaLinea.cantidad" placeholder="0" min="1" style="width:90px"></div>
          <button class="btn btn-secondary btn-sm" @click="agregarLineaVenta" style="align-self:flex-end">+ Agregar</button>
        </div>
        <div v-if="venta.detalle.length === 0" class="empty" style="padding:1rem;border:1px dashed var(--border);border-radius:6px;text-align:center;">Sin productos agregados</div>
        <div v-else class="card" style="padding:0;overflow:hidden;margin-bottom:0;">
          <table>
            <thead><tr><th>Código</th><th>Producto</th><th>Cantidad</th><th></th></tr></thead>
            <tbody>
              <tr v-for="(l, i) in venta.detalle" :key="i">
                <td><code style="font-size:11px;color:var(--orange)">{{ l.barcode }}</code></td>
                <td>{{ l.nombre }}</td>
                <td style="color:var(--orange);font-weight:500">-{{ l.cantidad }}</td>
                <td><button class="btn btn-danger btn-sm" @click="venta.detalle.splice(i,1)">✕</button></td>
              </tr>
            </tbody>
          </table>
        </div>
      </div>
      <div class="btn-row">
        <button class="btn btn-primary" @click="confirmarVenta">✔ Confirmar venta</button>
        <button class="btn btn-secondary" @click="limpiarVenta">Limpiar</button>
      </div>
    </div>

    <!-- ══════════════ HISTORIAL DE INGRESOS ══════════════ -->
    <div class="card" style="padding:0;overflow:hidden;">
      <div style="padding:1rem 1.5rem;border-bottom:1px solid var(--border);">
        <span style="font-family:'Rajdhani',sans-serif;font-size:14px;color:var(--orange);letter-spacing:2px;">
          HISTORIAL DE INGRESOS — {{ seccion === 'medicamentos' ? 'MEDICAMENTOS' : 'PERFUMERÍA' }}
        </span>
      </div>
      <div class="table-wrap">
        <table>
          <thead><tr><th>Fecha</th><th>Código</th><th>Producto</th><th>Cantidad</th><th>Registrado por</th><th>Proveedor</th><th>Observaciones</th></tr></thead>
          <tbody>
            <tr v-if="historialIngresosActivo.length === 0"><td colspan="7"><div class="empty">Sin ingresos registrados</div></td></tr>
            <tr v-for="(m, i) in [...historialIngresosActivo].reverse()" :key="'ing-'+i">
              <td style="font-size:12px;color:var(--text2)">{{ m.fecha }}</td>
              <td><code style="font-size:11px;color:var(--orange)">{{ m.codigo }}</code></td>
              <td>{{ m.nombre }}</td>
              <td style="font-weight:500;color:var(--green)">+{{ m.cantidad }}</td>
              <td style="color:var(--orange);font-weight:500">{{ m.empleado_registro || '-' }}</td>
              <td style="color:var(--text2)">{{ m.empleado || '-' }}</td>
              <td style="color:var(--text2);font-size:12px">{{ m.obs || '-' }}</td>
            </tr>
          </tbody>
        </table>
      </div>
    </div>

    <!-- ══════════════ HISTORIAL DE EGRESOS ══════════════ -->
    <div class="card" style="padding:0;overflow:hidden;">
      <div style="padding:1rem 1.5rem;border-bottom:1px solid var(--border);">
        <span style="font-family:'Rajdhani',sans-serif;font-size:14px;color:var(--orange);letter-spacing:2px;">
          HISTORIAL DE EGRESOS — {{ seccion === 'medicamentos' ? 'MEDICAMENTOS' : 'PERFUMERÍA' }}
        </span>
      </div>
      <div class="table-wrap">
        <table>
          <thead><tr><th>Fecha</th><th>Código</th><th>Producto</th><th>Cantidad</th><th>Registrado por</th><th>Cliente</th><th>Observaciones</th></tr></thead>
          <tbody>
            <tr v-if="historialEgresosActivo.length === 0"><td colspan="7"><div class="empty">Sin egresos registrados</div></td></tr>
            <tr v-for="(m, i) in [...historialEgresosActivo].reverse()" :key="'egr-'+i">
              <td style="font-size:12px;color:var(--text2)">{{ m.fecha }}</td>
              <td><code style="font-size:11px;color:var(--orange)">{{ m.codigo }}</code></td>
              <td>{{ m.nombre }}</td>
              <td style="font-weight:500;color:var(--orange)">-{{ m.cantidad }}</td>
              <td style="color:var(--orange);font-weight:500">{{ m.empleado_registro || '-' }}</td>
              <td style="color:var(--text2)">{{ m.empleado || '-' }}</td>
              <td style="color:var(--text2);font-size:12px">{{ m.obs || '-' }}</td>
            </tr>
          </tbody>
        </table>
      </div>
    </div>

  </div>
</template>

<script>
export default {
  name: 'SeccionMovimientos',
  props: {
    medicamentos: Array,
    perfumeria: Array,
    ingresos: Array,
    egresos: Array,
    ingresosPerfumeria: Array,
    egresosPerfumeria: Array,
    nombreUsuario: String,  // nombre del empleado logueado (no editable)
  },
  emits: ['confirmar-compra', 'confirmar-venta', 'confirmar-compra-perf', 'confirmar-venta-perf', 'toast'],
  data() {
    return {
      seccion: 'medicamentos', // 'medicamentos' | 'perfumeria'
      compMode: 'compra',
      comp: { numero: '', tipo: '', fecha: '', proveedor: '', detalle: [] },
      compLinea: { barcode: '', nombre: '', cantidad: '' },
      venta: { numero: '', tipo: '', fecha: '', cliente: '', detalle: [] },
      ventaLinea: { barcode: '', nombre: '', cantidad: '' },
    }
  },
  computed: {
    catalogoActivo() {
      return this.seccion === 'medicamentos' ? this.medicamentos : this.perfumeria
    },
    historialIngresosActivo() {
      return this.seccion === 'medicamentos' ? this.ingresos : this.ingresosPerfumeria
    },
    historialEgresosActivo() {
      return this.seccion === 'medicamentos' ? this.egresos : this.egresosPerfumeria
    },
  },
  methods: {
    // ── autocomplete ──
    autocompletarComp() {
      const prod = this.catalogoActivo.find(p => p.codigo === this.compLinea.barcode)
      this.compLinea.nombre = prod ? prod.nombre : ''
    },
    autocompletarVenta() {
      const prod = this.catalogoActivo.find(p => p.codigo === this.ventaLinea.barcode)
      this.ventaLinea.nombre = prod ? prod.nombre : ''
    },

    // ── escáner ──
    onEscaneoComp() {
      if (!this.compLinea.cantidad) this.compLinea.cantidad = 1
      this.agregarLineaComp()
    },
    onEscaneoVenta() {
      if (!this.ventaLinea.cantidad) this.ventaLinea.cantidad = 1
      this.agregarLineaVenta()
    },

    // ── agregar líneas ──
    agregarLineaComp() {
      const { barcode, nombre, cantidad } = this.compLinea
      if (!barcode || !cantidad || parseInt(cantidad) < 1) { this.$emit('toast', 'Ingresá código y cantidad'); return }
      if (!nombre) { this.$emit('toast', 'Código no encontrado en el sistema'); return }
      this.comp.detalle.push({ barcode, nombre, cantidad: parseInt(cantidad) })
      this.compLinea = { barcode: '', nombre: '', cantidad: '' }
      this.$nextTick(() => this.$refs.compBarcodeInput?.focus())
    },
    agregarLineaVenta() {
      const { barcode, nombre, cantidad } = this.ventaLinea
      if (!barcode || !cantidad || parseInt(cantidad) < 1) { this.$emit('toast', 'Ingresá código y cantidad'); return }
      if (!nombre) { this.$emit('toast', 'Código no encontrado en el sistema'); return }
      const prod = this.catalogoActivo.find(p => p.codigo === barcode)
      if (prod && parseInt(cantidad) > prod.stock) { this.$emit('toast', 'Stock insuficiente para ' + nombre); return }
      this.venta.detalle.push({ barcode, nombre, cantidad: parseInt(cantidad) })
      this.ventaLinea = { barcode: '', nombre: '', cantidad: '' }
      this.$nextTick(() => this.$refs.ventaBarcodeInput?.focus())
    },

    // ── confirmar ──
    confirmarCompra() {
      const { numero, tipo, fecha, proveedor, detalle } = this.comp
      if (!numero || !tipo || !fecha || !proveedor) { this.$emit('toast', 'Completá los datos del comprobante'); return }
      if (detalle.length === 0) { this.$emit('toast', 'Agregá al menos un producto'); return }
      const evento = this.seccion === 'medicamentos' ? 'confirmar-compra' : 'confirmar-compra-perf'
      // Agrega el nombre del empleado logueado automáticamente, no editable
      this.$emit(evento, { ...this.comp, empleado: this.nombreUsuario })
      this.limpiarComp()
    },
    confirmarVenta() {
      const { numero, tipo, fecha, detalle } = this.venta
      if (!numero || !tipo || !fecha) { this.$emit('toast', 'Completá los datos del comprobante'); return }
      if (detalle.length === 0) { this.$emit('toast', 'Agregá al menos un producto'); return }
      for (const l of detalle) {
        const prod = this.catalogoActivo.find(p => p.codigo === l.barcode)
        if (prod && l.cantidad > prod.stock) { this.$emit('toast', 'Stock insuficiente para ' + l.nombre); return }
      }
      const evento = this.seccion === 'medicamentos' ? 'confirmar-venta' : 'confirmar-venta-perf'
      // Agrega el nombre del empleado logueado automáticamente, no editable
      this.$emit(evento, { ...this.venta, empleado: this.nombreUsuario })
      this.limpiarVenta()
    },

    limpiarComp() { this.comp = { numero: '', tipo: '', fecha: '', proveedor: '', detalle: [] }; this.compLinea = { barcode: '', nombre: '', cantidad: '' } },
    limpiarVenta() { this.venta = { numero: '', tipo: '', fecha: '', cliente: '', detalle: [] }; this.ventaLinea = { barcode: '', nombre: '', cantidad: '' } },
  },
}
</script>
