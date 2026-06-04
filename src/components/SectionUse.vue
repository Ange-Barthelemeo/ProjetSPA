<script setup>
    import { BookOpenIcon, CalculatorIcon, ChartBarIcon, DocumentIcon } from '@heroicons/vue/24/outline';
</script>

<template>
    <section class="container mt-5 p-4 rounded-4 shadow">
        <p class="fw-bold fs-4">Fonctionnalités principales</p>
        <div class="d-flex align-items-center gap-5">
            <div class="d-flex align-items-center gap-3">
                <BookOpenIcon class="UseIcon" style="background-color: #cfe2ff; color: #0d6efd; border-radius: 10%; " ></BookOpenIcon>
                <div>
                    <p class="fw-bold mb-1">Gestion complète</p>
                    <p class="mb-O">Ajouts, modifications et suppressions faciles</p>
                </div>
            </div>
            
            <div class="d-flex align-items-center gap-3">
                <CalculatorIcon class="UseIcon" style="background-color: #D1E7DD; border-radius: 10%; color: #DBE456 ;"> ></CalculatorIcon>
                <div>
                    <p class="fw-bold mb-1">Calcul automatique</p>
                    <p class="mb-O">Moyenne et statut d'admission</p>
                </div>
            </div>
            
            <div class="d-flex align-items-center gap-3">
                <ChartBarIcon class="UseIcon" style="background-color: #E2D9F3; color: #7C3AED; border-radius: 10%;"></ChartBarIcon>
                <div>
                    <p class="fw-bold mb-1">Statistiques visuelles</p>
                    <p class="mb-O">Graphiques et bilans detaillés</p>
                </div>
            </div>

            <div class="d-flex align-items-center gap-3">
                <DocumentIcon class="UseIcon" style="background-color: #FFE5B4; color: #FFB74D; border-radius: 10%;"></DocumentIcon>
                <div>
                    <p class="fw-bold mb-1">Interface intuitive</p>
                    <p class="mb-O">Navigation simple et efficace</p>
                </div>
            </div>
        </div>
        
    </section>
</template>
<style scoped>
    .UseIcon{
        width: 30px;
        height: 30px;
    }
    


</style>