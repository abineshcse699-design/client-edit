<script setup lang="ts">
import { reactive, computed } from 'vue'
import {
  SelectRoot,
  SelectTrigger,
  SelectPortal,
  SelectContent,
  SelectViewport,
  SelectItem,
  SelectItemText,
} from 'radix-vue'

/* ===============================
   BASE CHECKBOX
================================ */
const BaseCheckbox = {
  props: ['modelValue', 'value', 'label'],
  emits: ['update:modelValue'],
  setup(props: any, { emit }: any) {
    const model = computed({
      get: () => props.modelValue,
      set: (val) => emit('update:modelValue', val)
    })
    return { model }
  },
  template: `
    <label class="flex items-center gap-[8px] h-[24px] cursor-pointer">
      <input type="checkbox" :value="value" v-model="model"
        class="w-[16px] h-[16px] border border-[#9CA3AF] rounded-[4px] accent-[#16A34A]" />
      <span class="text-[16px] text-[#1A1A1A]">{{ label }}</span>
    </label>
  `
}

const BaseSelect = {
  props: ['modelValue','label','options','placeholder','required','widthClass'],
  emits:['update:modelValue'],
  setup(props:any,{emit}:any){
    const model = computed({
      get:()=>props.modelValue,
      set:(val)=>emit('update:modelValue',val)
    })
    return {model}
  },
  template:`
  <div :class="['flex flex-col gap-[6px]', widthClass]">
    <label class="text-[14px] font-medium text-green-900">
      {{ label }}
      <span v-if="required" class="text-[#C83C58]">*</span>
    </label>

    <select v-model="model"
      class="h-[40px] px-[16px] border-[2px] border-[#1c4240] rounded-[4px] bg-white">
      <option disabled value="">{{ placeholder || 'Select' }}</option>
      <option v-for="opt in options" :key="opt" :value="opt">
        {{ opt }}
      </option>
    </select>
  </div>`
}


const BaseTextarea = {
  props:['modelValue','label'],
  emits:['update:modelValue'],
  setup(props:any,{emit}:any){
    const model = computed({
      get:()=>props.modelValue,
      set:(val)=>emit('update:modelValue',val)
    })
    return {model}
  },
  template:`
  <div class="flex flex-col gap-[6px]">
    <label class="text-[14px] font-medium text-green-900">
      {{ label }}
    </label>

    <textarea v-model="model"
      class="h-[120px] px-[16px] py-[12px] border-[2px] border-[#1c4240] rounded-[4px] resize-none">
    </textarea>
  </div>`
}

/* ===============================
   BASE INPUT
================================ */
const BaseInput = {
  props: ['modelValue','label','placeholder','required','widthClass'],
  emits: ['update:modelValue'],
  setup(props:any,{emit}:any){
    const model = computed({
      get:()=>props.modelValue,
      set:(val)=>emit('update:modelValue',val)
    })
    return {model}
  },
  template: `
  <div :class="['flex flex-col gap-[6px]', widthClass]">
    <label class="text-[14px] font-medium text-green-900">
      {{ label }} <span v-if="required" class="text-[#C83C58]">*</span>
    </label>
    <input v-model="model" :placeholder="placeholder"
      class="h-[40px] px-[16px] border-[2px] border-[#1c4240] rounded-[4px]" />
  </div>`
}

/* ===============================
   MULTISELECT (Radix)
================================ */
const Multiselect = {
  props: ['modelValue','options','placeholder'],
  emits:['update:modelValue'],
  components:{SelectRoot,SelectTrigger,SelectPortal,SelectContent,SelectViewport,SelectItem,SelectItemText},
  setup(props:any,{emit}:any){
    const selectedOptions = computed(()=>{
      return props.options.filter((o:any)=>props.modelValue.includes(o.value))
    })

    function toggle(val:string){
      if(props.modelValue.includes(val)){
        emit('update:modelValue',props.modelValue.filter((v:string)=>v!==val))
      } else {
        emit('update:modelValue',[...props.modelValue,val])
      }
    }

    function remove(val:string){
      emit('update:modelValue',props.modelValue.filter((v:string)=>v!==val))
    }

    return {selectedOptions,toggle,remove}
  },
  template: `
  <SelectRoot>
    <SelectTrigger class="multi-trigger">
      <div class="multi-left">
        <template v-if="selectedOptions.length">
          <div v-for="opt in selectedOptions" :key="opt.value" class="tag">
            {{ opt.label }}
            <button @click.stop="remove(opt.value)">✕</button>
          </div>
        </template>
        <span v-else class="placeholder">{{ placeholder }}</span>
      </div>
      <span>▼</span>
    </SelectTrigger>

    <SelectPortal>
      <SelectContent class="multi-content">
        <SelectViewport>
          <SelectItem v-for="option in options"
            :key="option.value"
            :value="option.value"
            @click="toggle(option.value)"
            class="multi-item">
            <SelectItemText>{{ option.label }}</SelectItemText>
          </SelectItem>
        </SelectViewport>
      </SelectContent>
    </SelectPortal>
  </SelectRoot>`
}

/* ===============================
   MAIN DATA
================================ */
const mock = {
  specific:['Asterics characteristic','Grouping characteristics','Add to TQ5 characteristics'],
  expressionTypes:['Quantitative','Qualitative','Binary'],
  notes:['1','2','3'],
  varieties:[
    {value:'1',label:'1'},
    {value:'2',label:'2'},
    {value:'3',label:'3'},
    {value:'4',label:'4'}
  ]
}

