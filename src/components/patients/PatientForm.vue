<template>
  <div class="card">
    <form class="compact-form" @submit.prevent="submit">
      <BaseInput
        label="Nome"
        v-model="form.name"
        placeholder="Nome"
        required
        :error="form.errors.name"
        @blur="form.validate('name')"
      />
      <BaseInput
          label="CPF"
          v-model="form.document"
          placeholder="CPF"
          hint="Opcional"
          :error="form.errors.document"
          :mask="maskCPF"
          @blur="form.validate('document')"
      />
      <BaseInput
          label="RG"
          v-model="form.rg"
          placeholder="RG"
          hint="Opcional"
          :mask="maskRG"
          :error="form.errors.rg"
          @blur="form.validate('rg')"
      />
      <BaseInput
          label="Data de nascimento"
          v-model="form.birth_date"
          type="date"
          hint="Opcional"
          :error="form.errors.birth_date"
          @blur="form.validate('birth_date')"
      />
      <fieldset class="fieldset-patient">
        <legend>Endereço <small>(opcional)</small></legend>
        <div class="address-grid">
          <BaseInput label="Logradouro" v-model="form.street" :width="320"
            :maxlength="255" :error="form.errors.street" @blur="form.validate('street')" />
          <BaseInput label="Número" v-model="form.number" :width="120"
            :maxlength="20" :error="form.errors.number" @blur="form.validate('number')" />
          <BaseInput label="Complemento" v-model="form.complement" :width="220"
            :maxlength="255" :error="form.errors.complement" @blur="form.validate('complement')" />
          <BaseInput label="Bairro" v-model="form.neighborhood" :width="220"
            :maxlength="100" :error="form.errors.neighborhood" @blur="form.validate('neighborhood')" />
          <BaseInput label="CEP" v-model="form.postal_code" placeholder="00000-000" :width="140"
            :mask="maskPostalCode" :error="form.errors.postal_code" @blur="form.validate('postal_code')" />
          <BaseInput label="Cidade" v-model="form.city" :width="240"
            :maxlength="100" :error="form.errors.city" @blur="form.validate('city')" />
          <BaseSelect label="UF" v-model="form.state" :options="stateOptions" :width="110"
            :error="form.errors.state" @blur="form.validate('state')" />
        </div>
      </fieldset>
      <BaseInput
        label="Email"
        v-model="form.email"
        type="email"
        placeholder="email@exemplo.com"
        required
        :error="form.errors.email"
        @blur="form.validate('email')"
      />
      <BaseInput
        label="Telefone"
        v-model="form.phone"
        placeholder="(XX) XXXXX-XXXX"
        required
        :error="form.errors.phone"
        :mask="maskCellphone"
        @blur="form.validate('phone')"
      />

      <BaseCheckbox
          v-model="form.active"
          label="Ativo"
          :error="form.errors.active"
      />

      <BaseSelect
        label="Sexo"
        v-model="form.gender"
        :options="genderOptions"
        :error="form.errors.gender"
        @blur="form.validate('gender')"
        required
      />

      <BaseSelect
        label="Tipo de consulta"
        v-model="form.type"
        :options="typeOptions"
        :error="form.errors.type"
        @blur="form.validate('type')"
        required
      />

      <BaseSelect
        label="Dia da consulta"
        v-model="form.day"
        :options="dayOptions"
        :error="form.errors.day"
        @blur="form.validate('day')"
        required
      />

      <BaseSelect
        label="Tempo de consulta"
        v-model="form.time"
        :options="timeOptions"
        :error="form.errors.time"
        @blur="form.validate('time')"
        required
      />

      <BaseInput
        label="Valor"
        v-model="form.value"
        placeholder="Valor"
        :error="form.errors.value"
        :mask="maskMoney"
        @blur="form.validate('value')"
      />

      <fieldset class="fieldset-patient">
        <legend>Configurações <small></small></legend>
        <div class="address-grid">
          <BaseCheckbox
              v-model="form.create_appointments"
              label="Criar consultas automaticamente"
              :error="form.errors.create_appointments"
          />

          <BaseCheckbox
              v-model="form.notify_appointment"
              label="Notificar pacientes sobre consultas"
              :error="form.errors.notify_appointment"
          />
        </div>
      </fieldset>

      <label class="form-row">
        <span class="label-text">Observações</span>
        <textarea
          v-model="form.notes"
          class="base-input"
          rows="3"
        ></textarea>
        <small v-if="form.errors.notes" class="error">{{ form.errors.notes }}</small>
      </label>

      <div class="form-actions">
        <button class="btn primary" type="submit" :disabled="form.processing">
          {{ form.processing ? 'Salvando...' : 'Salvar' }}
        </button>
        <button class="btn" type="button" @click="$emit('cancel')">Cancelar</button>
      </div>
    </form>
  </div>
