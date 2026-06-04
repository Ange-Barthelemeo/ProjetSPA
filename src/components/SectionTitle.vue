<script setup>
  //import NavBar from '../components/NavBar.vue';
  import  {AcademicCapIcon} from '@heroicons/vue/24/outline'
  import {UsersIcon} from '@heroicons/vue/24/outline'
</script>

<template>
    
      <NavBar />

      <!--SectionTitle-->
      <section class="bg-primary p-4 container mt-5 rounded-5 shadow">
        <div class="d-flex align-items-center gap-3">
          <AcademicCapIcon class="logo p-3"></AcademicCapIcon>
          <div>
            <h1 class="display-6">Gestion des Étudiants</h1>
            <p>Simplifiez le suivi academique de vos etudiants</p>
          </div>
        </div>
      </section>

</template>

<style scoped>

  p{
    color: white;
    margin-top: 15px;
  }

  h1{
    color: white;
    font-weight: bold;
    margin-top: 10px;
  }

  .logo{
    width: 60px;
    height: 70px;
    background-color: white;
    border-radius: 10%;
  }

  .UserIcon{
    color: white;
    height: 20px;
    width: 20px;
  }

  
</style>