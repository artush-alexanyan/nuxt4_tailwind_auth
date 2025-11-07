<template>
  <div>
    <AuthContainer>
      <h2 class="2xl:text-4xl lg:text-3xl text-2xl text-center mb-5">
        Create account
      </h2>
      <div class="flex flex-col items w-full space-y-5">
        <div class="grid md:grid-cols-1 gri-cols-1 gap-5">
          <BaseInput
            label="First name"
            type="text"
            placeholder="Enter your first name"
            v-model="firstName"
          >
            <template #start>
              <Icon name="heroicons:user" />
            </template>
          </BaseInput>
          <BaseInput
            label="Last name"
            type="text"
            placeholder="Enter your last name"
            v-model="lastName"
          >
            <template #start>
              <Icon name="heroicons:user" />
            </template>
          </BaseInput>
        </div>
        <BaseInput
          label="Email"
          type="email"
          placeholder="Enter valid email address"
          v-model="email"
        >
          <template #start>
            <Icon name="heroicons:at-symbol" />
          </template>
        </BaseInput>

        <BaseInput
          label="Password"
          :type="showPassword ? 'text' : 'password'"
          placeholder="Create strong password"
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
        label="Already have an account? - "
        route-label="Login here"
        route-path="/auth/login"
      />
    </AuthContainer>
  </div>
</template>
<script lang="ts" setup>
import { ref } from "vue";
import AuthContainer from "~/components/auth/AuthContainer.vue";
import BaseButton from "~/components/base/BaseButton.vue";
import BaseInput from "~/components/base/BaseInput.vue";

const firstName = ref<string>("");
const lastName = ref<string>("");
const email = ref<string>("");
const password = ref<string>("");
const showPassword = ref<boolean>(false);
</script>
