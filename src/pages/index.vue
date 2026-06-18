<template>
  <div class="page-bg">
    <div class="container q-py-xl">
      <div class="hero-card q-mb-lg">
        <div class="hero-content">
          <div>
            <q-badge color="amber-7" class="q-mb-sm">Dragon Ball API</q-badge>
            <h1 class="text-h3 text-weight-bold text-white">The Dragon Ball API</h1>
            <p class="text-subtitle1 text-grey-3 q-mt-sm">
              Descubre personajes, razas y poderes de todo el universo Dragon Ball.
            </p>
          </div>
          <q-img src="https://web.dragonball-api.com/images-compress/logo_dragonballapi.webp" class="logo-img" />
        </div>
      </div>

      <StatsPanel :stats="stats" />

      <div class="search-panel q-mb-lg">
        <SearchBar v-model="search" />
      </div>

      <div v-if="loading" class="row justify-center q-py-xl">
        <q-spinner color="amber-7" size="48px" />
      </div>

      <div v-else class="row q-col-gutter-md">
        <div
          v-for="character in filteredCharacters"
          :key="character.id"
          class="col-xs-12 col-sm-6 col-md-4"
        >
          <CharacterCard :character="character" />
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { computed, onMounted, ref } from 'vue'
import SearchBar from '@/components/SearchBar.vue'
import StatsPanel from '@/components/StatsPanel.vue'
import CharacterCard from '@/components/CharacterCard.vue'

const fallbackCharacters = []

const characters = ref(fallbackCharacters)
const loading = ref(true)
const search = ref('')

const stats = computed(() => ({
  characters: characters.value.length,
  transformations: 49,
  planets: 20
}))

const filteredCharacters = computed(() => {
  const term = search.value.trim().toLowerCase()

  if (!term) return characters.value

  return characters.value.filter((character) =>
    `${character.name} ${character.race} ${character.affiliation} ${character.description}`
      .toLowerCase()
      .includes(term)
  )
})

async function loadCharacters() {
  try {
    const response = await fetch('https://dragonball-api.com/api/characters?limit=58')

    if (!response.ok) {
      throw new Error('Network response was not ok')
    }

    const data = await response.json()
    characters.value = data.items || []
  } catch (error) {
    characters.value = fallbackCharacters
  } finally {
    loading.value = false
  }
}

onMounted(() => {
  loadCharacters()
})
</script>

<style scoped>
.page-bg {
  background:
    radial-gradient(circle at top, rgba(255, 196, 0, 0.12), transparent 18%),
    linear-gradient(180deg, #0f1020, #191a2a);
  min-height: 100vh;
}

.container {
  max-width: 1200px;
  margin: 0 auto;
}

.hero-card {
  background: linear-gradient(90deg, #1d1a44, #3d1d6d);
  border-radius: 24px;
  padding: 32px;
}

.hero-content {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 24px;
}

.logo-img {
  width: 220px;
  max-width: 100%;
  border-radius: 16px;
}

.search-panel {
  display: flex;
  justify-content: center;
}

@media (max-width: 768px) {
  .hero-content {
    flex-direction: column;
    text-align: center;
  }

  .hero-card {
    padding: 24px;
  }
}
</style>
