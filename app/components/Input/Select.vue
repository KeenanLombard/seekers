<template>
  <div class="mb-4">
    <label v-if="label" class="block mb-1 text-sm font-medium text-gray-700">
      {{ label }}
    </label>
    <select
      v-model="model"
      class="w-full rounded-xl border border-gray-300 focus:ring-2 focus:ring-blue-500 focus:outline-none px-3 py-2 text-gray-800"
    >
      <option disabled value="">Select...</option>
      <option v-for="(option, i) in options" :key="i" :value="option.value">
        {{ option.label }}
      </option>
    </select>
  </div>
</template>

<script setup>
import { computed } from 'vue'

const props = defineProps({
  label: String,
  options: { type: Array, default: () => [] },
  modelValue: [String, Number],
})

const emit = defineEmits(['update:modelValue'])

const model = computed({
  get() {
    return props.modelValue
  },
  set(val) {
    emit('update:modelValue', val)
  },
})
</script>
