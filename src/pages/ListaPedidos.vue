<template>
  <div class="max-w-5xl w-full mx-auto p-6 bg-white rounded-xl shadow">
    <div class="flex items-start justify-between gap-4 flex-wrap">
      <div>
        <h1 class="text-2xl font-bold text-gray-900">Pedidos</h1>
        <p class="mt-1 text-sm text-gray-600">Visualize e filtre os pedidos salvos no navegador.</p>
      </div>
      <div class="flex items-center gap-2">
        <button
          @click="recarregar"
          class="inline-flex items-center rounded-md bg-gray-100 px-3 py-2 text-gray-800 font-medium hover:bg-gray-200 border border-gray-300"
        >
          Recarregar
        </button>
        <button
          @click="limparTudo"
          class="inline-flex items-center rounded-md bg-red-600 px-3 py-2 text-white font-medium hover:bg-red-700"
          title="Remove todos os pedidos salvos"
        >
          Limpar tudo
        </button>
        <button
          @click="mockarDados"
          class="inline-flex items-center rounded-md bg-blue-600 px-3 py-2 text-white font-medium hover:bg-blue-700"
          title="Gera pedidos de exemplo"
        >
          Gerar dados de exemplo
        </button>
      </div>
    </div>

    <div class="mt-6 grid grid-cols-1 md:grid-cols-4 gap-4">
      <div>
        <label for="busca" class="block text-sm font-medium text-gray-700">Buscar</label>
        <input
          id="busca"
          v-model.trim="busca"
          type="text"
          placeholder="Nome, cor, marca..."
          class="mt-1 block w-full rounded-md border border-gray-300 px-3 py-2 shadow-sm focus:border-blue-500 focus:ring-1 focus:ring-blue-500"
        />
      </div>
      <div>
        <label for="prioridade" class="block text-sm font-medium text-gray-700">Prioridade</label>
        <select
          id="prioridade"
          v-model="prioridade"
          class="mt-1 block w-full rounded-md border border-gray-300 px-3 py-2 shadow-sm focus:border-blue-500 focus:ring-1 focus:ring-blue-500 bg-white"
        >
          <option value="todas">Todas</option>
          <option value="baixa">Baixa</option>
          <option value="media">Média</option>
          <option value="alta">Alta</option>
          <option value="urgente">Urgente</option>
        </select>
      </div>
      <div>
        <label for="ordem" class="block text-sm font-medium text-gray-700">Ordenar por</label>
        <select
          id="ordem"
          v-model="ordenarPor"
          class="mt-1 block w-full rounded-md border border-gray-300 px-3 py-2 shadow-sm focus:border-blue-500 focus:ring-1 focus:ring-blue-500 bg-white"
        >
          <option value="data_desc">Data (recente primeiro)</option>
          <option value="data_asc">Data (antigo primeiro)</option>
          <option value="prioridade">Prioridade</option>
          <option value="nome">Nome</option>
        </select>
      </div>
      <div>
        <label for="statusFiltro" class="block text-sm font-medium text-gray-700">Status</label>
        <select
          id="statusFiltro"
          v-model="statusFiltro"
          class="mt-1 block w-full rounded-md border border-gray-300 px-3 py-2 shadow-sm focus:border-blue-500 focus:ring-1 focus:ring-blue-500 bg-white"
        >
          <option value="todos">Todos</option>
          <option value="novo">Não atendido</option>
          <option value="em_andamento">Em andamento</option>
          <option value="pausado">Pausado</option>
          <option value="cancelado">Cancelado</option>
          <option value="concluido">Concluído</option>
        </select>
      </div>
    </div>

    <div class="mt-4 text-sm text-gray-600">
      <span>Total: </span>
      <span class="font-medium text-gray-900">{{ itensFiltrados.length }}</span>
      <span class="ml-2" v-if="busca || prioridade !== 'todas' || statusFiltro !== 'todos'">(filtrado)</span>
    </div>

    <div
      v-if="itensFiltrados.length === 0"
      class="mt-6 border border-gray-200 rounded-lg p-6 text-center text-gray-600 bg-gray-50"
    >
      Nenhum pedido encontrado.
    </div>

    <div v-else class="mt-4 overflow-x-auto">
      <table class="min-w-full divide-y divide-gray-200">
        <thead class="bg-gray-50">
          <tr>
            <th class="px-4 py-2 text-left text-xs font-medium text-gray-500 uppercase tracking-wider">Criado em</th>
            <th class="px-4 py-2 text-left text-xs font-medium text-gray-500 uppercase tracking-wider">Nome</th>
            <th class="px-4 py-2 text-left text-xs font-medium text-gray-500 uppercase tracking-wider">Cor</th>
            <th class="px-4 py-2 text-left text-xs font-medium text-gray-500 uppercase tracking-wider">Marca</th>
            <th class="px-4 py-2 text-left text-xs font-medium text-gray-500 uppercase tracking-wider">Peso (g)</th>
            <th class="px-4 py-2 text-left text-xs font-medium text-gray-500 uppercase tracking-wider">Tempo</th>
            <th class="px-4 py-2 text-left text-xs font-medium text-gray-500 uppercase tracking-wider">Valor (R$)</th>
            <th class="px-4 py-2 text-left text-xs font-medium text-gray-500 uppercase tracking-wider">Status</th>
            <th class="px-4 py-2 text-left text-xs font-medium text-gray-500 uppercase tracking-wider">Ações</th>
            <th class="px-4 py-2 text-left text-xs font-medium text-gray-500 uppercase tracking-wider">Prioridade</th>
          </tr>
        </thead>
        <tbody class="bg-white divide-y divide-gray-200">
          <tr v-for="(p, idx) in itensFiltrados" :key="p.id || idx" class="hover:bg-gray-50">
            <td class="px-4 py-2 whitespace-nowrap text-sm text-gray-700">{{ formatarData(p.criadoEm) }}</td>
            <td class="px-4 py-2 whitespace-nowrap text-sm text-gray-900">{{ p.nomeSolicitante }}</td>
            <td class="px-4 py-2 whitespace-nowrap text-sm text-gray-700">{{ p.cor }}</td>
            <td class="px-4 py-2 whitespace-nowrap text-sm text-gray-700">{{ p.marcaFilamento }}</td>
            <td class="px-4 py-2 whitespace-nowrap text-sm text-gray-700">{{ mostrarPeso(p) }}</td>
            <td class="px-4 py-2 whitespace-nowrap text-sm text-gray-700">{{ mostrarTempo(p) }}</td>
            <td class="px-4 py-2 whitespace-nowrap text-sm text-gray-700">{{ mostrarValor(p) }}</td>
            <td class="px-4 py-2 whitespace-nowrap text-sm">
              <span
                :class="['inline-flex items-center px-2 py-0.5 rounded text-xs font-medium', statusBadge(p.status)]"
              >
                {{ statusLabel(p.status) }}
              </span>
            </td>
            <td class="px-4 py-2 whitespace-nowrap text-sm">
              <div class="flex items-center gap-2">
                <button
                  v-if="estado(p) === 'novo'"
                  @click="atender(p)"
                  class="px-2 py-1 rounded bg-blue-600 text-white hover:bg-blue-700"
                >
                  Atender
                </button>
                <button
                  v-if="estado(p) === 'em_andamento'"
                  @click="pausar(p)"
                  class="px-2 py-1 rounded bg-yellow-600 text-white hover:bg-yellow-700"
                >
                  Pausar
                </button>
                <button
                  v-if="estado(p) === 'pausado'"
                  @click="retomar(p)"
                  class="px-2 py-1 rounded bg-indigo-600 text-white hover:bg-indigo-700"
                >
                  Retomar
                </button>
                <button
                  v-if="estado(p) !== 'cancelado' && estado(p) !== 'concluido'"
                  @click="cancelar(p)"
                  class="px-2 py-1 rounded bg-red-600 text-white hover:bg-red-700"
                >
                  Cancelar
                </button>
                <button
                  v-if="estado(p) === 'em_andamento' || estado(p) === 'pausado'"
                  @click="concluir(p)"
                  class="px-2 py-1 rounded bg-green-600 text-white hover:bg-green-700"
                >
                  Concluir
                </button>
                <button
                  @click="abrirEditar(p)"
                  class="px-2 py-1 rounded bg-gray-700 text-white hover:bg-gray-800"
                >
                  Editar
                </button>
              </div>
            </td>
            <td class="px-4 py-2 whitespace-nowrap text-sm">
              <span
                :class="['inline-flex items-center px-2 py-0.5 rounded text-xs font-medium', badgeClass(p.prioridade)]"
                >
                {{ etiquetaPrioridade(p.prioridade) }}
              </span>
            </td>
          </tr>
        </tbody>
      </table>
    </div>

    <!-- Modal de edição -->
    <div v-if="editarAberto" class="fixed inset-0 z-50 flex items-center justify-center">
      <div class="absolute inset-0 bg-black/40" @click="fecharEditar"></div>
      <div class="relative w-full max-w-md mx-4 bg-white rounded-lg shadow p-4">
        <h2 class="text-lg font-semibold text-gray-900">Editar pedido</h2>
        <p class="text-sm text-gray-600">Atualize os campos desejados e salve.</p>
        <div class="mt-4 space-y-3">
          <div>
            <label class="block text-sm font-medium text-gray-700">Tempo de impressão (HH:MM)</label>
            <input
              v-model.trim="draft.tempoImpressao"
              type="text"
              inputmode="numeric"
              pattern="^\\\d{1,2}:[0-5]\\\d$"
              placeholder="Ex.: 02:30"
              class="mt-1 block w-full rounded-md border border-gray-300 px-3 py-2 shadow-sm focus:border-blue-500 focus:ring-1 focus:ring-blue-500"
            />
          </div>
          <div>
            <label class="block text-sm font-medium text-gray-700">Peso da impressão (g)</label>
            <input
              v-model.number="draft.pesoImpressao"
              type="number"
              min="0"
              step="0.1"
              placeholder="Ex.: 125.5"
              class="mt-1 block w-full rounded-md border border-gray-300 px-3 py-2 shadow-sm focus:border-blue-500 focus:ring-1 focus:ring-blue-500"
            />
          </div>
          <div>
            <label class="block text-sm font-medium text-gray-700">Valor (R$)</label>
            <input
              v-model.number="draft.valor"
              type="number"
              min="0"
              step="0.01"
              placeholder="Ex.: 35.90"
              class="mt-1 block w-full rounded-md border border-gray-300 px-3 py-2 shadow-sm focus:border-blue-500 focus:ring-1 focus:ring-blue-500"
            />
          </div>
        </div>
        <div class="mt-5 flex justify-end gap-2">
          <button @click="fecharEditar" class="px-3 py-2 rounded border border-gray-300 text-gray-700 hover:bg-gray-50">Cancelar</button>
          <button @click="salvarEdicao" class="px-3 py-2 rounded bg-blue-600 text-white hover:bg-blue-700">Salvar</button>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, reactive, computed, onMounted } from "vue";

