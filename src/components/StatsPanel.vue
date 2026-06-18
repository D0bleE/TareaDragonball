<template>
  <div class="stats-grid q-mb-xl">
    <q-card class="stats-card bg-primary text-white">
      <q-card-section>
        <div class="text-caption text-uppercase">Personajes</div>
        <div class="text-h4 q-mt-sm">{{ stats.characters }}</div>
      </q-card-section>
    </q-card>

    <q-card class="stats-card bg-secondary text-white">
      <q-card-section>
        <div class="text-caption text-uppercase">Transformaciones</div>
        <div class="text-h4 q-mt-sm">{{ stats.transformations }}</div>
      </q-card-section>
    </q-card>

    <q-card class="stats-card bg-accent text-white">
      <q-card-section>
        <div class="text-caption text-uppercase">Planetas</div>
        <div class="text-h4 q-mt-sm">{{ stats.planets }}</div>
      </q-card-section>
    </q-card>
  </div>
</template>

<script setup>
defineProps({
  stats: {
    type: Object,
    required: true
  }
})
</script>

<style scoped>
.stats-grid {
  display: grid;
  grid-template-columns: repeat(3, minmax(0, 1fr));
  gap: 16px;
}

.stats-card {
  border-radius: 18px;
}

@media (max-width: 768px) {
  .stats-grid {
    grid-template-columns: 1fr;
  }
}
</style>
