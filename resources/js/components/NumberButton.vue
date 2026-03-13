<template>
    <button
        class="bg-white border border-gray-400 p-4 text-xl font-bold hover:bg-gray-100 active:bg-gray-300 active:scale-95 transition-all duration-75 select-none"
        @click="$emit('select', value)"
    >
        {{ value }}
    </button>
</template>

<script setup>
defineProps({
    value: {
        type: [Number, String],
        required: true,
    },
});
</script>
