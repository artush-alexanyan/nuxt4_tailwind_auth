<template>
  <button
    :type="type"
    :class="[
      'inline-flex items-center justify-center rounded-xl transition-all duration-300',
      sizeClass,
      variantClass,
    ]"
  >
    {{ label }}
  </button>
</template>

<script setup lang="ts">
import { computed } from "vue";

const props = withDefaults(
  defineProps<{
    label?: string;
    variant?: "primary" | "secondary" | "text";
    type?: "button" | "submit";
    size?: "sm" | "md" | "lg" | "xl";
  }>(),
  {
    label: "Button",
    variant: "primary",
    size: "md",
  }
);

const variantClass = computed(() => {
  switch (props.variant) {
    case "primary":
      return "bg-primary text-white hover:bg-secondary px-5 py-4";
    case "secondary":
      return "bg-secondary text-gray-200 hover:bg-gray-300 hover:text-black px-5 py-4";
    case "text":
      return "bg-transparent text-black p-0";
    default:
      return "";
  }
});

const sizeClass = computed(() => {
  switch (props.size) {
    case "sm":
      return "text-sm px-3 py-1.5";
    case "md":
      return "px-4 py-2";
    case "lg":
      return "text-base px-5 py-2.5";
    case "xl":
      return "text-lg px-6 py-3";
    default:
      return "";
  }
});
</script>
