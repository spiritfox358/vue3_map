<script setup>
import MapTool from "@/tools/MapTool.js";
import "@/libs/leaflet/leaflet-trackplayer.js"

setTimeout(() => {
  // MapTool.initializeMap()
  MapTool.initializeDarkMapTrajectoryTrace()
  // MapTool.initializeMap3()
}, 300)
const trajectoryStart = () => {
  MapTool.trajectoryStart()
}
const trajectoryPause = () => {
  MapTool.trajectoryPause()
}
</script>
<template>
  <div id="map">
    <div class="control_panel">
      <div class="start" @click="trajectoryStart">Start</div>
      <div class="pause">Pause</div>
    </div>
  </div>
</template>
<style scoped lang="scss">
#map {
  height: 100vh;
  width: 100vw;
  position: relative;
}

#map::after {
  content: "";
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  //background: radial-gradient(
  //  transparent,
  //  rgba(0, 0, 0, 0.1),
  //  rgba(0, 0, 0, 0.3),
  //  rgba(0, 0, 0, 0.7),
  //  rgba(0, 0, 0, 1)
  //);
  z-index: 450;
  pointer-events: none; // penetrate event
  //animation: flashingAnimation 1s linear infinite alternate-reverse;
  //animation:flashingAnimation normal 1.5s infinite ease-in-out;
  animation: flashingAnimation 2s infinite both;
  //animation:flashingAnimation 3s infinite;
}

:deep(.leaflet-marker-icon) {
  //width: 1000px;
}

.control_panel {
  background-color: rgba(0, 0, 0, 0.3);
  height: 5rem;
  width: 100%;
  position: absolute;
  display: flex;
  justify-content: space-around;
  align-items: center;
  top: 0;
  left: 0;
  z-index: 550;

  .start {
    display: flex;
    align-items: center;
    justify-content: center;
    background-color: #8ed81f;
    border-radius: 50%;
    font-size: 1rem;
    width: 3.5rem;
    height: 3.5rem;
    font-weight: bold;
    color: white;
    cursor: pointer;
  }

  .pause {
    display: flex;
    align-items: center;
    justify-content: center;
    background-color: #e62c2c;
    border-radius: 50%;
    font-size: 1rem;
    width: 3.5rem;
    height: 3.5rem;
    font-weight: bold;
    color: white;
    cursor: pointer;
  }
}

@keyframes flashingAnimation {
  from {
    opacity: 0.1;
    background: radial-gradient(
        transparent,
        rgba(208, 0, 0, 0.1),
        rgba(208, 0, 0, 0.3),
        rgba(208, 0, 0, 0.7),
        rgba(208, 0, 0, 1)
    );
  }
  50% {
    opacity: 1;
    background: radial-gradient(
        transparent,
        rgba(208, 0, 0, 0.1),
        rgba(208, 0, 0, 0.3),
        rgba(208, 0, 0, 0.7),
        rgba(208, 0, 0, 1)
    );
  }
  to {
    opacity: 0.1;
    background: radial-gradient(
        transparent,
        rgba(208, 0, 0, 0.1),
        rgba(208, 0, 0, 0.3),
        rgba(208, 0, 0, 0.7),
        rgba(208, 0, 0, 1)
    );
  }

}
</style>