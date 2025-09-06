<template>
  <div class="max-w-2xl w-full mx-auto p-6 bg-white rounded-xl shadow">
    <h1 class="text-2xl font-bold text-gray-900">Cadastro de Pedido</h1>
    <p class="mt-1 text-sm text-gray-600">Preencha os dados do pedido de impressão.</p>

    <form class="mt-6 space-y-4" @submit.prevent="onSubmit">
      <div>
        <label for="nomeSolicitante" class="block text-sm font-medium text-gray-700">Nome do solicitante</label>
        <input
          id="nomeSolicitante"
          v-model.trim="form.nomeSolicitante"
          type="text"
          required
          placeholder="Ex.: Maria Silva"
          class="mt-1 block w-full rounded-md border border-gray-300 px-3 py-2 shadow-sm focus:border-blue-500 focus:ring-1 focus:ring-blue-500"
        />
      </div>

      <div>
        <label for="cor" class="block text-sm font-medium text-gray-700">Cor do filamento</label>
        <input
          id="cor"
          v-model.trim="form.cor"
          type="text"
          required
          placeholder="Ex.: Preto, Azul, Vermelho"
          class="mt-1 block w-full rounded-md border border-gray-300 px-3 py-2 shadow-sm focus:border-blue-500 focus:ring-1 focus:ring-blue-500"
        />
      </div>

      <div>
        <label for="marcaFilamento" class="block text-sm font-medium text-gray-700">Marca do filamento</label>
        <input
          id="marcaFilamento"
          v-model.trim="form.marcaFilamento"
          type="text"
          required
          placeholder="Ex.: eSun, 3DPlus, S3D"
          class="mt-1 block w-full rounded-md border border-gray-300 px-3 py-2 shadow-sm focus:border-blue-500 focus:ring-1 focus:ring-blue-500"
        />
      </div>

      <div>
        <label for="prioridade" class="block text-sm font-medium text-gray-700">Prioridade</label>
        <select
          id="prioridade"
          v-model="form.prioridade"
          required
          class="mt-1 block w-full rounded-md border border-gray-300 px-3 py-2 shadow-sm focus:border-blue-500 focus:ring-1 focus:ring-blue-500 bg-white"
        >
          <option value="baixa">Baixa</option>
          <option value="media">Média</option>
          <option value="alta">Alta</option>
          <option value="urgente">Urgente</option>
        </select>
      </div>

      <div>
        <label for="pesoImpressao" class="block text-sm font-medium text-gray-700">Peso da impressão (g)</label>
        <input
          id="pesoImpressao"
          v-model.number="form.pesoImpressao"
          type="number"
          min="0"
          step="0.1"
          placeholder="Ex.: 125.5"
          class="mt-1 block w-full rounded-md border border-gray-300 px-3 py-2 shadow-sm focus:border-blue-500 focus:ring-1 focus:ring-blue-500"
        />
      </div>

      <div>
        <label for="tempoImpressao" class="block text-sm font-medium text-gray-700">Tempo de impressão (HH:MM)</label>
        <input
          id="tempoImpressao"
          v-model.trim="form.tempoImpressao"
          type="text"
          inputmode="numeric"
          pattern="^\\d{1,2}:[0-5]\\d$"
          placeholder="Ex.: 02:30"
          class="mt-1 block w-full rounded-md border border-gray-300 px-3 py-2 shadow-sm focus:border-blue-500 focus:ring-1 focus:ring-blue-500"
        />
        <p class="mt-1 text-xs text-gray-500">Informe horas e minutos, por exemplo 1:45.</p>
      </div>

      <div>
        <label for="valor" class="block text-sm font-medium text-gray-700">Valor (R$)</label>
        <input
          id="valor"
          v-model.number="form.valor"
          type="number"
          min="0"
          step="0.01"
          placeholder="Ex.: 35.90"
          class="mt-1 block w-full rounded-md border border-gray-300 px-3 py-2 shadow-sm focus:border-blue-500 focus:ring-1 focus:ring-blue-500"
        />
      </div>

      <div class="pt-2">
        <button
          type="submit"
          class="inline-flex items-center rounded-md bg-blue-600 px-4 py-2 text-white font-medium hover:bg-blue-700 focus:outline-none focus:ring-2 focus:ring-blue-500 focus:ring-offset-2"
        >
          Salvar pedido
        </button>
      </div>

      <p v-if="saved" class="text-green-700 bg-green-50 border border-green-200 rounded p-3">Pedido salvo (apenas no navegador, sem autenticação).</p>
    </form>
  </div>
</template>

<script setup>
import { reactive, ref } from 'vue'

const form = reactive({
  nomeSolicitante: '',
  cor: '',
  marcaFilamento: '',
  prioridade: 'media',
  pesoImpressao: null,
  tempoImpressao: '', // HH:MM
  valor: null,
})

const saved = ref(false)

function uid() {
  return `${Date.now().toString(36)}-${Math.random().toString(36).slice(2, 8)}`
}

function onSubmit() {
  // Simples persistência local (sem backend/autenticação)
  const pedidos = JSON.parse(localStorage.getItem('pedidos') || '[]')
  pedidos.push({ id: uid(), ...form, criadoEm: new Date().toISOString(), status: 'novo' })
  localStorage.setItem('pedidos', JSON.stringify(pedidos))

  saved.value = true
  setTimeout(() => (saved.value = false), 2500)

  // Limpa o formulário
  form.nomeSolicitante = ''
  form.cor = ''
  form.marcaFilamento = ''
  form.prioridade = 'media'
  form.pesoImpressao = null
  form.tempoImpressao = ''
  form.valor = null
}
</script>

<style scoped>
</style>
