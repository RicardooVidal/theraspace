<template>
  <div class="login-page">
    <div class="login-card">
      <BrandLogo class="login-logo" />
      <h2>Entrar</h2>

      <form @submit.prevent="submit">
        <label>
          Email
          <input v-model="email" type="email" autocomplete="username" required />
        </label>

        <div class="password-field">
          <label for="login-password">Senha</label>
          <div class="password-input">
            <input id="login-password" v-model="password" :type="showPassword ? 'text' : 'password'" autocomplete="current-password" required />
            <button
              class="password-toggle"
              type="button"
              :aria-label="showPassword ? 'Ocultar senha' : 'Mostrar senha'"
              :title="showPassword ? 'Ocultar senha' : 'Mostrar senha'"
              aria-controls="login-password"
              @click="showPassword = !showPassword"
            >
              <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
                <path d="M2 12s3.5-7 10-7 10 7 10 7-3.5 7-10 7S2 12 2 12Z" />
                <circle cx="12" cy="12" r="3" />
                <path v-if="showPassword" d="m3 3 18 18" />
              </svg>
            </button>
          </div>
        </div>

        <div class="actions">
          <button class="btn" type="submit">Entrar</button>
        </div>
      </form>

      <div v-if="error" class="error">{{ error }}</div>
    </div>
  </div>
</template>

<script>
import {onMounted, ref} from 'vue'
import { useRouter } from 'vue-router'
import { api, initApi, setTenant, login, currentUser } from '../composables/useApi'
import axios from "axios";
import BrandLogo from '../components/BrandLogo.vue'

export default {
  name: 'LoginPage',
  components: { BrandLogo },
  setup() {
    const router = useRouter()
    const companies = ref('')
    const tenant = ref('')
    const email = ref('')
    const password = ref('')
    const showPassword = ref(false)
    const error = ref('')

    // ensure api is initialized (base url + withCredentials)
    initApi()

    async function submit() {
      error.value = ''
      try {
        await login({ email: email.value, password: password.value })
        const user = await currentUser()
        const isRoot = Number(user?.id) === 1
        await router.push(isRoot ? '/admin/companies' : '/companies')
      } catch (e) {
        // try to extract message
        error.value = (e && e.response && e.response.data && e.response.data.message) || 'Falha ao autenticar'
      }
    }

    return { tenant, email, password, showPassword, submit, error }
  },
}
</script>

<style scoped>
.login-page {
  display: flex;
  flex-direction: column;
  align-items: center;
  min-height: 100vh;
  min-height: 100dvh;
  padding: 24px 16px;
}
.login-card {
  width: 100%;
  max-width: 400px;
  margin-block: auto;
  padding: 24px;
  border-radius: 8px;
  background: var(--surface);
  box-shadow: 0 6px 18px rgba(0,0,0,.08);
}
.login-card h2{margin:0 0 16px}
.login-logo{margin-bottom:24px}
.login-card label{display:block;margin-bottom:12px}
.login-card input{width:100%;padding:12px;font-size:16px;border:1px solid var(--border);border-radius:4px}
.actions{display:flex;justify-content:flex-end}
.password-field{margin-bottom:12px}
.password-field label{margin-bottom:0}
.password-input{position:relative}
.password-input input{padding-right:48px}
.password-toggle{
  position:absolute;
  top:0;
  right:0;
  bottom:0;
  width:44px;
  display:flex;
  align-items:center;
  justify-content:center;
  border:0;
  border-radius:4px;
  background:transparent;
  color:var(--muted);
  cursor:pointer;
}
.password-toggle:hover{color:var(--text);background:var(--surface-hover)}
.password-toggle:focus-visible{outline:2px solid var(--primary);outline-offset:2px}
.password-toggle svg{width:22px;height:22px}

</style>
