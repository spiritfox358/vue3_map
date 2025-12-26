<script setup>
  import MapTool from "@/tools/MapTool.js";
  import Left from '@/views/home/left/index.vue'
  import Right from '@/views/home/right/index.vue'

  setTimeout(()=>{
    // MapTool.initializeMap()
    MapTool.initializeDarkMap()
    // MapTool.initializeMap3()
  },300)
</script>
<template>
<div id="map">
  <Left/>
  <Right/>
</div>
</template>
<style scoped lang="scss">
#map {
  height: 100vh;
  width: 100vw;
}

#map::after {
  content: "";
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  background: radial-gradient(
    transparent,
    rgba(0, 0, 0, 0.1),
    rgba(0, 0, 0, 0.3),
    rgba(0, 0, 0, 0.7),
    rgba(0, 0, 0, 1)
  );
  z-index: 450;
  pointer-events: none; // penetrate event
}

:deep(.leaflet-marker-icon){
  //width: 1000px;
}
</style>