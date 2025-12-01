<script setup lang="ts">
  import MyButton from '@/Composants/MyButton.vue';
</script>

<template>
  <main>
    <h1>HP</h1>
    <MyButton
      @clickAndHover="
      () => {
        console.log('Button clicked')
      }">Click Me 2</MyButton>
  </main>
</template>
