<template>
  <div class="max-w-4xl mx-auto p-6">
    <!-- Loading & Error States -->
    <div v-if="loading" class="text-center text-gray-400">Loading reflections...</div>
    <div v-else-if="error" class="text-center text-red-500">Error: {{ error }}</div>

    <!-- Reflection Cards -->
    <div v-else class="space-y-6">
      <div
        v-for="item in reflections"
        :key="item.id"
        class="bg-white/80 backdrop-blur-sm border border-gray-200 rounded-2xl p-6 shadow-sm hover:shadow-md transition-all duration-300"
      >
        <!-- Header -->
        <div class="flex justify-between items-center mb-4">
          <p class="text-sm text-gray-500">
            {{ new Date(item.date_created).toLocaleDateString() }}
          </p>
          <span
            class="px-3 py-1 text-xs font-medium rounded-full capitalize"
            :class="{
              'bg-green-100 text-green-700': item.mood === 'joyful',
              'bg-blue-100 text-blue-700': item.mood === 'peaceful',
              'bg-pink-100 text-pink-700': item.mood === 'loved',
              'bg-yellow-100 text-yellow-700': item.mood === 'grateful',
              'bg-gray-100 text-gray-700': !item.mood,
            }"
          >
            {{ item.mood || 'no mood set' }}
          </span>
        </div>

        <!-- Reflection Tags -->
        <div v-if="item.reflection?.length" class="mb-4">
          <h3 class="text-lg font-semibold text-gray-800 mb-1">Reflections</h3>
          <div class="flex flex-wrap gap-2">
            <span
              v-for="tag in item.reflection"
              :key="tag"
              class="px-2 py-1 text-xs bg-indigo-100 text-indigo-700 rounded-full"
            >
              {{ tag }}
            </span>
          </div>
        </div>

        <!-- Presence -->
        <div v-if="item.presence" class="mb-4">
          <h3 class="text-lg font-semibold text-gray-800 mb-1">Presence</h3>
          <p class="text-gray-700">{{ item.presence }}</p>
        </div>

        <!-- Gratitude -->
        <div v-if="item.greatful" class="mb-4">
          <h3 class="text-lg font-semibold text-gray-800 mb-1">Grateful For</h3>
          <p class="text-gray-700">{{ item.greatful }}</p>
        </div>

        <!-- What God Said -->
        <div v-if="item.listen" class="border-t pt-3 mt-3">
          <h3 class="text-lg font-semibold text-gray-800 mb-1">
            What I Heard God Say
          </h3>
          <p class="italic text-gray-600">"{{ item.listen }}"</p>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
const reflections = ref([])
const loading = ref(true)
const error = ref(null)

onMounted(async () => {
  try {
    const res = await fetch('http://localhost:8055/items/reflections')
    if (!res.ok) throw new Error(`HTTP ${res.status}`)
    const data = await res.json()
    reflections.value = data.data || []
    console.log('✅ Reflections fetched:', reflections.value)
  } catch (err) {
    console.error('❌ Failed to fetch reflections:', err)
    error.value = err.message
  } finally {
    loading.value = false
  }
})
</script>

<style scoped>
/* Soft fade-in animation for cards */
div {
  transition: all 0.3s ease;
}
</style>
