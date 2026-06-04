<script setup>
    import ActionCard from './ActionCard.vue';
    import { UserPlusIcon, UsersIcon, ChartBarIcon } from '@heroicons/vue/24/outline';
    
</script>

<template>
    <section class="container mt-5">
        <div class="row">
            <div class="col-md-4">
                <ActionCard titre="Ajouter un étudiant" 
                            description="Enregistrez un nouvel étudiant avec ses notes"
                            textbutton="Commencer"
                            :iconmodele="UserPlusIcon"
                            backgrdicon="bg-primary"
                            class="bg-blue-light"
                            >
                </ActionCard>
            </div>
            <div class="col-md-4">
                <ActionCard titre="Liste des étudiants" 
                            description="Consultez et modifiez les informations"
                            :iconmodele="UsersIcon"
                            backgrdicon="bg-success"
                            class="bg-opacity-10">
                </ActionCard>
            </div>    
            <div class="col-md-4">    
                <ActionCard titre="Bilan de la classe" 
                            description="Visualisez les statistiques et graphique"
                            :iconmodele="ChartBarIcon"
                            backgrdicon="bg-purple"
                            style="background-color: #E2D9F3;">
                </ActionCard>
            </div>
        </div>
    </section>
</template>

<style>
    .bg-blue-light{
        background-color: #cfe2ff;
    }
    .bg-opacity-10{
        background-color: #dcfce7;
    }
    .bg-success{
        background-color: #DBE456 ;
    }
    .bg-purple{
        background-color: #7C3AED ;
    }
    
</style>