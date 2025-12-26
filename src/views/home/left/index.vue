<script setup>

import LeftA from "@/views/home/left/modules/LeftA.vue";
import LeftB from "@/views/home/left/modules/LeftB.vue";
</script>

<template>
  <div class="content_container">
    <LeftA/>
    <LeftB/>
  </div>
</template>

<style scoped lang="scss">
.content_container{
  position: absolute;
  background-color: rgb(0,0,0,0.2);
  top: 0;
  width: 25%;
  height: 100vh;
  left: 0;
  z-index: 451;
}
</style>