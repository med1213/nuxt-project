<!-- app/components/ModelViewer.vue -->
<!-- <script setup lang="ts">
import { TresCanvas } from "@tresjs/core";
import { OrbitControls, useGLTF } from "@tresjs/cientos";
import { computed } from "vue";

const { state } = await useGLTF("/models/Cowboy.glb");
const scene = computed(() => state.value?.scene);
</script>

<template>
  <TresCanvas clear-color="#202020">
    <TresPerspectiveCamera :position="[3, 3, 3]" />

    <TresAmbientLight :intensity="0.5" />
    <TresDirectionalLight :position="[5, 5, 5]" :intensity="1" />

    <primitive v-if="scene" :object="scene" />

    <OrbitControls />
  </TresCanvas>
</template> -->

<script setup lang="ts">
import { TresCanvas } from "@tresjs/core";
import { OrbitControls, useGLTF } from "@tresjs/cientos";
import { computed, watch } from "vue";

// const { state } = await useGLTF("/models/dragon.glb");
const { state } = await useGLTF("/models/Turret_Gun.glb");
const scene = computed(() => state.value?.scene);

// Scale the model when loaded
watch(scene, (newScene) => {
  if (newScene) {
    newScene.scale.set(5, 5, 5); // Adjust this number
    newScene.position.set(0, 0, 0);
  }
});
</script>

<template>
  <TresCanvas clear-color="#202020">
    <TresPerspectiveCamera :position="[3, 3, 3]" />
    <!-- <TresPerspectiveCamera :position="[0.5, 0.5, 1]" :look-at="[0, 0.3, 0]" /> -->

    <TresAmbientLight :intensity="0.5" />
    <TresDirectionalLight :position="[5, 5, 5]" :intensity="1" />

    <primitive v-if="scene" :object="scene" />

    <TresMesh :rotation="[-Math.PI / 2, 0, 0]" :position="[0, -1, 0]">
      <TresPlaneGeometry :args="[15, 15]" />
      <TresMeshStandardMaterial color="#10B981" />
    </TresMesh>

    <OrbitControls />
  </TresCanvas>
</template>
