<script setup lang="ts">
  defineProps<{
    href?:string
    variant?: 'default' | 'outline'
    size?: 'default' | 'small'
  }>()

  const emit = defineEmits(['clickAndHover'])

  function handleClickAndHover() {
    emit('clickAndHover')
  }
</script>

<template>
  <a
    v-if="href"
    href=""
    class="button"
    :class="{ '-outline': variant === 'outline', '-small': size === 'small' }"
    @click="handleClickAndHover"
    @mouseenter="handleClickAndHover"
  >
    <slot></slot>
  </a>
</template>
