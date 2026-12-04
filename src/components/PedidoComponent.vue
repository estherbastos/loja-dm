<template>
  <div class="mx-auto" style="max-width: 720px">
    <alerta-component
      :visivel="alerta.visivel"
      :tipo="alerta.tipo"
      :titulo="alerta.titulo"
      :mensagem="alerta.mensagem"
      :listaItens="alerta.camposFaltantes"
      @fechar="alerta.visivel = false"
    />

    <loading-component
      v-if="carregando"
      mensagem="Carregando opções do pedido..."
    />

    <div v-else class="card shadow-sm border-0">
      <img
        :src="
          produto
            ? produto.foto
            : 'https://images.unsplash.com/photo-1550009158-9ebf69173e03?auto=format&fit=crop&w=800&q=80'
        "
        class="card-img-top"
        style="height: 220px; object-fit: cover"
        alt="Produto selecionado"
        @error="fotoQuebrada"
      />
      <div class="card-body p-4">
        <div class="d-flex justify-content-between align-items-center mb-2">
          <h2 class="card-title h4 fw-bold mb-0">
            {{ produto ? produto.nome : "Nenhum produto selecionado" }}
          </h2>
          <span v-if="produto" class="badge bg-success fs-6">
            R$ {{ Number(produto.valor).toFixed(2).replace(".", ",") }}
          </span>
        </div>
        <p v-if="produto" class="text-muted small mb-4">
          {{ produto.descricao }}
        </p>

        <form @submit.prevent="criarPedido">
          <div class="mb-3">
            <label class="form-label fw-bold">Nome do Cliente *</label>
            <input
              v-model="nomeCliente"
              type="text"
              class="form-control"
              placeholder="Digite seu nome completo"
            />
          </div>

          <div class="mb-3">
            <label class="form-label fw-bold">Forma de Entrega / Retirada *</label>
            <select v-model="entregaSelecionada" class="form-select">
              <option value="" disabled>Selecione uma opção</option>
              <option
                v-for="entrega in listaTiposEntrega"
                :key="entrega.id"
                :value="entrega"
              >
                {{ entrega.descricao }}
              </option>
            </select>
          </div>

          <div class="mb-3">
            <label class="form-label fw-bold">Acessórios Opcionais</label>
            <div class="row g-2">
              <div
                v-for="acessorio in listaAcessorios"
                :key="acessorio.id"
                class="col-12 col-md-6"
              >
                <div class="form-check border rounded p-2 ps-5 bg-light">
                  <input
                    class="form-check-input"
                    type="checkbox"
                    :id="'acessorio-' + acessorio.id"
                    :value="acessorio"
                    v-model="acessoriosSelecionados"
                  />
                  <label
                    class="form-check-label w-100 d-flex justify-content-between"
                    :for="'acessorio-' + acessorio.id"
                  >
                    <span>{{ acessorio.nome }}</span>
                    <span class="text-success fw-semibold">
                      +R$ {{ Number(acessorio.valor).toFixed(2).replace(".", ",") }}
                    </span>
                  </label>
                </div>
              </div>
            </div>
          </div>

          <div class="mb-4">
            <label class="form-label fw-bold">Cabos & Energia</label>
            <div class="row g-2">
              <div
                v-for="cabo in listaCabosEnergia"
                :key="cabo.id"
                class="col-12 col-md-6"
              >
                <div class="form-check border rounded p-2 ps-5 bg-light">
                  <input
                    class="form-check-input"
                    type="checkbox"
                    :id="'cabo-' + cabo.id"
                    :value="cabo"
                    v-model="cabosSelecionados"
                  />
                  <label
                    class="form-check-label w-100 d-flex justify-content-between"
                    :for="'cabo-' + cabo.id"
                  >
                    <span>{{ cabo.nome }}</span>
                    <span class="text-success fw-semibold">
                      +R$ {{ Number(cabo.valor).toFixed(2).replace(".", ",") }}
                    </span>
                  </label>
                </div>
              </div>
            </div>
          </div>

          <div class="d-flex justify-content-between align-items-center border-top pt-3">
            <div>
              <span class="text-muted small d-block">Total estimado (até 6x sem juros)</span>
              <span class="h4 fw-bold text-primary mb-0">R$ {{ valorTotal }}</span>
            </div>
            <button
              type="submit"
              class="btn btn-primary btn-lg fw-bold px-4"
              :disabled="enviando"
            >
              {{ enviando ? "Enviando..." : "Finalizar Pedido" }}
            </button>
          </div>
        </form>
      </div>
    </div>
  </div>
