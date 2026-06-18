<template>
  <q-input
    v-model="searchModel"
    outlined
    dense
    rounded
    clearable
    color="amber-7"
    placeholder="Buscar personaje..."
    class="search-input"
  >
    <template #prepend>
      <q-icon name="search" color="amber-7" />
    </template>
  </q-input>
</template>

<script setup>
import { computed } from 'vue'

const props = defineProps({
  modelValue: {
    type: String,
    default: ''
  }
})

const emit = defineEmits(['update:modelValue'])

const searchModel = computed({
  get: () => props.modelValue,
  set: (value) => emit('update:modelValue', value)
})
</script>

<style scoped>
.search-input {
  max-width: 500px;
  width: 100%;
}
</style>
