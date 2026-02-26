<template>
  <div class="min-h-screen bg-[#F2F3F5] flex justify-center py-[40px] px-6">
    <div class="w-full max-w-[1038px] h-[805px] flex flex-col">

      <!-- SECTION -->
      <div class="h-[733px] bg-white border border-[#E2E2E2] rounded-t-[8px] shadow-sm flex flex-col overflow-hidden">

        <!-- HEADER -->
        <div class="h-[88px] flex justify-between items-start px-[24px] py-[16px] border-b border-[#E2E2E2] shrink-0">
          <div>
            <h2 class="text-[18px] font-semibold text-gray-900">
              Add Characteristics
            </h2>
            <p class="text-[14px] text-gray-500 mt-[4px]">
              Some fields are mandatory and must be completed
              (<span class="text-[#C83C58]">*</span>)
            </p>
          </div>
          <button class="text-gray-400 text-[20px] hover:text-gray-600">×</button>
        </div>

        <!-- BODY -->
        <div class="h-[645px] px-[24px] pt-[24px] flex flex-col gap-[24px] overflow-hidden">

          <!-- Specific -->
          <div class="flex flex-col gap-[12px]">
            <p class="text-[14px] font-medium text-green-900">
              Specific functions
            </p>

            <div class="flex items-center gap-[24px] flex-wrap">
              <label v-for="item in mock.specific" :key="item" class="flex items-center gap-[8px] h-[24px] cursor-pointer">
                <input
                  type="checkbox"
                  :value="item"
                  v-model="form.specific"
                  class="custom-checkbox"
                />
                <span class="text-[16px]">{{ item }}</span>
              </label>
            </div>

            <div class="w-full h-[1px] bg-[#E2E2E2] mt-[12px]"></div>
          </div>

          <!-- ROW 1 -->
          <div class="flex gap-[24px]">
            <div class="flex flex-col gap-[8px] w-[356px]">
              <label class="text-[16px] text-green-900">
                Enter Characteristics Name
                <span class="text-[#C83C58]">*</span>
              </label>
              <input v-model="form.name" placeholder="Insert the name" class="custom-input" />
            </div>

            <div class="flex flex-col gap-[8px] w-[230px]">
              <label class="text-[16px] text-green-900">
                Type of Expression
                <span class="text-[#C83C58]">*</span>
              </label>
              <select v-model="form.expression" class="custom-select">
                <option value="" disabled hidden>Select</option>
                <option v-for="o in mock.expressionTypes" :key="o">{{ o }}</option>
              </select>
            </div>

            <div class="flex flex-col gap-[8px] w-[229px]">
              <label class="text-[16px] text-green-900">
                Growth Stages
              </label>
              <input v-model="form.stages" placeholder="Insert the stages" class="custom-input" />
            </div>
          </div>

          <!-- Methods -->
          <div class="flex flex-col gap-[12px]">
            <p class="text-[14px] font-medium text-green-900">
              Methods of Observation & Type of Plot
              <span class="text-[#C83C58]">*</span>
            </p>

            <div class="flex items-center gap-[54px]">
              <label v-for="item in mock.methods" :key="item" class="flex items-center gap-[8px]">
                <input type="checkbox" :value="item" v-model="form.methods" class="custom-checkbox" />
                <span class="text-[16px]">{{ item }}</span>
              </label>
            </div>
          </div>

          <!-- ROW 2 -->
          <div class="flex gap-[24px]">
            <div class="flex flex-col gap-[8px] w-[356px]">
              <label class="text-[16px] text-green-900">State of Expression</label>
              <input v-model="form.state" placeholder="Insert the expression" class="custom-input" />
            </div>

            <div class="flex flex-col gap-[8px] w-[230px]">
              <label class="text-[16px] text-green-900">Notes</label>
              <select v-model="form.notes" class="custom-select">
                <option value="" disabled hidden>Select</option>
                <option v-for="o in mock.notes" :key="o">{{ o }}</option>
              </select>
            </div>

            <div class="flex flex-col gap-[8px] w-[356px]">
              <label class="text-[16px] text-green-900">Example of varieties</label>
              <select v-model="form.variety" class="custom-select">
                <option value="" disabled hidden>Select</option>
                <option v-for="o in mock.varieties" :key="o">{{ o }}</option>
              </select>
            </div>
          </div>

          <button class="text-green-900 text-[14px] font-bold underline decoration-[#DAA520] underline-offset-4 w-fit">
            + Add new state
          </button>

          <!-- TEXTAREA -->
    <!-- TEXTAREA -->
