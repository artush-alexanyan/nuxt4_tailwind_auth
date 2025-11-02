<template>
  <div>
    <div
      class="flex items-center justify-center h-screen bg-primary text-white"
    >
      <div class="w-lg flex flex-col items-center text-center space-y-5">
        <h2>Welcome</h2>
        <NuxtLink to="/auth/login">
          <BaseButton variant="secondary" label="Login"></BaseButton>
        </NuxtLink>
      </div>
    </div>
  </div>
</template>

<script lang="ts" setup>
const { data } = await useFetch("/api/hello");
if (data) {
  console.log("data", data);
}
</script>
