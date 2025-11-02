<template>
  <p class="text-center mt-5">
    {{ label }}
    <NuxtLink :to="routePath" class="text-primary ml-1">{{
      routeLabel
    }}</NuxtLink>
  </p>
</template>

<script lang="ts" setup>
defineProps<{
  label: string;
  routeLabel: string;
  routePath: string;
}>();
</script>
