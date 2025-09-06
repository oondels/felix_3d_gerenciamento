<template>
  <v-app>
  <div class="min-h-screen bg-gray-50">
    <header class="bg-white shadow">
      <div class="mx-auto max-w-5xl px-4 py-4">
        <div class="flex items-center justify-between flex-wrap gap-3">
          <div>
            <h1 class="text-xl font-semibold text-gray-900">Felix 3D</h1>
            <p class="text-sm text-gray-600">Pedidos sem autenticação (localStorage)</p>
          </div>
          <nav class="inline-flex rounded-md shadow-sm isolate" aria-label="Tabs">
            <button
              :class="['px-4 py-2 text-sm font-medium border', view === 'cadastro' ? 'bg-blue-600 text-white border-blue-600' : 'bg-white text-gray-700 border-gray-300 hover:bg-gray-50']"
              @click="view = 'cadastro'"
            >Cadastro</button>
            <button
              :class="['px-4 py-2 text-sm font-medium border -ml-px', view === 'lista' ? 'bg-blue-600 text-white border-blue-600' : 'bg-white text-gray-700 border-gray-300 hover:bg-gray-50']"
              @click="view = 'lista'"
            >Lista</button>
          </nav>
        </div>
      </div>
    </header>

    <main class="mx-auto max-w-5xl px-4 py-8">
      <Pedidos v-if="view === 'cadastro'" />
      <ListaPedidos v-else />
    </main>
  </div>
  </v-app>
  
</template>

<script setup>
import { ref } from 'vue'
import Pedidos from './pages/Pedidos.vue'
import ListaPedidos from './pages/ListaPedidos.vue'

const view = ref('cadastro')
</script>

<style scoped>
</style>
