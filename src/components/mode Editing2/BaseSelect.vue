<template>
  <div class="flex flex-col gap-[8px]">
    
    <!-- LABEL -->
    <label
      v-if="label"
      class="text-[16px] leading-[20px] font-normal text-green-900"
    >
      {{ label }}
      <span v-if="required" class="text-[#C83C58]">*</span>
    </label>

    <div
      :class="[
        widthClass,
        'relative'
      ]"
    >
 <select
        v-model="model"
        class="w-full
               h-[40px]
               pl-[12px]
               pr-[36px]
              border-[2px] border-[#1c4240]
               rounded-[4px]
               bg-white
               text-[14px]
               text-gray-800
               appearance-none
               outline-none
               focus:border-[#1C4240]
               transition-all"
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
        class="absolute
               right-[12px]
               top-1/2
               -translate-y-1/2
               w-[16px]
               h-[16px]
               text-gray-500
               pointer-events-none"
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