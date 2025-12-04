<template>
  <div id="app">
    <TheNavbar />

    <RouterView />
  </div>
</template>

<script>

import { RouterView } from 'vue-router';
import TheNavbar from '@/components/TheNavbar.vue';

export default {
  name: 'App',
  
  components: {
    TheNavbar,
    RouterView
  }
}
</script>

<style>
        @import url('https://fonts.google.com/share?selection.family=Inter:ital,opsz,wght@0,14..32,100..900;1,14..32,100..900');
</style>