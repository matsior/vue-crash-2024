<script setup lang="ts">
import JobListings from "@/components/JobListings.vue";
import Hero from "@/components/Hero.vue";
import HomeCards from "@/components/HomeCards.vue";
</script>

<template>
  <Hero title="Test Title" subtitle="Test Subtitle"/>
  <HomeCards/>
  <JobListings :limit="3" :showButton="true"/>
</template>
