<template>
  <div>
    <div class="section-header">
      <div>
        <div class="section-title">REGISTRAR PRODUCTO</div>
        <div class="section-sub">Agregar nuevo producto al sistema</div>
      </div>
      <div style="display:flex;gap:8px;">
        <button class="btn btn-primary btn-sm" @click="modo = 'medicamento'" :style="modo === 'medicamento' ? '' : 'opacity:0.6'">💊 Medicamento</button>
        <button class="btn btn-secondary btn-sm" @click="modo = 'perfumeria'" :style="modo === 'perfumeria' ? '' : 'opacity:0.6'">🧴 Perfumería</button>
      </div>
    </div>

    <!-- FORMULARIO MEDICAMENTO -->
    <div v-if="modo === 'medicamento'" class="card">
      <div class="card-title">Datos del medicamento</div>
      <div class="form-grid">
        <div class="form-group">
          <label>Código de barras *</label>
          <input type="text" v-model="med.codigo" placeholder="Escanear o ingresar...">
        </div>
        <div class="form-group">
          <label>Nombre *</label>
          <input type="text" v-model="med.nombre" placeholder="Ej: Ibuprofeno 400mg">
        </div>
        <div class="form-group">
          <label>Laboratorio</label>
          <input type="text" v-model="med.laboratorio" placeholder="Ej: Bayer">
        </div>
        <div class="form-group">
          <label>Presentación</label>
          <input type="text" v-model="med.presentacion" placeholder="Ej: Caja x 20 comprimidos">
        </div>
        <div class="form-group">
          <label>Stock inicial *</label>
          <input type="number" v-model="med.stock" placeholder="0" min="0">
        </div>
        <div class="form-group">
          <label>Stock mínimo (alerta)</label>
          <input type="number" v-model="med.stockMin" placeholder="10" min="0">
        </div>
        <div class="form-group">
          <label>Fecha de vencimiento *</label>
          <input type="date" v-model="med.vencimiento">
        </div>
        <div class="form-group">
          <label>Categoría</label>
          <select v-model="med.categoria">
            <option value="">Seleccionar...</option>
            <option>Analgésico</option>
            <option>Antibiótico</option>
            <option>Antiinflamatorio</option>
            <option>Antihipertensivo</option>
            <option>Vitamina / Suplemento</option>
            <option>Otro</option>
          </select>
        </div>
        <div class="form-group">
          <label>Empleado que registra *</label>
          <input type="text" v-model="med.empleado" placeholder="Nombre completo">
        </div>
        <div class="form-group">
          <label>Observaciones</label>
          <input type="text" v-model="med.obs" placeholder="Notas adicionales...">
        </div>
      </div>
      <div class="btn-row">
        <button class="btn btn-primary" @click="registrarMedicamento">Guardar medicamento</button>
        <button class="btn btn-secondary" @click="limpiarMed">Limpiar</button>
      </div>
    </div>

    <!-- FORMULARIO PERFUMERÍA -->
    <div v-if="modo === 'perfumeria'" class="card">
      <div class="card-title">Datos del producto de perfumería</div>
      <div class="form-grid">
        <div class="form-group">
          <label>Código de barras *</label>
          <input type="text" v-model="perf.codigo" placeholder="Escanear o ingresar...">
        </div>
        <div class="form-group">
          <label>Nombre *</label>
          <input type="text" v-model="perf.nombre" placeholder="Ej: Pañales Pampers T2">
        </div>
        <div class="form-group">
          <label>Marca</label>
          <input type="text" v-model="perf.marca" placeholder="Ej: Pampers">
        </div>
        <div class="form-group">
          <label>Descripción</label>
          <input type="text" v-model="perf.descripcion" placeholder="Ej: Paquete x 40 unidades">
        </div>
        <div class="form-group">
          <label>Stock inicial *</label>
          <input type="number" v-model="perf.stock" placeholder="0" min="0">
        </div>
        <div class="form-group">
          <label>Stock mínimo (alerta)</label>
          <input type="number" v-model="perf.stockMin" placeholder="10" min="0">
        </div>
        <div class="form-group">
          <label>Fecha de vencimiento <span style="color:var(--text3)">(opcional)</span></label>
          <input type="date" v-model="perf.vencimiento">
        </div>
        <div class="form-group">
          <label>Categoría</label>
          <select v-model="perf.categoria">
            <option value="">Seleccionar...</option>
            <option>Higiene personal</option>
            <option>Pañales</option>
            <option>Cosmética</option>
            <option>Cuidado bucal</option>
            <option>Cuidado del cabello</option>
            <option>Otros</option>
          </select>
        </div>
        <div class="form-group">
          <label>Precio ($)</label>
          <input type="number" v-model="perf.precio" placeholder="0.00" min="0" step="0.01">
        </div>
        <div class="form-group">
          <label>Empleado que registra *</label>
          <input type="text" v-model="perf.empleado" placeholder="Nombre completo">
        </div>
      </div>
      <div class="btn-row">
        <button class="btn btn-primary" @click="registrarPerfumeria">Guardar producto</button>
        <button class="btn btn-secondary" @click="limpiarPerf">Limpiar</button>
      </div>
    </div>
  </div>