const pedidos = ref([]);
const busca = ref("");
const prioridade = ref("todas");
const ordenarPor = ref("data_desc");
const statusFiltro = ref("todos");
const editarAberto = ref(false);
const draft = reactive({ id: null, tempoImpressao: "", pesoImpressao: null, valor: null });
let editingId = null;

function lerLocal() {
  try {
    const raw = JSON.parse(localStorage.getItem("pedidos") || "[]");
    // Backfill de prioridade em pedidos antigos
    pedidos.value = (raw || []).map((p) => ({
      ...p,
      prioridade: p.prioridade || "media",
      status: p.status || "novo",
      id: p.id || uid(),
      valor: p.valor ?? null,
    }));
    salvar();
  } catch (e) {
    pedidos.value = [];
  }
}

function recarregar() {
  lerLocal();
}

function limparTudo() {
  if (confirm("Deseja remover todos os pedidos?")) {
    localStorage.removeItem("pedidos");
    lerLocal();
  }
}

onMounted(() => {
  lerLocal();
});

const itensFiltrados = computed(() => {
  const texto = busca.value.toLowerCase();
  let lista = [...pedidos.value];

  if (texto) {
    lista = lista.filter((p) =>
      [p.nomeSolicitante, p.cor, p.marcaFilamento].filter(Boolean).some((v) => String(v).toLowerCase().includes(texto))
    );
  }

  if (prioridade.value !== "todas") {
    lista = lista.filter((p) => (p.prioridade || "media") === prioridade.value);
  }

  if (statusFiltro.value !== "todos") {
    lista = lista.filter((p) => (p.status || "novo") === statusFiltro.value);
  }

  // Ordenação
  if (ordenarPor.value === "data_desc") {
    lista.sort((a, b) => new Date(b.criadoEm) - new Date(a.criadoEm));
  } else if (ordenarPor.value === "data_asc") {
    lista.sort((a, b) => new Date(a.criadoEm) - new Date(b.criadoEm));
  } else if (ordenarPor.value === "prioridade") {
    const peso = { urgente: 4, alta: 3, media: 2, baixa: 1 };
    lista.sort((a, b) => peso[b.prioridade || "media"] - peso[a.prioridade || "media"]);
  } else if (ordenarPor.value === "nome") {
    lista.sort((a, b) => String(a.nomeSolicitante || "").localeCompare(String(b.nomeSolicitante || "")));
  }

  return lista;
});

