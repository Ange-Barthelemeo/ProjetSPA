<script setup>
  import SectionTitle from '@/components/SectionTitle.vue';
  import SectionAction from '@/components/SectionAction.vue';
  import SectionUse from '@/components/SectionUse.vue';
  //import SectionNav from '@/components/SectionNav.vue';
</script>

<template>
  <SectionTitle></SectionTitle>
  <section class="container mt-5 ">
    <p class="fw-bold fs-4">Que souhaitez-vous faire ?</p>
  </section>
  <SectionAction></SectionAction>
  <SectionUse></SectionUse>
</template>



