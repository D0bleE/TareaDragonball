<template>
  <q-card class="character-card">
    <q-img :src="character.image" :alt="character.name" class="character-image" />
    <q-card-section>
      <div class="text-h6 text-weight-bold">{{ character.name }}</div>
      <div class="text-subtitle2 text-grey-7">{{ character.race }} · {{ character.gender }}</div>
      <q-chip color="amber-3" text-color="dark" class="q-mt-sm">
        {{ character.affiliation || 'Sin afiliación' }}
      </q-chip>
    </q-card-section>
    <q-card-section class="q-pt-none">
      <div class="text-body2 text-grey-7 description-text">{{ character.description }}</div>
      <div class="row items-center q-gutter-sm q-mt-sm">
        <q-icon name="bolt" color="orange" />
        <span class="text-body2">{{ character.ki }}</span>
      </div>
      <div v-if="character.maxKi" class="text-caption text-grey-6 q-mt-xs">
        Max KI: {{ character.maxKi }}
      </div>
    </q-card-section>
  </q-card>
</template>

<script setup>
defineProps({
  character: {
    type: Object,
    required: true
  }
})
</script>

<style scoped>
.character-card {
  height: 100%;
  border-radius: 18px;
  overflow: hidden;
  transition: transform 0.2s ease;
  background: #fff;
}

.character-card:hover {
  transform: translateY(-4px);
}

.character-image {
  height: 260px;
  object-fit: cover;
}

.description-text {
  display: -webkit-box;
  -webkit-line-clamp: 3;
  -webkit-box-orient: vertical;
  overflow: hidden;
  min-height: 4.5em;
}
</style>