function formatarData(iso) {
  try {
    return new Date(iso).toLocaleString();
  } catch (e) {
    return "-";
  }
}

function etiquetaPrioridade(p) {
  const map = { baixa: "Baixa", media: "Média", alta: "Alta", urgente: "Urgente" };
  return map[p || "media"];
}

function badgeClass(p) {
  const v = p || "media";
  if (v === "urgente") return "bg-red-100 text-red-800";
  if (v === "alta") return "bg-orange-100 text-orange-800";
  if (v === "media") return "bg-yellow-100 text-yellow-800";
  return "bg-green-100 text-green-800";
}

function uid() {
  return `${Date.now().toString(36)}-${Math.random().toString(36).slice(2, 8)}`;
}

function mostrarPeso(p) {
  const v = p?.pesoImpressao;
  return v === 0 || !!v ? String(v) : "-";
}

function mostrarTempo(p) {
  const v = p?.tempoImpressao;
  return v ? v : "-";
}

function mostrarValor(p) {
  const v = p?.valor;
  if (!(v === 0 || !!v)) return "-";
  try {
    return new Intl.NumberFormat('pt-BR', { style: 'currency', currency: 'BRL' }).format(Number(v));
  } catch (e) {
    return `R$ ${Number(v).toFixed(2)}`;
  }
}

