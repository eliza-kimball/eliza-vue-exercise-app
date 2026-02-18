<script setup>
import { ref, computed } from 'vue';

const emit = defineEmits(['add']);

const name = ref('');
const date = ref(new Date().toISOString().slice(0, 10));
const type = ref("time")
const minutes = ref("")

const sets = ref("")
const reps = ref("")
const weight = ref("")

const status = ref({ type: "", text: "" })
let statusTimer = null

function showStatus(type, text) {
    status.value = { type, text }
    clearTimeout(statusTimer)
    statusTimer = setTimeout(() => {
        status.value = { type: "", text: "" }
    }, 2000)
}

function switchType(nextType) {
    type.value = nextType;
    minutes.value = "";
    sets.value = "";
    reps.value = "";
    weight.value = "";
}

const canSubmit = computed(() => {
    if (!name.value.trim()) return false;
    if (!date.value) return false;
    if (type.value === "time") {
        return Number(minutes.value) > 0;
    }
    return Number(sets.value) > 0 && Number(reps.value) > 0 && Number(weight.value) >= 0;
})

function submit() {
    if (!canSubmit.value) {
        showStatus("error", "Please fill out all required fields")
        return
    }

    if (!canSubmit.value) return;

    const base = {
        id: Date.now(),
        name: name.value.trim(),
        date: date.value,
        type: type.value,
    }

    const exercise =
        type.value === "time"
            ? { ...base, minutes: Number(minutes.value) }
            : { ...base, sets: Number(sets.value), reps: Number(reps.value), weight: Number(weight.value) }

    emit('add', exercise);
    showStatus("success", "Exercise added to history")

    name.value = "";
    if (type.value === "time") {
        minutes.value = "";
    } else {
        sets.value = "";
        reps.value = "";
        weight.value = "";
    }
}

</script>

<template>
    <section class="card p-6 space-y-5 bg-warning-50">
        <header class="space-y-1">
            <h2 class="text-2xl font-semibold">Add Exercise</h2>
        </header>

        <!-- Basics -->
        <div class="space-y-4">
            <div class="space-y-2">
                <label class="text-sm font-medium">Exercise</label>
                <input v-model="name" type="text" placeholder="Running, Bench Press, Squats…"
                    class="input input-bordered w-full placeholder:opacity-50" />
            </div>

            <div class="space-y-2">
                <label class="text-sm font-medium">Date</label>
                <input v-model="date" type="date" class="input input-bordered w-full" />
            </div>
        </div>

        <!-- Tracking method (radio cards) -->
        <div class="space-y-2">
            <p class="text-sm font-medium">Tracking method</p>

            <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
                <!-- Time card -->
                <label class="rounded-lg border p-4 cursor-pointer transition flex gap-3 items-start"
                    :class="type === 'time' ? 'border-primary-500 ring-1 ring-primary-500' : 'border-surface-300 hover:border-surface-400'">
                    <input type="radio" class="radio radio-primary mt-1" name="trackType" value="time"
                        :checked="type === 'time'" @change="switchType('time')" />
                    <div class="space-y-1">
                        <p class="font-semibold">Time</p>
                        <p class="text-sm opacity-70">Best for cardio</p>
                    </div>
                </label>

                <!-- Strength card -->
                <label class="rounded-lg border p-4 cursor-pointer transition flex gap-3 items-start"
                    :class="type === 'strength' ? 'border-primary-500 ring-1 ring-primary-500' : 'border-surface-300 hover:border-surface-400'">
                    <input type="radio" class="radio radio-primary mt-1" name="trackType" value="strength"
                        :checked="type === 'strength'" @change="switchType('strength')" />
                    <div class="space-y-1">
                        <p class="font-semibold">Sets / Reps / Weight</p>
                        <p class="text-sm opacity-70">Best for lifting</p>
                    </div>
                </label>
            </div>
        </div>

        <!-- Fields for the selected method -->
        <div class="rounded-lg border border-surface-300 p-4 space-y-3">
            <p class="text-sm font-semibold">
                {{ type === 'time' ? 'Time' : 'Strength' }}
            </p>

            <!-- TIME -->
            <div v-if="type === 'time'" class="space-y-2">
                <label class="text-sm font-medium">Minutes</label>
                <input v-model="minutes" type="number" min="1" step="1" placeholder="30"
                    class="input input-bordered w-full placeholder:opacity-50" />
            </div>

            <!-- STRENGTH -->
            <div v-else class="grid grid-cols-1 sm:grid-cols-3 gap-3">
                <div class="space-y-2">
                    <label class="text-sm font-medium">Sets</label>
                    <input v-model="sets" type="number" min="1" step="1" placeholder="3"
                        class="input input-bordered w-full placeholder:opacity-50" />
                </div>

                <div class="space-y-2">
                    <label class="text-sm font-medium">Reps</label>
                    <input v-model="reps" type="number" min="1" step="1" placeholder="8"
                        class="input input-bordered w-full placeholder:opacity-50" />
                </div>

                <div class="space-y-2">
                    <label class="text-sm font-medium">Weight</label>
                    <input v-model="weight" type="number" min="0" step="1" placeholder="135"
                        class="input input-bordered w-full placeholder:opacity-50" />
                    <p class="text-xs opacity-70">Use 0 for bodyweight.</p>
                </div>
            </div>
        </div>

        <!-- Submit -->
        <button type="button" class="btn preset-filled-primary-500 text-white w-full" :disabled="!canSubmit" @click="submit">
            Add Exercise
        </button>

        <p v-if="status.text" class="text-sm text-center" :class="status.type === 'success' ? 'text-green-600' : 'text-red-600'">
            {{ status.text }}
        </p>


    </section>
</template>