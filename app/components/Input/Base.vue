<template>
  <div class="mb-4">
    <label v-if="label" class="block mb-1 text-sm font-medium text-gray-700">
      {{ label }}
    </label>
    <component
      :is="multiline ? 'textarea' : 'input'"
      v-model="model"
      :type="type"
      :placeholder="placeholder"
      class="w-full rounded-xl border border-gray-300 focus:ring-2 focus:ring-blue-500 focus:outline-none px-3 py-2 text-gray-800 placeholder-gray-400"
      rows="4"
    />
  </div>
</template>

<script setup>
import { computed } from 'vue'

const props = defineProps({
  label: String,
  type: { type: String, default: 'text' },
  placeholder: String,
  multiline: Boolean,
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
