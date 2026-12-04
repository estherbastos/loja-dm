<template>
  <nav class="navbar navbar-dark dm-navbar border-bottom border-white border-2 shadow-sm">
    <div class="container">
      <router-link to="/" class="navbar-brand fw-bold d-flex align-items-center gap-2 text-white">
        <img
          src="/img/logo_dm.png"
          alt="Logo DM Distribuidor"
          width="44"
          height="44"
          class="rounded-circle bg-white shadow-sm"
        />
        <div class="lh-1">
          <span class="d-block fs-5 fw-bold">DM DISTRIBUIDOR</span>
          <small class="text-white-50" style="font-size: 0.72rem">@dm_shopstore • Tudo em um só lugar</small>
        </div>
      </router-link>
      <div class="navbar-nav flex-row gap-3 align-items-center">
        <router-link class="nav-link fw-semibold px-2" to="/menu">Catálogo Atacado</router-link>
        <router-link class="nav-link fw-semibold px-2" to="/pedidos">Pedidos</router-link>
      </div>
    </div>
  </nav>
</template>

<script>
export default {
  name: "NavBarComponent",
};
</script>

<style scoped>
.dm-navbar {
  background: linear-gradient(90deg, #004aad 0%, #0066e6 100%);
}
.nav-link {
  color: rgba(255, 255, 255, 0.85) !important;
  border-radius: 6px;
  transition: all 0.2s;
}
.nav-link:hover,
.nav-link.router-link-active {
  color: #004aad !important;
  background-color: #ffffff;
}
</style>