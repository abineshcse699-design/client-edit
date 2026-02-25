<template>
  <label class="flex items-center gap-[8px] h-[24px] cursor-pointer select-none">

    <!-- Checkbox -->
    <input
      type="checkbox"
      :value="value"
      v-model="model"
      class="custom-checkbox"
    />

    <!-- Text -->
    <span
      class="text-[16px] leading-[19px] text-[#1A1A1A]"
    >
      {{ label }}
    </span>

  </label>
</template>

<script setup>
import { computed } from 'vue'

const props = defineProps({
  modelValue: Array,
  value: String,
  label: String
})

const emit = defineEmits(['update:modelValue'])

const model = computed({
  get: () => props.modelValue,
  set: val => emit('update:modelValue', val)
})
</script>

<style scoped>
.custom-checkbox {
  width: 16px;
  height: 16px;
  border: 2px solid;
  
  border-radius: 4px;
  appearance: none;
  -webkit-appearance: none;
  cursor: pointer;
  position: relative;
  transition: all 0.2s ease;
}

/* Checked State */
.custom-checkbox:checked {
  background-color: #16A34A;
  border-color:#16A34A;
}

/* Tick Mark */
.custom-checkbox:checked::after {
  content: '';
  position: absolute;
  left: 4px;
  top: 1px;
  width: 4px;
  height: 8px;
  border: solid white;
  border-width: 0 2px 2px 0;
  transform: rotate(45deg);
}

/* Focus State */
.custom-checkbox:focus {
  outline: none;
  box-shadow: 0 0 0 2px rgba(28, 66, 64, 0.2);
}
</style>