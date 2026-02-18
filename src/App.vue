<script setup>
import { computed, ref } from 'vue'
import AddExerciseForm from './components/AddExerciseForm.vue';
import ExerciseList from './components/ExerciseList.vue';

const exercises = ref([]);
const view = ref("add");

function addExercise(exercise) {
  exercises.value.push(exercise);
}

function updateExercise(updated) {
  const idx = exercises.value.findIndex(e => e.id === updated.id);
  if (idx === -1) return

  const originalType = exercises.value[idx].type;
  exercises.value[idx] = { ...updated, type: originalType };
}

function deleteExercise(id) {
  exercises.value = exercises.value.filter(e => e.id !== id);
}

const sortedExercises = computed(() => {
  return [...exercises.value].sort((a, b) => new Date(b.date) - new Date(a.date));
})

</script>

<template>
  <main class="max-w-xl mx-auto my-10 space-y-6 font-sans">
    <h1 class="text-3xl font-bold text-center">Exercise Tracker</h1>

    <div class="flex justify-center mt-4">
    <div class="inline-flex p-1 gap-1 rounded-xl bg-surface-200/60 backdrop-blur border border-surface-300">
      <button type="button" @click="view = 'add'" class="px-4 py-2 text-sm font-medium rounded-lg transition" :class="view === 'add'
        ? 'bg-white shadow text-primary-600'
        : 'text-gray-600 hover:text-gray-900 hover:bg-white/70'">
        Add Exercise
      </button>

      <button type="button" @click="view = 'history'" class="px-4 py-2 text-sm font-medium rounded-lg transition"
        :class="view === 'history'
          ? 'bg-white shadow text-primary-600'
          : 'text-gray-600 hover:text-gray-900 hover:bg-white/70'">
        History
        <span v-if="exercises.length" class="ml-2 text-xs px-2 py-0.5 rounded-full bg-primary-100 text-primary-700">
          {{ exercises.length }}
        </span>
      </button>
    </div>
    </div>
    <AddExerciseForm v-if="view === 'add'" @add="addExercise" />

    <ExerciseList v-else :exercises="sortedExercises" @save="updateExercise" @delete="deleteExercise" />
  </main>
</template>