</template>

<script>
import BaseInput from '../forms/BaseInput.vue'
import BaseSelect from '../forms/BaseSelect.vue'
import { useForm } from 'laravel-precognition-vue'
import { maskCPF, maskRG, unmaskRG, maskPostalCode, maskCellphone, unmask } from '../../utils/masks.js'
import {maskMoney, unmaskMoney} from '../../utils/masks.js'
import { watch } from 'vue'
import BaseCheckbox from "../forms/BaseCheckbox.vue";
import {loadTimes, loadTypes} from "../../utils/select.js";
import {genderOptions, dayOptions} from "../../utils/select.js";

export default {
  components: {BaseCheckbox, BaseInput, BaseSelect },
  props: {
    modelValue: { type: Object, default: null },
    url: { type: String, default: '/api/patient' },
    method: { type: String, default: 'post' },
  },
  emits: ['save', 'cancel'],
  setup(props, { emit }) {
    const form = useForm(props.method, props.url, {
      uuid: '',
      name: '',
      document: '',
      rg: '',
      birth_date: '',
      street: '',
      number: '',
      complement: '',
      neighborhood: '',
      postal_code: '',
      city: '',
      state: '',
      phone: '',
      gender: '',
      email: '',
      active: true,
      create_appointments: true,
      notify_appointment: false,
      notes: '',
      type: '',
      time: '',
      value: 0,
      day: '',
    })

    const typeOptions = loadTypes();
    const timeOptions = loadTimes();
    const stateOptions = [
      { value: '', label: 'Selecione' },
      ...['AC', 'AL', 'AP', 'AM', 'BA', 'CE', 'DF', 'ES', 'GO', 'MA', 'MT', 'MS', 'MG',
        'PA', 'PB', 'PR', 'PE', 'PI', 'RJ', 'RN', 'RS', 'RO', 'RR', 'SC', 'SP', 'SE', 'TO']
        .map(value => ({ value, label: value })),
    ]

    const populateForm = (data) => {
      if (!data) return
      form.uuid = data.uuid || ''
      form.name = data.name || ''
      form.last_name = data.last_name || ''
      form.email = data.email || ''
      form.active = data.active || false
      form.create_appointments = data.create_appointments || false
      form.notify_appointment = data.notify_appointment || false
      form.document = maskCPF(data.document || '')
      form.rg = maskRG(data.rg || '')
      form.birth_date = data.birth_date || ''
      form.street = data.street || ''
      form.number = data.number || ''
      form.complement = data.complement || ''
      form.neighborhood = data.neighborhood || ''
      form.postal_code = maskPostalCode(data.postal_code || '')
      form.city = data.city || ''
      form.state = data.state || ''
      form.phone = maskCellphone(data.phone || '')
      form.value = parseFloat(data.value).toFixed(2).replace('.', ',') || 0
      form.gender = data.gender || ''
      form.notes = data.notes || ''
      form.type = data.type || ''
      form.time = data.time || ''
      form.day = data.day !== undefined ? data.day : 0
    }

    watch(() => props.modelValue, (val) => populateForm(val), { immediate: true })

    const submit = () => {
      const originalDocument = form.document
      const originalRG = form.rg
      const originalPostalCode = form.postal_code
      const originalPhone = form.phone
      const originalValue = form.value

      form.value = unmaskMoney(form.value)
      form.document = unmask(form.document)
      form.rg = unmaskRG(form.rg)
      form.postal_code = unmask(form.postal_code)
      form.phone = unmask(form.phone)

      form.submit({
        onSuccess: () => {
          emit('save')
        },
        onError: (errors) => {
          form.value = originalValue
          form.document = originalDocument
          form.rg = originalRG
          form.postal_code = originalPostalCode
          form.phone = originalPhone
          console.error('Validation errors:', errors)
        }
      }).catch((err) => {
        form.document = originalDocument
        form.rg = originalRG
        form.postal_code = originalPostalCode
        form.phone = originalPhone
        form.value = originalValue
      })
    }

    return {
      form,
      genderOptions,
      dayOptions,
      submit,
      maskCPF,
      maskRG,
      maskPostalCode,
      stateOptions,
      maskCellphone,
      maskMoney,
      typeOptions,
      timeOptions
    }
  },
}
</script>

<style scoped>
.fieldset-patient {
  min-width: 0;
  margin: 0 0 16px;
  padding: 16px;
  border: 1px solid var(--border);
  border-radius: 8px;
}
.fieldset-patient legend { padding: 0 8px; font-weight: 600; }
.fieldset-patient legend small { color: var(--muted); font-weight: normal; }
.address-grid { display: flex; flex-wrap: wrap; align-items: flex-start; gap: 12px 16px; }
.address-grid :deep(.form-row) { min-width: 0; margin: 0; }
</style>
