<template>
  <div>
    <alerta-component
      :visivel="alerta.visivel"
      :tipo="alerta.tipo"
      :titulo="alerta.titulo"
      :mensagem="alerta.mensagem"
      @fechar="alerta.visivel = false"
    />

    <loading-component
      v-if="carregando"
      mensagem="Buscando ofertas e catálogo de atacado..."
    />

    <template v-else>
      <section v-if="listaLimitados.length > 0" class="mb-5">
        <div class="d-flex align-items-center gap-2 mb-3">
          <h2 class="h4 fw-bold mb-0 text-primary">Destaques & Lote Limitado</h2>
          <span class="badge bg-danger">Últimas Unidades</span>
        </div>

        <div class="row row-cols-1 row-cols-md-2 g-4">
          <div v-for="item in listaLimitados" :key="item.id" class="col">
            <div class="card h-100 border-primary border-2 shadow card-limitado">
              <div class="position-relative">
                <img
                  :src="item.foto"
                  :alt="item.nome"
                  class="card-img-top"
                  style="height: 210px; object-fit: cover"
                  @error="fotoQuebrada"
                />
                <span
                  class="position-absolute top-0 start-0 m-2 badge bg-danger text-white fw-bold shadow-sm"
                >
                  ★ EDIÇÃO LIMITADA • ATACADO
                </span>
                <span
                  v-if="item.eh_novidade"
                  class="position-absolute top-0 end-0 m-2 badge bg-warning text-dark fw-bold shadow-sm"
                >
                  NOVO
                </span>
              </div>
              <div class="card-body d-flex flex-column">
                <div class="d-flex justify-content-between align-items-start mb-2">
                  <h3 class="h5 fw-bold mb-0 text-dark">{{ item.nome }}</h3>
                  <span class="badge bg-success fs-6">
                    R$ {{ Number(item.valor).toFixed(2).replace(".", ",") }}
                  </span>
                </div>
                <p class="card-text text-secondary small flex-grow-1">
                  {{ item.descricao }}
                </p>
                <button
                  @click="selecionar(item)"
                  class="btn btn-primary fw-bold w-100 mt-2"
                >
                  Garantir o meu agora
                </button>
              </div>
            </div>
          </div>
        </div>
      </section>

      <section>
        <h2 class="h4 fw-bold mb-3 text-dark">Catálogo de Produtos</h2>
        <div class="row row-cols-1 row-cols-md-2 row-cols-lg-3 g-4">
          <div v-for="produto in listaMenu" :key="produto.id" class="col">
            <div class="card h-100 shadow-sm border-0 position-relative">
              <img
                :src="produto.foto"
                :alt="produto.nome"
                class="card-img-top"
                style="height: 180px; object-fit: cover"
                @error="fotoQuebrada"
              />
              <span
                v-if="produto.eh_novidade"
                class="position-absolute top-0 end-0 m-2 badge bg-warning text-dark fw-bold shadow-sm"
              >
                NOVO
              </span>
              <div class="card-body d-flex flex-column">
                <div class="d-flex justify-content-between align-items-start mb-2">
                  <h3 class="h5 mb-0">{{ produto.nome }}</h3>
                  <span class="badge bg-primary">
                    R$ {{ Number(produto.valor).toFixed(2).replace(".", ",") }}
                  </span>
                </div>
                <p class="card-text text-muted small flex-grow-1">
                  {{ produto.descricao }}
                </p>
                <button
                  @click="selecionar(produto)"
                  class="btn btn-outline-primary fw-bold w-100 mt-2"
                >
                  Montar Pedido
                </button>
              </div>
            </div>
          </div>
        </div>
      </section>
    </template>
  </div>
</template>

<script>
import LoadingComponent from "@/components/LoadingComponent.vue";
import AlertaComponent from "@/components/AlertaComponent.vue";
import { API_URL, IMG_FALLBACK } from "@/config";

export default {
  name: "MenuView",
  components: {
    LoadingComponent,
    AlertaComponent,
  },
  data() {
    return {
      listaLimitados: [],
      listaMenu: [],
      carregando: false,
      alerta: {
        visivel: false,
        tipo: "erro",
        titulo: "",
        mensagem: "",
      },
    };
  },
  methods: {
    async consultarMenu() {
      this.carregando = true;
      try {
        const response = await fetch(`${API_URL}/menu`);
        if (!response.ok) throw new Error("Falha ao carregar o catálogo.");
        const jsonObj = await response.json();
        this.listaLimitados = jsonObj.limitado || [];
        this.listaMenu = jsonObj.produtos || [];
      } catch (error) {
        this.alerta = {
          visivel: true,
          tipo: "erro",
          titulo: "Erro ao conectar com o servidor",
          mensagem:
            "Não foi possível carregar os produtos. Verifique se a API (json-server) está rodando.",
        };
      } finally {
        this.carregando = false;
      }
    },
    fotoQuebrada(event) {
      event.target.onerror = null;
      event.target.src = IMG_FALLBACK;
    },
    selecionar(produtoSelecionado) {
      this.$router.push({
        path: "/config-pedido",
        query: {
          produto: encodeURIComponent(JSON.stringify(produtoSelecionado)),
        },
      });
    },
  },
  mounted() {
    this.consultarMenu();
  },
};
</script>

<style scoped>
.card-limitado {
  background: linear-gradient(180deg, #f0f7ff 0%, #ffffff 100%);
  transition: transform 0.2s ease;
}
.card-limitado:hover {
  transform: translateY(-3px);
}
</style>