</template>

<script>
export default {
  name: 'SeccionRegistrar',
  props: {
    medicamentos: Array,
    perfumeria: Array,
  },
  emits: ['registrar-med', 'registrar-perf', 'toast'],
  data() {
    return {
      modo: 'medicamento',
      med: { codigo: '', nombre: '', laboratorio: '', presentacion: '', stock: '', stockMin: 10, vencimiento: '', categoria: '', empleado: '', obs: '' },
      perf: { codigo: '', nombre: '', marca: '', descripcion: '', stock: '', stockMin: 10, vencimiento: '', categoria: '', precio: '', empleado: '' },
    }
  },
  methods: {
    registrarMedicamento() {
      const { codigo, nombre, vencimiento, empleado } = this.med
      if (!codigo || !nombre || !vencimiento || !empleado) { this.$emit('toast', 'Completá los campos obligatorios (*)'); return }
      if (this.medicamentos.find(m => m.codigo === codigo)) { this.$emit('toast', 'Ya existe un medicamento con ese código'); return }
      this.$emit('registrar-med', {
        codigo, nombre,
        laboratorio: this.med.laboratorio || '-',
        presentacion: this.med.presentacion || '-',
        stock: parseInt(this.med.stock) || 0,
        stockMin: parseInt(this.med.stockMin) || 10,
        vencimiento,
        categoria: this.med.categoria || 'Otro',
        precio: parseFloat(this.med.precio) || 0,
      })
      this.limpiarMed()
    },
    limpiarMed() {
      this.med = { codigo: '', nombre: '', laboratorio: '', presentacion: '', stock: '', stockMin: 10, vencimiento: '', categoria: '', empleado: '', obs: '' }
    },
    registrarPerfumeria() {
      const { codigo, nombre, empleado } = this.perf
      if (!codigo || !nombre || !empleado) { this.$emit('toast', 'Completá los campos obligatorios (*)'); return }
      if (this.perfumeria.find(p => p.codigo === codigo)) { this.$emit('toast', 'Ya existe un producto con ese código'); return }
      this.$emit('registrar-perf', {
        codigo, nombre,
        marca: this.perf.marca || '-',
        descripcion: this.perf.descripcion || '-',
        stock: parseInt(this.perf.stock) || 0,
        stockMin: parseInt(this.perf.stockMin) || 10,
        vencimiento: this.perf.vencimiento || null,
        categoria: this.perf.categoria || 'Otros',
        precio: parseFloat(this.perf.precio) || 0,
      })
      this.limpiarPerf()
    },
    limpiarPerf() {
      this.perf = { codigo: '', nombre: '', marca: '', descripcion: '', stock: '', stockMin: 10, vencimiento: '', categoria: '', precio: '', empleado: '' }
    },
  },
}
</script>
