<script setup>
  import { AcademicCapIcon, UserPlusIcon, UsersIcon, ChartBarIcon} from '@heroicons/vue/24/outline';
</script>

<template>
  <section>
    <div class="d-flex align-items-center gap-3 mt-3">
      <AcademicCapIcon class="Icontitle p-3"></AcademicCapIcon>
      <p class="fw-bold mb-1 display-8">Gestion des Étudiants</p>
    </div>
    <nav class="mt-4">
      <div class="d-flex align-items-center gap-3">
        <AcademicCapIcon class="navIcon"></AcademicCapIcon>
        <router-link class="nav-link" to="/">Accueil</router-link>
      </div>
      <div class="d-flex align-items-center gap-3 mt-3">
        <UserPlusIcon  class="navIcon"></UserPlusIcon>
        <router-link class="nav-link" to="/ajout">Ajouter un étudiant</router-link>
      </div>
      <diV class="d-flex align-items-center gap-3 mt-3">
        <UsersIcon  class="navIcon"></UsersIcon>
        <router-link class="nav-link" to="">Liste des étudiants</router-link>
      </diV>
      <div class="d-flex align-items-center gap-3 mt-3">
        <ChartBarIcon  class="navIcon"></ChartBarIcon>
        <router-link class="nav-link" to="">Liste des étudiants</router-link>
      </div>
    </nav>
  </section>
</template>

<style scoped>
  .navIcon{
    width: 20px;
    height: 20px;
  }
  .Icontitle{
    width: 50px;
    height: 50px;
    background-color: #cfe2ff;
    color: #0d6efd;
    border-radius: 10%;
  }
  .nav-link:hover{
    text-decoration: underline;
    background-color: #cfe2ff;
  }

</style>
