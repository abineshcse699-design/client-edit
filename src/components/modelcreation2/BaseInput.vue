<template>
  <div :class="['flex flex-col gap-[8px]', widthClass]">

    <!-- LABEL -->
    <label
      v-if="label"
      class="text-[16px] leading-[20px] font-normal text-green-900"
    >
      {{ label }}
      <span v-if="required" class="text-green-900">*</span>
    </label>

    <!-- INPUT -->
  <input
  :type="type"
  :placeholder="placeholder"
  v-model="model"
  :disabled="disabled"
  class="custom-input"
/>

  </div>
</template>

<script setup>
import { computed } from 'vue'

const props = defineProps({
  modelValue: String,
  label: String,
  placeholder: String,
  type: { type: String, default: 'text' },
  disabled: Boolean,
  required: Boolean,
  widthClass: { type: String, default: 'w-full' }
})

const emit = defineEmits(['update:modelValue'])

const model = computed({
  get: () => props.modelValue,
  set: val => emit('update:modelValue', val)
})
</script>


<style scoped>
.custom-input {
  height: 40px;
  width: 100%;
  padding: 0 16px;
  border-radius: 4px;
  border: 2px solid #1c4240;
  font-size: 14px;
  /* color: #1C4240; */

  appearance: none;
  -webkit-appearance: none;
}

.custom-input::placeholder {
  font-weight: 600;   /* 🔥 increase placeholder weight */
  
  opacity: 1;
}

.custom-input:focus {
  border-color: #1C4240;
  outline: none;
  box-shadow: 0 0 0 1px #1C4240;
}
</style>