<script setup>
import { RouterView } from 'vue-router'
import SectionNav from './components/SectionNav.vue';
</script>

<template>
  <div class="d-flex min-vh-100">
    <diV class="p-3 bg-white shadow " style="width: 350px;">
      <SectionNav></SectionNav>
    </diV>
    <div class="flex-grow-1">
      <RouterView />
    </div>
  </div>
</template>


