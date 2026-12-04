<template>
  <div>
    <!-- Seção de Itens Limitados (Requisito 1.2) -->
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
              />
              <span
                class="position-absolute top-0 start-0 m-2 badge bg-danger text-white fw-bold shadow-sm"
              >
                ★ EDIÇÃO LIMITADA • ATACADO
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

    <!-- Catálogo Geral da DM Distribuidor -->
    <section>
      <h2 class="h4 fw-bold mb-3 text-dark">Catálogo de Produtos</h2>
      <div class="row row-cols-1 row-cols-md-2 row-cols-lg-3 g-4">
        <div v-for="produto in listaMenu" :key="produto.id" class="col">
          <div class="card h-100 shadow-sm border-0">
            <img
              :src="produto.foto"
              :alt="produto.nome"
              class="card-img-top"
              style="height: 180px; object-fit: cover"
            />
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
  </div>
</template>

<script>
export default {
  name: "MenuView",
  data() {
    return {
      listaLimitados: [],
      listaMenu: [],
    };
  },
  methods: {
    async consultarMenu() {
      const response = await fetch("http://localhost:3000/menu");
      const jsonObj = await response.json();
      this.listaLimitados = jsonObj.limitado || [];
      this.listaMenu = jsonObj.produtos || [];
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