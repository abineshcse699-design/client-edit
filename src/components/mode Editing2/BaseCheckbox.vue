<template>
  <label class="flex items-center gap-[8px] h-[24px] cursor-pointer">

    <!-- Checkbox -->
    <input
      type="checkbox"
      :value="value"
      v-model="model"
      class="w-[16px] h-[16px]
             border border-[#9CA3AF]
             rounded-[4px]
             accent-[#16A34A]
             shrink-0"
    />

    <!-- Text -->
    <span
      class="text-[16px]
            
             leading-[19px]
             text-[#1A1A1A]"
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