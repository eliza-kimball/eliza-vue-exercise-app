<script setup>
  import { ref } from 'vue'
  import AddExerciseForm from './components/AddExerciseForm.vue';
  import ExerciseList from './components/ExerciseList.vue';

   const exercises = ref([]);

   function addExercise(exercise) {
     exercises.value.push(exercise);
   }

</script>

<template>
  <main class="max-w-xl mx-auto my-10 space-y-6 font-sans">
    <h1 class="text-3xl font-bold">Exercise Tracker</h1>

    <AddExerciseForm @add="addExercise" />

    <ExerciseList :exercises="exercises" />
  </main>
</template>
