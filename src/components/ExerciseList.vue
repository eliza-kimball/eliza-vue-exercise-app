<script setup>
import { ref } from 'vue';

const props = defineProps({
    exercises: {
        type: Array,
        required: true
    }
})

const emit = defineEmits(['save', 'delete']);

const editingId = ref(null);
const draft = ref({
    id: null,
    name: '',
    date: '',
    type: 'time',
    minutes: '',
    sets: '',
    reps: '',
    weight: ''
});

function startEdit(ex) {
    editingId.value = ex.id;
    draft.value = {
        id: ex.id,
        name: ex.name,
        date: ex.date,
        type: ex.type,
        minutes: ex.type === "time" ? String(ex.minutes ?? "") : "",
        sets: ex.type === "strength" ? String(ex.sets ?? "") : "",
        reps: ex.type === "strength" ? String(ex.reps ?? "") : "",
        weight: ex.type === "strength" ? String(ex.weight ?? "") : ""
    };
}

function cancelEdit() {
    editingId.value = null
}

function saveEdit() {
    const name = draft.value.name.trim();
    if (!name || !draft.value.date) return;

    if (draft.value.type === "time") {
        const minutes = Number(draft.value.minutes);
        if (!(minutes > 0)) return;

        emit('save', {
            id: draft.value.id,
            name,
            date: draft.value.date,
            type: "time",
            minutes
        });
    } else {
        const sets = Number(draft.value.sets);
        const reps = Number(draft.value.reps);
        const weight = Number(draft.value.weight);
        if (!(sets > 0 && reps > 0 && weight >= 0)) return;

        emit('save', {
            id: draft.value.id,
            name,
            date: draft.value.date,
            type: "strength",
            sets,
            reps,
            weight
        });
    }
    editingId.value = null;
}

</script>

<template>
  <section class="space-y-3">
    <div class="flex items-end justify-between">
      <h2 class="text-xl font-semibold">History</h2>
      <p class="text-sm opacity-70">{{ exercises.length }} total</p>
    </div>

    <p v-if="exercises.length === 0" class="text-gray-500">No exercises yet.</p>

    <ul v-else class="space-y-3">
      <li v-for="ex in exercises" :key="ex.id" class="card p-4 space-y-3 bg-warning-50">
        <!-- VIEW MODE -->
        <div v-if="editingId !== ex.id" class="space-y-2">
          <div class="flex items-start justify-between gap-3">
            <div>
              <p class="font-semibold text-xl">{{ ex.name }}</p>
              <p class="text-sm opacity-80">{{ ex.date }}</p>
            </div>

            <!-- type-specific display (required) -->
            <div class="">
              <span v-if="ex.type === 'time'" class="chip variant-soft text-base">
                {{ ex.minutes }} min
              </span>
              <span v-else class="chip variant-soft text-base">
                {{ ex.sets }}×{{ ex.reps }} @ {{ ex.weight }}
              </span>
            </div>
          </div>

          <div class="flex gap-2 justify-end">
            <button
              type="button"
              class="btn preset-tonal-secondary"
              @click="startEdit(ex)"
            >
              Edit
            </button>

            <button
              type="button"
              class="btn preset-filled-error-500"
              @click="emit('delete', ex.id)"
            >
              Delete
            </button>
          </div>
        </div>

        <!-- EDIT MODE (type locked) -->
        <div v-else class="space-y-4">
          <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
            <div class="space-y-1">
              <label class="text-sm font-medium">Exercise</label>
              <input v-model="draft.name" class="input input-bordered w-full" />
            </div>

            <div class="space-y-1">
              <label class="text-sm font-medium">Date</label>
              <input v-model="draft.date" type="date" class="input input-bordered w-full" />
            </div>
          </div>

          <!-- show only the correct fields, no switching -->
          <div class="rounded-lg border border-surface-300 p-3">
            <p class="text-sm font-semibold mb-2">
              Editing {{ draft.type === 'time' ? 'Time' : 'Strength' }}
            </p>

            <div v-if="draft.type === 'time'" class="space-y-1">
              <label class="text-sm font-medium">Minutes</label>
              <input
                v-model="draft.minutes"
                type="number"
                min="1"
                step="1"
                class="input input-bordered w-full"
              />
            </div>

            <div v-else class="grid grid-cols-1 sm:grid-cols-3 gap-3">
              <div class="space-y-1">
                <label class="text-sm font-medium">Sets</label>
                <input v-model="draft.sets" type="number" min="1" step="1" class="input input-bordered w-full" />
              </div>
              <div class="space-y-1">
                <label class="text-sm font-medium">Reps</label>
                <input v-model="draft.reps" type="number" min="1" step="1" class="input input-bordered w-full" />
              </div>
              <div class="space-y-1">
                <label class="text-sm font-medium">Weight</label>
                <input v-model="draft.weight" type="number" min="0" step="1" class="input input-bordered w-full" />
              </div>
            </div>
          </div>

          <div class="flex gap-2 justify-end">
            <button type="button" class="btn preset-tonal-error" @click="cancelEdit">
              Cancel
            </button>
            <button type="button" class="btn preset-filled-primary-500 text-white" @click="saveEdit">
              Save
            </button>
          </div>
        </div>
      </li>
    </ul>
  </section>
</template>
