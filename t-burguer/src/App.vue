<template>
  <div class="min-vh-100 d-flex flex-column bg-light">
    <nav-bar-component />
    <banner-component />
    <main class="container my-4 flex-grow-1">
      <router-view />
    </main>
    <footer class="text-center py-3 text-muted small border-top bg-white">
      DM Distribuidor (@dm_shopstore) — Eletrônicos & Variedades
    </footer>
  </div>
</template>

<script>
import BannerComponent from "./components/BannerComponent.vue";
import NavBarComponent from "./components/NavBarComponent.vue";

export default {
  name: "App",
  components: { BannerComponent, NavBarComponent },
};
</script>

<style>
#app {
  font-family: "Segoe UI", Roboto, Helvetica, Arial, sans-serif;
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
  color: #1e293b;
}
</style>