function estado(p) {
  return p?.status || "novo";
}

function statusLabel(s) {
  const v = s || "novo";
  const map = {
    novo: "Não atendido",
    em_andamento: "Em andamento",
    pausado: "Pausado",
    cancelado: "Cancelado",
    concluido: "Concluído",
  };
  return map[v];
}

function statusBadge(s) {
  const v = s || "novo";
  if (v === "em_andamento") return "bg-blue-100 text-blue-800";
  if (v === "pausado") return "bg-indigo-100 text-indigo-800";
  if (v === "cancelado") return "bg-red-100 text-red-800";
  if (v === "concluido") return "bg-green-100 text-green-800";
  return "bg-gray-100 text-gray-800";
}

function salvar() {
  localStorage.setItem("pedidos", JSON.stringify(pedidos.value));
}

function atender(p) {
  p.status = "em_andamento";
  salvar();
}

function pausar(p) {
  p.status = "pausado";
  salvar();
}

function retomar(p) {
  p.status = "em_andamento";
  salvar();
}

function cancelar(p) {
  if (confirm("Confirmar cancelamento do pedido?")) {
    p.status = "cancelado";
    salvar();
  }
}

function concluir(p) {
  p.status = "concluido";
  salvar();
}

function abrirEditar(p) {
  editingId = p.id;
  draft.id = p.id;
  draft.tempoImpressao = p.tempoImpressao || "";
  draft.pesoImpressao = p.pesoImpressao ?? null;
  draft.valor = p.valor ?? null;
  editarAberto.value = true;
}