<div class="flex flex-col gap-[8px]">
  <label class="text-[14px] font-medium text-green-900">
    Add explanation for this characteristic
  </label>

  <div class="textarea-wrapper">

    <!-- TOOLBAR -->
    <div class="toolbar">

      <!-- Group 1 -->
      <div class="icon-group">
        <div class="icon" v-html="icons.help" />
        <div class="icon" v-html="icons.person" />
        <div class="icon" v-html="icons.text" />
        <div class="icon" v-html="icons.list" />
        <div class="icon" v-html="icons.code" />
      </div>

      <!-- Group 2 -->
      <div class="icon-group">
        <div class="icon" v-html="icons.file" />
        <div class="icon" v-html="icons.paint" />
        <div class="icon" v-html="icons.link" />
        <div class="icon" v-html="icons.edit" />
        <div class="icon" v-html="icons.table" />
        <div class="icon" v-html="icons.image" />
      </div>

    </div>

    <!-- TEXTAREA -->
    <textarea
      v-model="form.explanation"
      class="textarea-field"
      placeholder="Add explanation here"
    ></textarea>

  </div>
</div>

        </div>
      </div>

      <!-- FOOTER -->
      <div class="h-[72px] flex items-center justify-end gap-[16px] px-[24px] border border-t-0 border-[#E2E2E2] bg-white rounded-b-[8px]">
        <button class="h-[40px] px-[20px] rounded-full border border-[#C6B800] bg-white text-[#2F4F4F] text-[14px]">
          ✕ Exit
        </button>
        <button disabled class="h-[40px] px-[20px] rounded-full bg-[#E5E7EB] text-[#9CA3AF] text-[14px]">
          ＋ Add Characteristics
        </button>
      </div>

    </div>
  </div>
</template>

<script setup>
import { reactive } from 'vue'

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

const icons = {
  help: `<svg width="21" height="24" viewBox="0 0 21 24" fill="none" xmlns="http://www.w3.org/2000/svg">
<path d="M12.75 2.25C12.75 3.49264 11.7426 4.5 10.5 4.5C9.25736 4.5 8.25 3.49264 8.25 2.25C8.25 1.00736 9.25736 0 10.5 0C11.7426 0 12.75 1.00736 12.75 2.25Z" fill="#1C4240"/>
<path d="M7.5 8.25L0.697875 7.58723C0.299187 7.5374 0 7.19848 0 6.79669C0 6.35669 0.356692 6 0.796693 6H20.2033C20.6433 6 21 6.35669 21 6.79669C21 7.19848 20.7008 7.5374 20.3021 7.58723L13.5 8.25V13.5L14.1775 23.1301C14.2165 23.5984 13.847 24 13.3771 24C13.0086 24 12.6873 23.7492 12.5979 23.3916L10.8638 14.9552C10.7691 14.5765 10.2309 14.5765 10.1362 14.9552L8.40209 23.3916C8.31271 23.7492 7.99145 24 7.6229 24C7.153 24 6.78347 23.5984 6.82249 23.1301L7.5 13.5V8.25Z" fill="#1C4240"/>
</svg>`,
  person: `...`,
  text: `...`,
  list: `...`,
  code: `...`,
  file: `...`,
  paint: `...`,
  link: `...`,
  edit: `...`,
  table: `...`,
  image: `...`
}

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

<style scoped>
.custom-input {
  height: 40px;
  padding: 0 16px;
  border-radius: 4px;
  border: 2px solid #1c4240;
  font-size: 14px;
}
.custom-select {
  height: 40px;
  padding: 0 16px;
  border-radius: 4px;
  border: 2px solid #1c4240;
  font-size: 14px;
  appearance: none;
}
.custom-checkbox {
  width: 16px;
  height: 16px;
  border: 2px solid #1c4240;
  border-radius: 4px;
  appearance: none;
  position: relative;
}
.custom-checkbox:checked {
  background-color: #16A34A;
  border-color: #16A34A;
}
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
.textarea-wrapper {
  width: 100%;
  min-height: 268px;
  border: 1px solid #1C4240;
  border-radius: 4px;
  background: #fff;
  display: flex;
  flex-direction: column;
  overflow: hidden;
}

.toolbar {
  height: 40px;
  gap: 30px;
  display: flex;
  align-items: center;
  padding: 0 16px;
  border-bottom: 1px solid #1C4240;
}

.icon-group {
  display: flex;
  gap: 36px;
}

.icon {
  width: 20px;
  height: 20px;
  display: flex;
  align-items: center;
  justify-content: center;
  cursor: pointer;
  transition: 0.2s ease;
}

.icon:hover {
  opacity: 0.7;
}

.textarea-field {
  flex: 1;
  padding: 12px 16px;
  font-size: 14px;
  color: #1A1A1A;
  border: none;
  outline: none;
  resize: none;
}
</style>