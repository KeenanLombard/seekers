<template>
  <div class="mb-4">
    <label v-if="label" class="block mb-1 text-sm font-medium text-gray-700">
      {{ label }}
    </label>
    <div class="flex flex-col gap-2 mt-1">
      <label
        v-for="(option, i) in options"
        :key="i"
        class="inline-flex items-center space-x-2 cursor-pointer"
      >
        <input
          type="radio"
          class="text-blue-600 focus:ring-blue-500"
          :value="option.value"
          v-model="model"
        />
        <span class="text-gray-700">{{ option.label }}</span>
      </label>
    </div>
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
