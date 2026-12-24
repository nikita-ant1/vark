<template>
  <div class="privacy">
    <a class="privacy__link" :href="privacyPolicyHref" target="_blank">
      Политика конфиденциальности
    </a>
    <a class="privacy__link" :href="agreePolicyHref" target="_blank">
      Согласие на обработку персональных данных
    </a>
  </div>
</template>

<script setup lang="ts">
  const { privacyPolicyHref, agreePolicyHref } = storeToRefs(useContactsStore());
</script>

<style scoped lang="scss">
  .privacy {
    display: flex;
    flex-direction: column;
    gap: 8px;

    &__link {
      width: fit-content;
      @apply tw-text-text-gray;

      @include sm {
        font-size: 14px;
      }

      &:hover {
        @apply tw-text-white tw-underline;
      }
    }
  }
</style>
