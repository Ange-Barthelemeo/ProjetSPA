<script setup>
    defineProps({
        titre: String,
        description: String,
        iconmodele: Object,
        IconClass:String,
        backgrdicon: String,
    })
    
</script>

<template>
    <section class="card shadow-sm border-0 rounded-4 p-4">
        <div class="mb-3 text-center mt-2">
            <component :is="iconmodele" class="icon container shadow" :class="backgrdicon"></component>
        </div> 
        <h5 class="fw-bold text-center mb-2 mt-2">{{ titre }}</h5>
        <p class="text-muted text-center mb-4 mt-2">{{ description }}</p>
    </section>
</template>
<style scoped>
    .icon{
        width: 50px;
        height: 50px;
        color: white;
        border-radius: 15%;
    }
    .fleche{
        height: 20px;
        width: 20px;
    }
    .card:hover{
        transform: scale(1.05);
    }
</style>