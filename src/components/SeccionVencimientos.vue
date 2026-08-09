<template>
  <div>
    <div class="section-header">
      <div>
        <div class="section-title">CONTROL DE VENCIMIENTOS</div>
        <div class="section-sub">Medicamentos ordenados por fecha de vencimiento</div>
      </div>
    </div>

    <div class="stats" style="margin-bottom:1.5rem;">
      <div class="stat danger"><div class="stat-label">Vencidos</div><div class="stat-value">{{ medicamentos.filter(m => getDiasVenc(m.vencimiento) < 0).length }}</div></div>
      <div class="stat danger"><div class="stat-label">Críticos (≤30d)</div><div class="stat-value">{{ medicamentos.filter(m => getDiasVenc(m.vencimiento) >= 0 && getDiasVenc(m.vencimiento) <= 30).length }}</div></div>
      <div class="stat warn"><div class="stat-label">Próximos (≤90d)</div><div class="stat-value">{{ medicamentos.filter(m => getDiasVenc(m.vencimiento) > 30 && getDiasVenc(m.vencimiento) <= 90).length }}</div></div>
      <div class="stat ok"><div class="stat-label">Vigentes</div><div class="stat-value">{{ medicamentos.filter(m => getDiasVenc(m.vencimiento) > 90).length }}</div></div>
    </div>

    <div class="card" style="padding:0;overflow:hidden;">
      <div class="table-wrap">
        <table>
          <thead>
            <tr><th>Código</th><th>Nombre</th><th>Laboratorio</th><th>Stock</th><th>Fecha venc.</th><th>Días restantes</th><th>Estado</th></tr>
          </thead>
          <tbody>
            <tr v-for="m in [...medicamentos].sort((a,b) => getDiasVenc(a.vencimiento) - getDiasVenc(b.vencimiento))" :key="m.id">
              <td><code style="font-size:11px;color:var(--orange)">{{ m.codigo }}</code></td>
              <td>{{ m.nombre }}</td>
              <td style="color:var(--text2)">{{ m.laboratorio }}</td>
              <td>{{ m.stock }} uds.</td>
              <td style="font-size:12px">{{ m.vencimiento }}</td>
              <td :class="getEstadoVenc(getDiasVenc(m.vencimiento)).dayCls">
                {{ getDiasVenc(m.vencimiento) < 0 ? 'Vencido hace ' + Math.abs(getDiasVenc(m.vencimiento)) + ' días' : getDiasVenc(m.vencimiento) === 0 ? 'Vence hoy' : getDiasVenc(m.vencimiento) + ' días' }}
              </td>
              <td><span class="badge" :class="getEstadoVenc(getDiasVenc(m.vencimiento)).cls">{{ getEstadoVenc(getDiasVenc(m.vencimiento)).label }}</span></td>
            </tr>
          </tbody>
        </table>
      </div>
    </div>
  </div>
</template>

<script>
export default {
  name: 'SeccionVencimientos',
  props: {
    medicamentos: Array,
  },
  methods: {
    getDiasVenc(fecha) {
      const hoy = new Date(); hoy.setHours(0, 0, 0, 0)
      return Math.ceil((new Date(fecha) - hoy) / (1000 * 60 * 60 * 24))
    },
    getEstadoVenc(dias) {
      if (dias < 0) return { label: 'Vencido', cls: 'badge-danger', dayCls: 'days-danger' }
      if (dias <= 30) return { label: 'Crítico', cls: 'badge-danger', dayCls: 'days-danger' }
      if (dias <= 90) return { label: 'Próximo', cls: 'badge-warn', dayCls: 'days-warn' }
      return { label: 'Vigente', cls: 'badge-ok', dayCls: 'days-ok' }
    },
  },
}
</script>
