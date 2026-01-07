<!-- app/components/Scene3D.vue -->
<script setup lang="ts">
import { TresCanvas } from "@tresjs/core";
import { OrbitControls, Box } from "@tresjs/cientos";
import { ref } from "vue";

const boxRef = ref();
</script>

<template>
  <TresCanvas clear-color="#202020">
    <!-- Camera -->
    <TresPerspectiveCamera :position="[3, 3, 3]" :look-at="[0, 0, 0]" />

    <!-- Lights -->
    <TresAmbientLight :intensity="0.5" />
    <TresDirectionalLight :position="[3, 3, 3]" :intensity="1" />

    <!-- 3D Objects -->
    <Box ref="boxRef" :args="[1, 1, 1]">
      <TresMeshStandardMaterial color="#4F46E5" />
    </Box>

    <!-- Sphere -->
    <TresMesh :position="[-2, 0, 0]">
      <TresSphereGeometry :args="[0.5, 32, 32]" />
      <TresMeshStandardMaterial color="#EC4899" />
    </TresMesh>

    <!-- Ground Plane -->
    <TresMesh :rotation="[-Math.PI / 2, 0, 0]" :position="[0, -1, 0]">
      <TresPlaneGeometry :args="[10, 10]" />
      <TresMeshStandardMaterial color="#10B981" />
    </TresMesh>

    <!-- Controls -->
    <OrbitControls />
  </TresCanvas>
</template>

<style scoped>
canvas {
  width: 100%;
  height: 100vh;
}
</style>
