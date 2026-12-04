<template>
  <div
    class="text-white py-5 dm-banner border-bottom"
    :style="{
      background:
        'linear-gradient(95deg, rgba(0, 74, 173, 0.94) 0%, rgba(0, 102, 230, 0.82) 60%, rgba(10, 25, 47, 0.75) 100%), url(https://images.unsplash.com/photo-1550009158-9ebf69173e03?auto=format&fit=crop&w=1400&q=80) center/cover',
    }"
  >
    <div class="container text-start py-2">
      <div class="d-flex flex-wrap gap-2 mb-2">
        <span class="badge bg-white text-primary fw-bold">PREÇO DE ATACADO</span>
        <span class="badge bg-danger text-white fw-bold">ATÉ 6X SEM JUROS</span>
      </div>
      <h1 class="fw-bolder display-6 text-white mb-1">DM DISTRIBUIDOR</h1>
      <p class="text-white mb-1 fs-5 fw-semibold">
        TUDO EM UM SÓ LUGAR! Eletrônicos, Receptores, Acessórios e Variedades.
      </p>
      <small class="text-white-50">
        QNN 18 Conjunto E Lote 01 • Seguidor @dm_shopstore paga preço de atacado
      </small>
    </div>
  </div>
</template>

<script>
export default {
  name: "BannerComponent",
};
</script>