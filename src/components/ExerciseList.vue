<script setup>
defineProps({
  exercises: { type: Array, required: true },
})
</script>

<template>
  <section class="space-y-3">
    <h2 class="text-xl font-semibold">History</h2>

    <p v-if="exercises.length === 0" class="text-gray-500">No exercises yet.</p>

    <ul v-else class="space-y-2">
      <li v-for="ex in exercises" :key="ex.id" class="card p-4">
        <div class="flex justify-between gap-4">
          <div>
            <p class="font-semibold">{{ ex.name }}</p>
            <p class="text-sm text-gray-500">{{ ex.date }}</p>
          </div>

          <div class="text-sm">
            <span v-if="ex.type === 'time'" class="chip">{{ ex.minutes }} min</span>
            <span v-else class="chip">{{ ex.sets }}x{{ ex.reps }} @ {{ ex.weight }}</span>
          </div>
        </div>
      </li>
    </ul>
  </section>
</template>
