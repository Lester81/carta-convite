<template>
    <div class="mb-3">
        <label :for="id" class="form-label">{{ label }}</label>
        <input :id="id" type="text" class="form-control form-control-lg" :placeholder="placeholder" v-model="inputValue"
            @input="$emit('update:modelValue', inputValue)" />
    </div>
</template>


<script setup>
import { ref, watch, toRefs } from 'vue';

const props = defineProps({
    label: { type: String, required: true },
    modelValue: { type: String, default: '' },
    id: { type: String, required: true },
    placeholder: { type: String, default: '' }
});
const emit = defineEmits(['update:modelValue']);

const inputValue = ref(props.modelValue);

watch(() => props.modelValue, (newVal) => {
    inputValue.value = newVal;
});

watch(inputValue, (val) => {
    emit('update:modelValue', val);
});
</script>

<style scoped>
/* Mantém o padrão clean do Bootstrap */
</style>
