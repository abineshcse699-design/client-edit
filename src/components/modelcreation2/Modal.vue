<template>
  <div class="min-h-screen bg-[#F2F3F5] flex justify-center py-[40px] px-6">

    <!-- TOTAL WRAPPER (805px) -->
    <div class="w-full max-w-[1038px] h-[805px] flex flex-col">

      <!-- SECTION CONTAINER (733px) -->
      <div
        class="h-[733px]
               bg-white
               border border-[#E2E2E2]
               rounded-t-[8px]
               shadow-sm
               flex flex-col
               overflow-hidden">

        <!-- HEADER (88px approx) -->
        <div
          class="h-[88px]
                 flex justify-between items-start
                 px-[24px] py-[16px]
                 border-b border-[#E2E2E2]
                 shrink-0">

          <div>
            <h2 class="text-[18px] font-semibold text-gray-900">
              Add Characteristics
            </h2>

            <p class="text-[14px] text-gray-500 mt-[4px]">
              Some fields are mandatory and must be completed
              (<span class="text-[#C83C58]">*</span>)
            </p>
          </div>

          <button class="text-gray-400 text-[20px] hover:text-gray-600">
            ×
          </button>
        </div>

        <!-- BODY (645px EXACT – NO SCROLL) -->
        <div class="h-[645px] px-[24px] pt-[24px] flex flex-col gap-[24px] overflow-hidden">

          <!-- Specific functions -->
          <div class="flex flex-col gap-[12px]">
            <p class="text-[14px] font-medium text-green-900">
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

            <div class="w-full h-[1px] bg-[#E2E2E2] mt-[12px]"></div>
          </div>

          <!-- ROW 1 -->
          <div class="flex gap-[24px]">
            <BaseInput
              label="Enter Characteristics Name"
              required
              placeholder="Insert the name"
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
              label="Growth Stages"
              placeholder="Insert the stages"
              v-model="form.stages"
              widthClass="w-[229px]"
            />
          </div>

          <!-- METHODS -->
          <div class="flex flex-col gap-[12px]">
            <p class="text-[14px] font-medium text-green-900">
              Methods of Observation & Type of Plot
              <span class="text-[#C83C58]">*</span>
            </p>

            <div class="flex items-center gap-[54px] h-[24px]">
              <BaseCheckbox
                v-for="item in mock.methods"
                :key="item"
                :label="item"
                :value="item"
                v-model="form.methods"
              />
            </div>
          </div>

          <!-- ROW 2 -->
          <div class="flex gap-[24px]">
            <BaseInput
              label="State of Expression"
              placeholder="Insert the expression"
              v-model="form.state"
              widthClass="w-[356px]"
            />

            <BaseSelect
              label="Notes"
              :options="mock.notes"
              v-model="form.notes"
              widthClass="w-[230px]"
            />

            <BaseSelect
              label="Example of varieties"
              :options="mock.varieties"
              v-model="form.variety"
              widthClass="w-[356px]"
            />
          </div>

          <!-- Add new state -->
         <button class="text-green-900 text-[14px] font-bold w-fit underline decoration-[#DAA520] underline-offset-4">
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
        class="h-[72px]
               flex items-center justify-end
               gap-[16px]
               px-[24px]
               border border-t-0 border-[#E2E2E2]
               bg-[white]
               rounded-b-[8px]">

        <button
          class="h-[40px] px-[20px]
                 rounded-full
                 border border-[#C6B800]
                 bg-white
                 text-[#2F4F4F]
                 text-[14px]
                 font-medium">
          ✕ Exit
        </button>

        <button
          disabled
          class="h-[40px] px-[20px]
                 rounded-full
                 bg-[#E5E7EB]
                 text-[#9CA3AF]
                 text-[14px]
                 font-medium">
          ＋ Add Characteristics
        </button>

      </div>

    </div>
  </div>
</template>

<script setup>
import { reactive } from 'vue'
import BaseInput from '@/components/modelcreation2/BaseInput.vue'
import BaseSelect from '@/components/modelcreation2/BaseSelect.vue'
import BaseCheckbox from '@/components/modelcreation2/BaseCheckbox.vue'
import BaseTextarea from '@/components/modelcreation2/BaseTextarea.vue'

const form = reactive({
  specific: [],
  name: '',
  expression: '',
  stages: '',
  methods: [],
  state: '',
  notes: '',
  variety: '',
  explanation: ''
})

const mock = {
  specific: [
    'Asterics characteristic',
    'Grouping characteristics',
    'Add to TQ5 characteristics'
  ],
  expressionTypes: ['Quantitative', 'Qualitative', 'Binary'],
  methods: ['MG', 'MS', 'VG', 'VS', 'OTHER'],
  notes: ['Important', 'Optional', 'Experimental'],
  varieties: ['Variety A', 'Variety B', 'Variety C']
}
</script>