const form = reactive({
  specific:[],
  name:'',
  expression:'',
  stages:'',
  methods:{
    MG:{checked:false,type:''},
    MS:{checked:false,type:''},
    VG:{checked:false,type:''},
    VS:{checked:false,type:''},
    OTHER:{checked:false,type:''}
  },
  rows:[
    {state:'Leaf: length',notes:'1',variety:['1','2','3','4']},
    {state:'Leaf: length',notes:'2',variety:['1','2','3','4']},
    {state:'',notes:'',variety:[]}
  ],
  explanation:''
})

function removeRow(i:number){
  form.rows.splice(i,1)
}
</script>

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
          <h2 class="text-[18px] font-semibold text-[black]">
            Edit Characteristics
          </h2>

          <p class="text-[14px] text-[grey] font-semibold mt-[4px]">
            Some fields are mandatory and must be completed
            <span class="text-[#C83C58]">*</span>
          </p>
        </div>

        <button class="text-[#8FA3A3] text-[20px] hover:text-[#2F4F4F]">
          ×
        </button>
      </div>

      <!-- BODY -->
      <div class="flex-1 flex flex-col overflow-hidden">

        <div class="px-[24px] py-[24px] flex flex-col gap-[22px] flex-1">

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
              widthClass="w-[336px]"
            />

            <BaseSelect
              label="Type of Expression"
              required
              placeholder="QN"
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
           border border-[green]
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
          <div class="flex flex-col gap-[24px]">
            <div
              v-for="(row, index) in form.rows"
              :key="index"
              class="flex items-end gap-[24px] pb-[16px] border-b border-[#E6ECEC]">

              <BaseInput
                label="State of Expression"
                v-model="row.state"
                widthClass="w-[356px]"
              />

              <BaseSelect
                label="Notes"
                :options="mock.notes"
                placeholder="Select notes"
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
                  placeholder="Select example of variets"
                />
              </div>

              <button
                class="mb-[8px] text-[#8FA3A3] text-[18px]"
                @click="removeRow(index)">
                <svg width="18" height="18" viewBox="0 0 18 18" fill="none" xmlns="http://www.w3.org/2000/svg">
<path d="M1.125 3.375C1.125 3.07663 1.24353 2.79048 1.4545 2.5795C1.66548 2.36853 1.95163 2.25 2.25 2.25H15.75C16.0484 2.25 16.3345 2.36853 16.5455 2.5795C16.7565 2.79048 16.875 3.07663 16.875 3.375H1.125ZM9 12.375C9.59674 12.375 10.169 12.1379 10.591 11.716C11.0129 11.294 11.25 10.7217 11.25 10.125C11.25 9.52826 11.0129 8.95597 10.591 8.53401C10.169 8.11205 9.59674 7.875 9 7.875C8.40326 7.875 7.83097 8.11205 7.40901 8.53401C6.98705 8.95597 6.75 9.52826 6.75 10.125C6.75 10.7217 6.98705 11.294 7.40901 11.716C7.83097 12.1379 8.40326 12.375 9 12.375Z" fill="#1C4240"/>
<path d="M0 5.625C0 5.32663 0.118526 5.04048 0.329505 4.8295C0.540483 4.61853 0.826631 4.5 1.125 4.5H16.875C17.1734 4.5 17.4595 4.61853 17.6705 4.8295C17.8815 5.04048 18 5.32663 18 5.625V14.625C18 14.9234 17.8815 15.2095 17.6705 15.4205C17.4595 15.6315 17.1734 15.75 16.875 15.75H1.125C0.826631 15.75 0.540483 15.6315 0.329505 15.4205C0.118526 15.2095 0 14.9234 0 14.625V5.625ZM3.375 5.625C3.375 6.22174 3.13795 6.79403 2.71599 7.21599C2.29403 7.63795 1.72174 7.875 1.125 7.875V12.375C1.72174 12.375 2.29403 12.6121 2.71599 13.034C3.13795 13.456 3.375 14.0283 3.375 14.625H14.625C14.625 14.0283 14.8621 13.456 15.284 13.034C15.706 12.6121 16.2783 12.375 16.875 12.375V7.875C16.2783 7.875 15.706 7.63795 15.284 7.21599C14.8621 6.79403 14.625 6.22174 14.625 5.625H3.375Z" fill="#1C4240"/>
</svg>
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

      <!-- FOOTER -->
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
  class="h-[40px]
         px-[24px]
         rounded-full
         bg-[#1C4240]
         text-[yellow]
         text-[14px]
         font-blackbold
         flex items-center
         gap-[8px]
         shadow-sm
         bg-[#163735]
         transition-all">

  <svg
    class="w-4 h-4 text-[yellow]"
    fill="none"
    stroke="currentColor"
    stroke-width="3"
    viewBox="0 0 24 24">
    <path stroke-linecap="round" stroke-linejoin="round"
      d="M5 13l4 4L19 7"/>
  </svg>

  Save changes
</button>
      </div>

    </div>
  </div>
</template>

<style scoped>
.multi-trigger{display:flex;align-items:center;justify-content:space-between;width:100%;height:40px;padding:0 16px;border:2px solid #1c4240;border-radius:4px}
.multi-left{display:flex;gap:6px;flex-wrap:wrap}
.tag{display:inline-flex;align-items:center;gap:6px;height:24px;padding:0 8px;background:#D6E600;border-radius:4px;font-size:13px}
.placeholder{color:grey;font-weight:600}
.multi-content{background:#fff;border:1px solid #E5E7EB;border-radius:4px}
.multi-item{padding:8px 12px;cursor:pointer}
</style>