<template>
  <div class="flex flex-col gap-1">
    <label v-if="label" class="text-base text-gray-600">
      {{ label }}
    </label>

    <div
      class="flex items-center gap-2 px-5 py-4 border border-gray-200 rounded-md bg-white focus-within:ring-2 focus-within:ring-primary focus-within:border-transparent"
    >
      <slot name="start" />

      <input
        v-bind="$attrs"
        :type="type"
        class="flex-1 outline-none text-base bg-transparent"
      />

      <slot name="end" />
    </div>
  </div>
</template>

<script setup lang="ts">
withDefaults(
  defineProps<{
    label?: string;
    type?: "text" | "password" | "email" | "url";
  }>(),
  {
    label: "Lable for input",
    type: "text",
  }
);
</script>
