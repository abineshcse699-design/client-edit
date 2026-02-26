<script setup lang="ts">
import {
  SelectRoot,
  SelectTrigger,
  SelectPortal,
  SelectContent,
  SelectViewport,
  SelectItem,
  SelectItemText,
} from 'radix-vue'
import { computed } from 'vue'

export interface SelectOption {
  value: string
  label: string
}

const props = withDefaults(defineProps<{
  options?: SelectOption[]
  modelValue?: string[]
  placeholder?: string
}>(), {
  options: () => [],
  modelValue: () => [],
  placeholder: 'Select',
})

const emit = defineEmits<{
  'update:modelValue': [value: string[]]
}>()

function toggleValue(val: string) {
  const exists = props.modelValue.includes(val)
  if (exists) {
    emit('update:modelValue', props.modelValue.filter(v => v !== val))
  } else {
    emit('update:modelValue', [...props.modelValue, val])
  }
}

function remove(val: string) {
  emit('update:modelValue', props.modelValue.filter(v => v !== val))
}

const selectedOptions = computed(() =>
  props.options.filter(o => props.modelValue.includes(o.value))
)
</script>

<template>
  <SelectRoot>
    <SelectTrigger class="multi-trigger">

      <div class="multi-left">
        <template v-if="selectedOptions.length">
          <div
            v-for="opt in selectedOptions"
            :key="opt.value"
            class="tag"
          >
            {{ opt.label }}
            <button @click.stop="remove(opt.value)" class="remove-btn">
              ✕
            </button>
          </div>
        </template>

        <span v-else class="placeholder">
          {{ placeholder }}
        </span>
      </div>

      <span>▼</span>
    </SelectTrigger>

    <SelectPortal>
      <SelectContent class="multi-content" position="popper">
        <SelectViewport>
          <SelectItem
            v-for="option in options"
            :key="option.value"
            :value="option.value"
            class="multi-item"
            @click="toggleValue(option.value)"
          >
            <SelectItemText>
              {{ option.label }}
            </SelectItemText>
          </SelectItem>
        </SelectViewport>
      </SelectContent>
    </SelectPortal>
  </SelectRoot>
</template>

<style scoped>
.multi-trigger {
  display: flex;
  align-items: center;
  justify-content: space-between;

  width: 100%;
  height: 40px;
  padding: 0 16px;

  border: 2px solid #1c4240;
  border-radius: 4px;

  box-sizing: border-box;
  cursor: pointer;
}

.multi-left {
  display: flex;
  align-items: center;
  gap: 6px;
  flex: 1;
  flex-wrap: wrap;
}

.tag {
  display: inline-flex;
  align-items: center;
  gap: 6px;
  height: 24px;
  padding: 0 8px;
  background: #D6E600;
  border-radius: 4px;
  font-size: 13px;
  font-weight: 500;
}

.remove-btn {
  all: unset;
  cursor: pointer;
  font-size: 12px;
}

/* 🔥 UPDATED PLACEHOLDER STYLE */
.placeholder {
  font-size: 14px;
  font-weight: 600;   /* increased weight */
  color: red;
}

.multi-content {
  width: var(--radix-select-trigger-width);
  background: #fff;
  border: 1px solid #E5E7EB;
  border-radius: 4px;
  box-shadow: 0 4px 16px rgba(0,0,0,0.12);
}

.multi-item {
  padding: 8px 12px;
  font-size: 14px;
  cursor: pointer;
}

.multi-item[data-highlighted] {
  background: rgba(28,66,64,0.08);
}
</style>
