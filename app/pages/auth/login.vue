<template>
  <div>
    <AuthContainer>
      <h2 class="2xl:text-4xl lg:text-3xl text-2xl text-center mb-5">Login</h2>
      <div class="flex flex-col items w-full space-y-5">
        <BaseInput
          label="Email"
          type="email"
          placeholder="Enter account email address"
          v-model="email"
        >
          <template #start>
            <Icon name="heroicons:at-symbol" />
          </template>
        </BaseInput>

        <BaseInput
          label="Password"
          :type="showPassword ? 'text' : 'password'"
          placeholder="Enter account password"
          v-model="password"
        >
          <template #start>
            <Icon name="heroicons:lock-closed" />
          </template>
          <template #end>
            <button @click.prevent="showPassword = !showPassword" type="button">
              <Icon name="heroicons:eye" v-if="showPassword" />
              <Icon name="heroicons:eye-slash" v-else />
            </button>
          </template>
        </BaseInput>
        <BaseButton type="submit" label="Login" />
      </div>
      <AuthBottomNav
        label="Dont have an account? - "
        route-label="Create account"
        route-path="/auth/register"
      />
    </AuthContainer>
  </div>
</template>
<script lang="ts" setup>
import { ref } from "vue";
import AuthContainer from "~/components/auth/AuthContainer.vue";
import BaseButton from "~/components/base/BaseButton.vue";
import BaseInput from "~/components/base/BaseInput.vue";

const email = ref<string>("");
const password = ref<string>("");
const showPassword = ref<boolean>(false);
</script>
