<template>
  <form @submit.prevent="submitForm" class="max-w-lg mx-auto bg-white p-8 rounded-2xl shadow-md">
    <h2 class="text-2xl font-semibold mb-6 text-gray-800 text-center">
      My Daily Time with God
    </h2>

    <!-- Date -->
    <InputBase
      label="Date"
      type="date"
      v-model="form.date"
    />

    <!-- Mood -->
    <InputSelect
      label="How are you feeling today?"
      v-model="form.mood"
      :options="[
        { label: '😊 Joyful', value: 'joyful' },
        { label: '😌 Peaceful', value: 'peaceful' },
        { label: '😢 Burdened', value: 'burdened' },
        { label: '🙏 Hopeful', value: 'hopeful' },
        { label: '💭 Reflective', value: 'reflective' }
      ]"
    />

    <!-- Focus area -->
    <InputRadioGroup
      label="What area did you focus on with God today?"
      v-model="form.focus"
      :options="[
        { label: 'Prayer', value: 'prayer' },
        { label: 'Worship', value: 'worship' },
        { label: 'Bible Reading', value: 'scripture' },
        { label: 'Stillness / Listening', value: 'stillness' }
      ]"
    />

    <!-- Gratitude -->
    <InputBase
      label="What are you grateful for today?"
      v-model="form.gratitude"
      placeholder="Thank You, Lord, for..."
      multiline
    />

    <!-- Reflection -->
    <InputBase
      label="How did you experience God's presence today?"
      v-model="form.presence"
      placeholder="Describe moments where you felt close to Him..."
      multiline
    />

    <!-- God's Voice -->
    <InputBase
      label="What do you feel God is saying to you today?"
      v-model="form.message"
      placeholder="Write down any impressions, verses, or thoughts that stood out..."
      multiline
    />

    <!-- Tomorrow -->
    <InputBase
      label="What is your heart intention for tomorrow?"
      v-model="form.intention"
      placeholder="Tomorrow I want to..."
      multiline
    />

    <!-- Submit -->
    <button
      type="submit"
      class="w-full mt-6 bg-blue-600 text-white py-2 rounded-xl hover:bg-blue-700 transition"
    >
      Save Journal Entry
    </button>
  </form>
</template>

<script setup>
import { reactive } from 'vue'

const form = reactive({
  date: new Date().toISOString().split('T')[0],
  mood: '',
  focus: '',
  gratitude: '',
  presence: '',
  message: '',
  intention: '',
})

function submitForm() {
  console.log('My Time with God Journal:', form)
  alert('Your journal has been saved. Take a deep breath and thank God for today 🌿')
}
</script>
