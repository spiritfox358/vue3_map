<script setup>

import RightA from "@/views/home/right/modules/RightA.vue";
import RightB from "@/views/home/right/modules/RightB.vue";
</script>

<template>
  <div class="content_container">
    <RightA/>
    <RightB/>
  </div>
</template>

<style scoped lang="scss">
.content_container{
  position: absolute;
  background-color: rgb(0,0,0,0.2);
  top: 0;
  width: 25%;
  height: 100vh;
  right: 0;
  z-index: 451;
}
</style>