</template>

<script>
import LoadingComponent from "@/components/LoadingComponent.vue";
import AlertaComponent from "@/components/AlertaComponent.vue";
import { API_URL, IMG_FALLBACK } from "@/config";

export default {
  name: "PedidoComponent",
  components: {
    LoadingComponent,
    AlertaComponent,
  },
  props: {
    produto: { type: Object, default: null },
  },
  data() {
    return {
      listaTiposEntrega: [],
      listaAcessorios: [],
      listaCabosEnergia: [],
      entregaSelecionada: "",
      nomeCliente: "",
      acessoriosSelecionados: [],
      cabosSelecionados: [],
      carregando: false,
      enviando: false,
      alerta: {
        visivel: false,
        tipo: "alerta",
        titulo: "",
        mensagem: "",
        camposFaltantes: [],
      },
    };
  },
  computed: {
    valorTotal() {
      const base = this.produto ? Number(this.produto.valor) : 0;
      const totalAcessorios = this.acessoriosSelecionados.reduce(
        (acc, item) => acc + Number(item.valor),
        0
      );
      const totalCabos = this.cabosSelecionados.reduce(
        (acc, item) => acc + Number(item.valor),
        0
      );
      return (base + totalAcessorios + totalCabos).toFixed(2).replace(".", ",");
    },
  },
  methods: {
    fotoQuebrada(event) {
      event.target.onerror = null;
      event.target.src = IMG_FALLBACK;
    },
    async carregarOpcoes() {
      this.carregando = true;
      try {
        const [resEntrega, resOpcionais] = await Promise.all([
          fetch(`${API_URL}/tipos_entrega`),
          fetch(`${API_URL}/opcionais`),
        ]);
        if (!resEntrega.ok || !resOpcionais.ok) {
          throw new Error("Erro ao buscar opções.");
        }
        this.listaTiposEntrega = await resEntrega.json();
        const opcionais = await resOpcionais.json();
        this.listaCabosEnergia = opcionais.cabos_energia || [];
        this.listaAcessorios = opcionais.acessorios || [];
      } catch (error) {
        this.alerta = {
          visivel: true,
          tipo: "erro",
          titulo: "Erro de comunicação",
          mensagem: "Não foi possível carregar as opções de entrega e acessórios.",
          camposFaltantes: [],
        };
      } finally {
        this.carregando = false;
      }
    },
    validarCamposObrigatorios() {
      const faltantes = [];
      if (!this.produto) {
        faltantes.push("Produto (volte ao catálogo e selecione um item)");
      }
      if (!this.nomeCliente || !this.nomeCliente.trim()) {
        faltantes.push("Nome do Cliente");
      }
      if (!this.entregaSelecionada) {
        faltantes.push("Forma de Entrega / Retirada");
      }

      if (faltantes.length > 0) {
        this.alerta = {
          visivel: true,
          tipo: "alerta",
          titulo: "Campos obrigatórios não preenchidos",
          mensagem: "Por favor, preencha os seguintes campos antes de finalizar o pedido:",
          camposFaltantes: faltantes,
        };
        window.scrollTo({ top: 0, behavior: "smooth" });
        return false;
      }
      return true;
    },
    async criarPedido() {
      this.alerta.visivel = false;
      if (!this.validarCamposObrigatorios()) return;

      this.enviando = true;
      const novoPedido = {
        nome: this.nomeCliente.trim(),
        entrega: this.entregaSelecionada,
        acessorios: this.acessoriosSelecionados,
        cabos_energia: this.cabosSelecionados,
        produto: this.produto,
        statusId: 6,
      };

      try {
        const response = await fetch(`${API_URL}/pedidos`, {
          method: "POST",
          headers: { "Content-Type": "application/json" },
          body: JSON.stringify(novoPedido),
        });

        if (!response.ok) throw new Error("Erro ao salvar pedido.");

        this.$router.push({
          path: "/pedidos",
          query: { notificacao: "criado", cliente: novoPedido.nome },
        });
      } catch (error) {
        this.alerta = {
          visivel: true,
          tipo: "erro",
          titulo: "Falha ao registrar pedido",
          mensagem: "Ocorreu um erro ao enviar seu pedido. Tente novamente.",
          camposFaltantes: [],
        };
      } finally {
        this.enviando = false;
      }
    },
  },
  mounted() {
    this.carregarOpcoes();
  },
};
</script>