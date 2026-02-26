<template>
  <div class="bg-[#F4F6F6] flex justify-center">

    <!-- MAIN CONTAINER -->
    <div
      class="w-full max-w-[1038px] h-[936px]
             bg-white border border-[#E6ECEC]
             rounded-[8px] shadow-sm
             flex flex-col overflow-hidden">

      <!-- HEADER -->
      <div
        class="flex justify-between items-start
               px-[24px] py-[16px]
               border-b border-[#E6ECEC] shrink-0">

        <div>
          <h2 class="text-[18px] font-semibold text-[#2F4F4F]">
            Edit Characteristics
          </h2>

          <p class="text-[14px] text-[#2F4F4F] font-semibold mt-[4px]">
            Some fields are mandatory and must be completed
            <span class="text-[#C83C58]">*</span>
          </p>
        </div>

        <button class="text-[#8FA3A3] text-[20px] hover:text-[#2F4F4F]">
          ×
        </button>
      </div>

      <!-- BODY (864px EXACT – NO SCROLL) -->
      <div class="h-[864px] overflow-hidden">

        <div class="px-[24px] py-[24px] flex flex-col gap-[20px]">

          <!-- Specific functions -->
          <div class="flex flex-col gap-[12px]">
            <p class="text-[14px] font-semibold text-[#2F4F4F]">
              Specific functions
            </p>

            <div class="flex items-center gap-[24px] flex-wrap">
              <BaseCheckbox
                v-for="item in mock.specific"
                :key="item"
                :label="item"
                :value="item"
                v-model="form.specific"
              />
            </div>

            <div class="w-full h-[1px] bg-[#E6ECEC] mt-[12px]"></div>
          </div>

          <!-- ROW 1 -->
          <div class="flex gap-[24px]">
            <BaseInput
              label="Enter Characteristics Name"
              required
              placeholder="leaf:length"
              v-model="form.name"
              widthClass="w-[356px]"
            />

            <BaseSelect
              label="Type of Expression"
              required
              :options="mock.expressionTypes"
              v-model="form.expression"
              widthClass="w-[230px]"
            />

            <BaseInput
              label="Growth Stage"
              placeholder="00"
              v-model="form.stages"
              widthClass="w-[229px]"
            />
          </div>

          <!-- METHODS -->
          <div class="flex flex-col gap-[12px]">
            <p class="text-[14px] font-medium text-[#1A1A1A]">
              Methods of Observation & Type of Plot
              <span class="text-[#C83C58]">*</span>
            </p>

            <div class="flex items-start gap-[54px] flex-wrap">
              <div
                v-for="(method, key) in form.methods"
                :key="key"
                class="flex flex-col gap-[8px]">

                <label class="flex items-center gap-[8px] h-[24px] cursor-pointer">
                  <input
                    type="checkbox"
                    v-model="method.checked"
                             class="w-[16px] h-[16px]
             border border-[#9CA3AF]
             rounded-[4px]
             accent-[#16A34A]
             shrink-0"
                  />
                  <span class="text-[16px] text-[#1A1A1A]">
                    {{ key }}
                  </span>
                </label>

<div class="relative w-[100px]">

  <select
    v-if="method.checked"
    v-model="method.type"
    class="h-[36px] w-full
           pl-[12px] pr-[34px]
           rounded-[6px]
           border border-[#D1D5DB]
           bg-[#F9FAFB]
           text-[14px]
           text-gray-700
           appearance-none
           outline-none
           focus:border-[#1C4240]
           transition-all">

    <option disabled value="">Select</option>
    <option>Plot 1</option>
    <option>Plot 2</option>
    <option>Plot 3</option>

  </select>

  <!-- ✅ SHOW ICON WHEN CHECKBOX CLICKED -->
  <svg
    v-if="method.checked"
    class="pointer-events-none
           absolute right-[12px] top-1/2
           -translate-y-1/2
           w-[16px] h-[16px]
           text-[#6B7280]"
    fill="none"
    stroke="currentColor"
    stroke-width="2.5"
    viewBox="0 0 24 24">
    <path
      stroke-linecap="round"
      stroke-linejoin="round"
      d="M6 9l6 6 6-6" />
  </svg>

</div>
              </div>
            </div>
          </div>

          <!-- DYNAMIC ROWS -->
          <div class="flex flex-col gap-[20px]">
            <div
              v-for="(row, index) in form.rows"
              :key="index"
              class="flex items-end gap-[24px] pb-[12px] border-b border-[#E6ECEC]">

              <BaseInput
                label="State of Expression"
                v-model="row.state"
                widthClass="w-[356px]"
              />

              <BaseSelect
                label="Notes"
                :options="mock.notes"
                v-model="row.notes"
                widthClass="w-[230px]"
              />

              <div class="flex flex-col gap-[6px] w-[356px]">
                <label class="text-[14px] font-medium text-[#2F4F4F]">
                  Example of varieties
                </label>

                <Multiselect
                  v-model="row.variety"
                  :options="mock.varieties"
                  placeholder="Select"
                />
              </div>

              <button
                class="mb-[8px] text-[#8FA3A3] text-[18px]"
                @click="removeRow(index)">
                🗑
              </button>
            </div>
          </div>

          <!-- Add new state -->
          <button
            class="text-[#2F4F4F] text-[14px] font-medium w-fit">
            + Add new state
          </button>

          <!-- Explanation -->
          <BaseTextarea
            label="Add explanation for this characteristic"
            v-model="form.explanation"
          />

        </div>
      </div>

      <!-- FOOTER (72px EXACT) -->
      <div
        class="h-[72px] shrink-0
               flex items-center justify-end
               gap-[16px] px-[24px]
               border-t border-[#E6ECEC]
               bg-[#F4F6F6]
               rounded-b-[8px]">

        <button
          class="h-[40px] px-[20px]
                 border border-[#C6B800]
                 rounded-full bg-white
                 text-[14px] font-medium text-[#2F4F4F]">
          ✕ Exit
        </button>

        <button
          class="h-[40px] px-[24px]
                 rounded-full bg-[#1C4240]
                 text-white text-[14px] font-medium">
          ✔ Save changes
        </button>

      </div>

    </div>
  </div>
</template>

<script setup>
import { reactive, computed, defineComponent } from 'vue'

/* =========================
   BASE CHECKBOX
========================= */
const BaseCheckbox = defineComponent({
  props: {
    modelValue: Array,
    value: String,
    label: String
  },
  emits: ['update:modelValue'],
  setup(props, { emit }) {
    const model = computed({
      get: () => props.modelValue,
      set: val => emit('update:modelValue', val)
    })
    return { model }
  },
  template: `
  <label class="flex items-center gap-[8px] h-[24px] cursor-pointer">
    <input type="checkbox"
      :value="value"
      v-model="model"
      class="w-[16px] h-[16px] border border-[#9CA3AF] rounded-[4px] accent-[#16A34A] shrink-0" />
    <span class="text-[16px] text-[#1A1A1A]">
      {{ label }}
    </span>
  </label>`
})


/* =========================
   MULTI SELECT
========================= */
const Multiselect = defineComponent({
  props: {
    modelValue: {
      type: Array,
      default: () => []
    },
    options: {
      type: Array,
      default: () => []
    },
    placeholder: {
      type: String,
      default: 'Select'
    }
  },
  emits: ['update:modelValue'],
  setup(props, { emit }) {

    function toggleValue(val) {
      const exists = props.modelValue.includes(val)
      if (exists) {
        emit('update:modelValue', props.modelValue.filter(v => v !== val))
      } else {
        emit('update:modelValue', [...props.modelValue, val])
      }
    }

    function remove(val) {
      emit('update:modelValue', props.modelValue.filter(v => v !== val))
    }

    const selectedOptions = computed(() =>
      props.options.filter(o => props.modelValue.includes(o.value))
    )

    return {
      toggleValue,
      remove,
      selectedOptions
    }
  },
  template: `
  <div class="relative w-full">
    
    <!-- Trigger -->
    <div class="multi-trigger">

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
    </div>

    <!-- Dropdown -->
    <div class="multi-content">
      <div
        v-for="option in options"
        :key="option.value"
        class="multi-item"
        @click="toggleValue(option.value)"
      >
        {{ option.label }}
      </div>
    </div>

  </div>
  `
})
/* =========================
   BASE INPUT
========================= */
const BaseInput = defineComponent({
  props: {
    modelValue: String,
    label: String,
    placeholder: String,
    type: { type: String, default: 'text' },
    required: Boolean,
    widthClass: { type: String, default: 'w-full' }
  },
  emits: ['update:modelValue'],
  setup(props, { emit }) {
    const model = computed({
      get: () => props.modelValue,
      set: val => emit('update:modelValue', val)
    })
    return { model }
  },
  template: `
  <div :class="['flex flex-col gap-[6px]', widthClass]">
    <label v-if="label" class="text-[14px] font-medium text-[#1A1A1A]">
      {{ label }}
      <span v-if="required" class="text-[#C83C58]">*</span>
    </label>
    <input :type="type"
      :placeholder="placeholder"
      v-model="model"
      class="custom-input"/>
  </div>`
})

/* =========================
   BASE SELECT
========================= */
const BaseSelect = defineComponent({
  props: {
    modelValue: String,
    label: String,
    options: Array,
    required: Boolean,
    widthClass: { type: String, default: 'w-full' }
  },
  emits: ['update:modelValue'],
  setup(props, { emit }) {
    const model = computed({
      get: () => props.modelValue,
      set: val => emit('update:modelValue', val)
    })
    return { model }
  },
  template: `
  <div :class="['flex flex-col gap-[8px]', widthClass]">
    <label v-if="label" class="text-[14px] font-medium text-[#1A1A1A]">
      {{ label }}
      <span v-if="required" class="text-[#C83C58]">*</span>
    </label>
    <select v-model="model"
      class="h-[40px] border-[2px] border-[#1c4240] rounded-[4px] px-[12px]">
      <option disabled value="">Select</option>
      <option v-for="option in options" :key="option">
        {{ option }}
      </option>
    </select>
  </div>`
})

/* =========================
   BASE TEXTAREA
========================= */
const BaseTextarea = defineComponent({
  props: {
    modelValue: String,
    label: String
  },
  emits: ['update:modelValue'],
  setup(props, { emit }) {
    const model = computed({
      get: () => props.modelValue,
      set: val => emit('update:modelValue', val)
    })
    return { model }
  },
  template: `
  <div class="flex flex-col gap-[8px] w-full">
    <label v-if="label" class="text-[14px] font-medium text-[#1A1A1A]">
      {{ label }}
    </label>
    <textarea v-model="model"
      class="h-[120px] border border-[#E6ECEC] rounded-[4px] p-[12px] outline-none">
    </textarea>
  </div>`
})

/* =========================
   DATA
========================= */
const mock = {
  specific: [
    'Asterics characteristic',
    'Grouping characteristics',
    'Add to TQ5 characteristics'
  ],
  expressionTypes: ['Quantitative', 'Qualitative', 'Binary'],
  notes: ['1', '2', '3'],
  varieties: [
    { value: '1', label: '1' },
    { value: '2', label: '2' },
    { value: '3', label: '3' },
    { value: '4', label: '4' }
  ]
}

const form = reactive({
  specific: [],
  name: '',
  expression: '',
  stages: '',
  methods: {
    MG: { checked: false, type: '' },
    MS: { checked: false, type: '' },
    VG: { checked: false, type: '' },
    VS: { checked: false, type: '' },
    OTHER: { checked: false, type: '' }
  },
  rows: [
    {
      state: 'Leaf: length',
      notes: '1',
      variety: ['1','2','3','4']
    },
    {
      state: 'Leaf: length',
      notes: '2',
      variety: ['1','2','3','4']
    }
  ],
  explanation: ''
})

function addRow() {
  form.rows.push({
    state: '',
    notes: '',
    variety: []
  })
}

function removeRow(index) {
  form.rows.splice(index, 1)
}
</script>

<style scoped>
.custom-input {
  height: 40px;
  width: 100%;
  padding: 0 16px;
  border-radius: 4px;
  border: 2px solid #1c4240;
  font-size: 14px;
  color: #1C4240;
}

.multi-trigger {
  display: flex;
  align-items: center;
  justify-content: space-between;
  width: 100%;
  height: 40px;
  padding: 0 16px;
  border: 2px solid #1c4240;
  border-radius: 4px;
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

.placeholder {
  font-size: 14px;
  font-weight: 600;
  color: red;
}

.multi-content {
  margin-top: 6px;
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

.multi-item:hover {
  background: rgba(28,66,64,0.08);
}

</style>