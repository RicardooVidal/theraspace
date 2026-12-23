<template>
    <SimpleTable
        height="calc(100vh - 280px)"
        :data="consults"
        :columns="columns"
        :actions="actions"
        selectable
        @row-click="handleRowClick"
        @action-click="handleActionClick"
        @checkbox-change="updateAttendance"
    />
    <dialog ref="paymentDialog" class="payment-dialog" aria-labelledby="payment-dialog-title" :aria-busy="pendingAttendance?.attendanceSaving || false" @cancel.prevent="cancelPayment">
      <h2 id="payment-dialog-title">Confirmar presença</h2>
      <p>O atendimento de <strong>{{ pendingAttendance?.patient?.name }}</strong> já foi pago?</p>
      <p v-if="paymentError" class="payment-error" role="alert">{{ paymentError }}</p>
      <div class="payment-actions">
        <button type="button" class="btn primary" :disabled="pendingAttendance?.attendanceSaving" @click="confirmPayment(true)">Sim, recebido</button>
        <button type="button" class="btn" :disabled="pendingAttendance?.attendanceSaving" @click="confirmPayment(false)">Não, a receber</button>
        <button type="button" class="btn" :disabled="pendingAttendance?.attendanceSaving" @click="cancelPayment">Cancelar</button>
      </div>
      <p v-if="pendingAttendance?.attendanceSaving" role="status">Salvando presença...</p>
    </dialog>
</template>

<script>
import { ref, onMounted, nextTick } from 'vue'
import { api } from "../../composables/useApi.js"
import SimpleTable from "../SimpleTable.vue"
import {bool, date, gender, maskCellphone, maskCPF, moneyReal, type, presence} from "../../utils/masks.js";
import { useRouter } from 'vue-router'

export default {
  components: { SimpleTable },
  setup() {
    const consults = ref([])
    const paymentDialog = ref(null)
    const pendingAttendance = ref(null)
    const paymentError = ref('')
    const router = useRouter()

    const actions = [
      { label: 'Meet' , type: 'meet', redirectLink: 'google_meet_url' },
      { label: 'Editar', type: 'edit', url: '/appointments/{uuid}/edit' },
      { label: 'Deletar', type: 'delete', url: '/appointments/{uuid}' },
    ]

    const columns = [
      { key: 'patient.name', label: 'Paciente'},
      { key: 'patient.type', label: 'Tipo de Consulta', mask: type},
      { key: 'patient.time', label: 'Tempo'},
      { key: 'presence', label: 'Presença', mask: presence},
      {
        key: 'attendance', label: 'Compareceu', type: 'checkbox', orderable: false,
        checked: row => ['present', 'present_to_receive'].includes(row.presence),
        disabled: row => row.attendanceSaving,
        checkboxLabel: row => `Confirmar presença de ${row.patient?.name || 'paciente'}`,
        checkboxText: row => row.presence === 'present' ? 'Recebido' : 'A Receber',
      },
      { key: 'date', label: 'Data e hora de atendimento', mask: date},
      { key: 'value', label: 'Valor' , mask: moneyReal},
      { key: 'created_at', label: 'Criado em' , mask: date}
    ]

    const handleRowClick = (row) => {
      // console.log('row clicked', row)
    }

    const saveAttendance = async (row, attended, paid) => {
      row.attendanceSaving = true
      try {
        const response = await api.patch(`/api/appointment/${row.uuid}/attendance`, { attended, ...(attended ? { paid } : {}) })
        row.presence = response.data.data.presence
        return true
      } catch (error) {
        console.error('Não foi possível atualizar a presença:', error)
        if (attended) paymentError.value = 'Não foi possível salvar a presença. Tente novamente.'
        return false
      } finally {
        row.attendanceSaving = false
      }
    }

    const updateAttendance = async ({ row, checked }) => {
      if (row.attendanceSaving || paymentDialog.value?.open) return
      if (!checked) {
        await saveAttendance(row, false)
        return
      }
      pendingAttendance.value = row
      paymentError.value = ''
      await nextTick()
      paymentDialog.value.showModal()
    }

    const cancelPayment = () => {
      if (pendingAttendance.value?.attendanceSaving) return
      paymentDialog.value.close()
      pendingAttendance.value = null
      paymentError.value = ''
    }

    const confirmPayment = async (paid) => {
      const row = pendingAttendance.value
      if (!row || row.attendanceSaving) return
      paymentError.value = ''
      if (await saveAttendance(row, true, paid)) cancelPayment()
    }

    const handleActionClick = async ({ url, row }) => {
      if (confirm('Tem certeza que deseja deletar essa consulta?')) {
        try {
          await api.delete(`/api/appointment/${row.uuid}`)
          consults.value = consults.value.filter(p => p.uuid !== row.uuid)
        } catch (e) {
          console.error(e)
        }
      }
    }

    const load = async () => {
      try {
        const res = await api.get(`/api/appointment`)
        consults.value = res.data.data || []
      } catch (e) {
        console.error(e)
      }
    }

    onMounted(load)

    return { consults, columns, actions, handleRowClick, handleActionClick, updateAttendance,
      paymentDialog, pendingAttendance, paymentError, cancelPayment, confirmPayment }
  },
}
</script>

<style scoped>
.payment-dialog {
  width: min(440px, calc(100% - 32px));
  max-height: calc(100dvh - 48px);
  overflow-y: auto;
  padding: 24px;
  border: 1px solid var(--border);
  border-radius: 12px;
  background: var(--surface);
  color: var(--text);
}
.payment-dialog::backdrop { background: rgba(0, 0, 0, .5); }
.payment-dialog h2 { margin: 0 0 16px; }
.payment-dialog p { line-height: 1.5; }
.payment-actions { display: flex; flex-wrap: wrap; gap: 8px; }
.payment-actions button { border: 0; min-height: 44px; cursor: pointer; font: inherit; }
.payment-actions .primary { color: var(--on-primary); }
.payment-actions button:disabled { cursor: wait; opacity: .6; }
.payment-error { color: var(--error); }
</style>