function fecharEditar() {
  editarAberto.value = false;
  editingId = null;
}

function salvarEdicao() {
  const idx = pedidos.value.findIndex((x) => x.id === editingId);
  if (idx === -1) return fecharEditar();

  // Sanitização simples
  const tempo = (draft.tempoImpressao || '').trim();
  const peso = draft.pesoImpressao === '' ? null : draft.pesoImpressao;
  const valor = draft.valor === '' ? null : draft.valor;

  pedidos.value[idx].tempoImpressao = tempo;
  pedidos.value[idx].pesoImpressao = (peso === null || isNaN(peso)) ? null : Number(peso);
  pedidos.value[idx].valor = (valor === null || isNaN(valor)) ? null : Number(valor);

  salvar();
  fecharEditar();
}

function mockarDados() {
  if (!confirm("Isto substituirá os pedidos existentes por dados de exemplo. Continuar?")) {
    return;
  }

  const agora = Date.now();
  const exemplos = [
    {
      id: uid(),
      criadoEm: new Date(agora - 1000 * 60 * 60 * 1).toISOString(),
      nomeSolicitante: "Maria Silva",
      cor: "Preto",
      marcaFilamento: "eSun",
      prioridade: "media",
      pesoImpressao: 125.5,
      tempoImpressao: "02:30",
      status: "em_andamento",
      valor: 45.9,
    },
    {
      id: uid(),
      criadoEm: new Date(agora - 1000 * 60 * 60 * 5).toISOString(),
      nomeSolicitante: "João Pedro",
      cor: "Azul",
      marcaFilamento: "3DPlus",
      prioridade: "alta",
      pesoImpressao: null, // sem peso
      tempoImpressao: "01:10",
      status: "novo",
      valor: null,
    },
    {
      id: uid(),
      criadoEm: new Date(agora - 1000 * 60 * 60 * 24).toISOString(),
      nomeSolicitante: "Ana Paula",
      cor: "Vermelho",
      marcaFilamento: "S3D",
      prioridade: "baixa",
      pesoImpressao: 78.2,
      tempoImpressao: "", // sem tempo
      status: "pausado",
      valor: 29.99,
    },
    {
      id: uid(),
      criadoEm: new Date(agora - 1000 * 60 * 30).toISOString(),
      nomeSolicitante: "Rafael Costa",
      cor: "Branco",
      marcaFilamento: "eSun",
      prioridade: "urgente",
      pesoImpressao: null, // sem peso
      tempoImpressao: "", // sem tempo
      status: "cancelado",
      valor: null,
    },
    {
      id: uid(),
      criadoEm: new Date(agora - 1000 * 60 * 60 * 3).toISOString(),
      nomeSolicitante: "Beatriz Lima",
      cor: "Cinza",
      marcaFilamento: "3DPlus",
      prioridade: "alta",
      pesoImpressao: 210,
      tempoImpressao: "05:45",
      status: "concluido",
      valor: 120,
    },
    {
      id: uid(),
      criadoEm: new Date(agora - 1000 * 60 * 2).toISOString(),
      nomeSolicitante: "Carlos Souza",
      cor: "Transparente",
      marcaFilamento: "S3D",
      prioridade: "media",
      pesoImpressao: 0,
      tempoImpressao: "00:50",
      status: "novo",
      valor: 10,
    },
  ];

  localStorage.setItem("pedidos", JSON.stringify(exemplos));
  lerLocal();
}
</script>

<style scoped></style>
