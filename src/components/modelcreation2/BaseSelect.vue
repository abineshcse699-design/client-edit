<template>
  <div :class="['flex flex-col gap-[8px]', widthClass]">

    <!-- LABEL -->
    <label
      v-if="label"
      class="text-[16px] leading-[20px] font-normal text-green-900"
    >
      {{ label }}
      <span v-if="required" class="text-[#C83C58]">*</span>
    </label>

    <!-- SELECT WRAPPER -->
    <div class="relative">

      <select
        v-model="model"
        :disabled="disabled"
        class="custom-select"
      >
        <option value="" disabled hidden>
          {{ placeholder }}
        </option>

        <option
          v-for="option in options"
          :key="option"
          :value="option"
        >
          {{ option }}
        </option>
      </select>

      <!-- Arrow Icon -->
      <svg
        class="absolute right-[12px] top-1/2 -translate-y-1/2 w-[16px] h-[16px] text-[#1C4240] pointer-events-none"
        fill="none"
        stroke="currentColor"
        stroke-width="2"
        viewBox="0 0 24 24"
      >
        <path
          stroke-linecap="round"
          stroke-linejoin="round"
          d="M19 9l-7 7-7-7"
        />
      </svg>

    </div>

  </div>
</template>

<script setup>
import { computed } from 'vue'

const props = defineProps({
  modelValue: String,
  label: String,
  options: Array,
  placeholder: {
    type: String,
    default: 'Select'
  },
  disabled: Boolean,
  required: Boolean,
  widthClass: {
    type: String,
    default: 'w-full'
  }
})

const emit = defineEmits(['update:modelValue'])

const model = computed({
  get: () => props.modelValue,
  set: val => emit('update:modelValue', val)
})

</script>

<style scoped>
.custom-select {
  height: 40px;
  width: 100%;
  padding: 0 36px 0 16px; /* space for arrow */
  border-radius: 4px;
  border: 2px solid #1C4240;
  font-size: 14px;
  color: #1C4240;
  background: white;

  appearance: none;
  -webkit-appearance: none;
  transition: all 0.2s ease;
}

.custom-select:focus {
  border-color: #1C4240;
  outline: none;
  box-shadow: 0 0 0 1px #1C4240;
}

.custom-select:disabled {
  background-color: #F4F6F6;
  cursor: not-allowed;
  opacity: 0.7;
}
</style>