<script setup>
import FaceSeekWidget from "./components/FaceSeekWidget.vue";
const ref = import.meta.env.VITE_FACESEEK_REF || "YOURCODE";
</script>

<template>
  <main class="page">
    <h1>Is this freelancer who they say they are?</h1>
    <p>Stolen portfolio photos are common on gig sites. Check before you hire.</p>
    <FaceSeekWidget kind="face" :ref-code="ref" />
    <p><small>A match does not prove fraud; ask for a video call.</small></p>
  </main>
</template>

<style>
.page { max-width: 720px; margin: 2rem auto; padding: 0 1rem; font: 16px/1.6 system-ui, sans-serif; }
</style>
