<!-- app/components/AnimatedScene.vue -->
<script setup lang="ts">
import { TresCanvas } from "@tresjs/core";
import { OrbitControls } from "@tresjs/cientos";
import { ref, onMounted, onUnmounted } from "vue";

const boxRef = ref();
const sphereRef = ref();
let startTime = Date.now();
let animationId: number;

const animate = () => {
  const elapsed = (Date.now() - startTime) / 1000;

  if (boxRef.value) {
    boxRef.value.rotation.y = elapsed * 0.5;
    boxRef.value.rotation.x = elapsed * 0.3;
  }

  if (sphereRef.value) {
    sphereRef.value.position.y = Math.sin(elapsed) * 0.5;
  }

  animationId = requestAnimationFrame(animate);
};

onMounted(() => {
  animate();
});

onUnmounted(() => {
  if (animationId) {
    cancelAnimationFrame(animationId);
  }
});
</script>

<template>
  <TresCanvas clear-color="#1a1a1a">
    <TresPerspectiveCamera :position="[5, 5, 5]" />

    <!-- Lights -->
    <TresAmbientLight :intensity="0.5" />
    <TresPointLight :position="[3, 3, 3]" :intensity="1" />
    <TresPointLight :position="[-3, -3, -3]" :intensity="0.5" color="#ff00ff" />

    <!-- Animated Box -->
    <TresMesh ref="boxRef" :position="[0, 0, 0]">
      <TresBoxGeometry :args="[1, 1, 1]" />
      <TresMeshStandardMaterial
        color="#4F46E5"
        :metalness="0.5"
        :roughness="0.2"
      />
    </TresMesh>

    <!-- Animated Sphere -->
    <TresMesh ref="sphereRef" :position="[-2, 0, 0]">
      <TresSphereGeometry :args="[0.5, 32, 32]" />
      <TresMeshStandardMaterial
        color="#EC4899"
        :metalness="0.8"
        :roughness="0.1"
      />
    </TresMesh>

    <!-- Torus -->
    <TresMesh :position="[2, 0, 0]">
      <TresTorusGeometry :args="[0.5, 0.2, 16, 100]" />
      <TresMeshStandardMaterial color="#10B981" />
    </TresMesh>

    <OrbitControls />
  </TresCanvas>
</template>
