<script setup>
const copilotUrl = import.meta.env.VITE_COPILOT_SERVICE_URL || 'https://service-copilot-demo.vercel.app/'
</script>

<template>
  <div class="container">
    <h1>This is platform</h1>
    <p>Integrate copilot service</p>
    <iframe 
      :src="copilotUrl" 
      class="copilot-iframe"
      frameborder="0"
      allowfullscreen
    ></iframe>
  </div>
</template>

<style scoped>
.container {
  display: flex;
  flex-direction: column;
  height: 100vh;
  padding: 20px;
}

h1 {
  margin: 0 0 10px 0;
}

p {
  margin: 0 0 20px 0;
}

.copilot-iframe {
  width: 100%;
  flex: 1;
  min-height: 600px;
  border: 1px solid #ddd;
  border-radius: 8px;
}
</style>
