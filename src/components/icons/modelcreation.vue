<template>
  <div class="fixed inset-0 bg-black/30 flex items-center justify-center p-6">
    <!-- Modal -->
    <div class="w-full max-w-[1038px] bg-white rounded-lg border border-gray-200 shadow-sm">

      <!-- Header -->
      <div class="flex items-start justify-between px-6 py-4 border-b border-gray-200">
        <div>
          <h2 class="text-lg font-semibold text-gray-800">
            Add Characteristics
          </h2>
          <p class="text-sm text-gray-500 mt-1">
            Some fields are mandatory and must be completed
            <span class="text-red-500">*</span>
          </p>
        </div>

        <button
          class="text-gray-400 hover:text-gray-600 text-xl leading-none"
          @click="$emit('close')"
        >
          ×
        </button>
      </div>

      <!-- Body -->
      <div class="px-6 py-6 space-y-6">

        <!-- Specific Functions -->
        <div>
          <h3 class="text-sm font-medium text-gray-700 mb-3">
            Specific functions
          </h3>

          <div class="flex gap-8">
            <label class="flex items-center gap-2 text-sm text-gray-700">
              <input type="checkbox" class="w-4 h-4 border-gray-300 rounded" />
              Asterics characteristic
            </label>

            <label class="flex items-center gap-2 text-sm text-gray-700">
              <input type="checkbox" class="w-4 h-4 border-gray-300 rounded" />
              Grouping characteristics
            </label>

            <label class="flex items-center gap-2 text-sm text-gray-700">
              <input type="checkbox" class="w-4 h-4 border-gray-300 rounded" />
              Add to TQ5 characteristics
            </label>
          </div>
        </div>

        <!-- Row 1 -->
        <div class="grid grid-cols-3 gap-6">
          <div>
            <label class="block text-sm font-medium text-gray-700 mb-2">
              Enter Characteristics Name
              <span class="text-red-500">*</span>
            </label>
            <input
              type="text"
              placeholder="Insert the name"
              class="w-full h-10 px-3 border border-gray-300 rounded-md focus:ring-2 focus:ring-blue-500 focus:outline-none"
            />
          </div>

          <div>
            <label class="block text-sm font-medium text-gray-700 mb-2">
              Type of Expression
              <span class="text-red-500">*</span>
            </label>
            <select
              class="w-full h-10 px-3 border border-gray-300 rounded-md focus:ring-2 focus:ring-blue-500 focus:outline-none"
            >
              <option>Select a type of expression</option>
            </select>
          </div>

          <div>
            <label class="block text-sm font-medium text-gray-700 mb-2">
              Growth Stages
            </label>
            <input
              type="text"
              placeholder="Insert the stages"
              class="w-full h-10 px-3 border border-gray-300 rounded-md focus:ring-2 focus:ring-blue-500 focus:outline-none"
            />
          </div>
        </div>

        <!-- Methods of Observation -->
        <div>
          <h3 class="text-sm font-medium text-gray-700 mb-3">
            Methods of Observation & Type of Plot
            <span class="text-red-500">*</span>
          </h3>

          <div class="flex gap-10">
            <label class="flex items-center gap-2 text-sm text-gray-700">
              <input type="checkbox" class="w-4 h-4 border-gray-300 rounded" />
              MG
            </label>
            <label class="flex items-center gap-2 text-sm text-gray-700">
              <input type="checkbox" class="w-4 h-4 border-gray-300 rounded" />
              MS
            </label>
            <label class="flex items-center gap-2 text-sm text-gray-700">
              <input type="checkbox" class="w-4 h-4 border-gray-300 rounded" />
              VG
            </label>
            <label class="flex items-center gap-2 text-sm text-gray-700">
              <input type="checkbox" class="w-4 h-4 border-gray-300 rounded" />
              VS
            </label>
            <label class="flex items-center gap-2 text-sm text-gray-700">
              <input type="checkbox" class="w-4 h-4 border-gray-300 rounded" />
              OTHER
            </label>
          </div>
        </div>

        <!-- Row 2 -->
        <div class="grid grid-cols-3 gap-6">
          <div>
            <label class="block text-sm font-medium text-gray-700 mb-2">
              State of Expression
            </label>
            <input
              type="text"
              placeholder="Insert the expression"
              class="w-full h-10 px-3 border border-gray-300 rounded-md focus:ring-2 focus:ring-blue-500 focus:outline-none"
            />
          </div>

          <div>
            <label class="block text-sm font-medium text-gray-700 mb-2">
              Notes
            </label>
            <select
              class="w-full h-10 px-3 border border-gray-300 rounded-md focus:ring-2 focus:ring-blue-500 focus:outline-none"
            >
              <option>Select notes</option>
            </select>
          </div>

          <div>
            <label class="block text-sm font-medium text-gray-700 mb-2">
              Example of varieties
            </label>
            <select
              class="w-full h-10 px-3 border border-gray-300 rounded-md focus:ring-2 focus:ring-blue-500 focus:outline-none"
            >
              <option>Select example of varieties</option>
            </select>
          </div>
        </div>

        <!-- Add New State -->
        <div>
          <button class="text-sm text-blue-600 hover:underline">
            + Add new state
          </button>
        </div>

        <!-- Explanation -->
        <div>
          <label class="block text-sm font-medium text-gray-700 mb-2">
            Add explanation for this characteristic
          </label>

          <div class="border border-gray-300 rounded-md">
            <div class="border-b border-gray-200 px-3 py-2 text-sm text-gray-500">
              Toolbar (icons placeholder)
            </div>
            <textarea
              rows="4"
              placeholder="Add explanation here"
              class="w-full p-3 focus:outline-none resize-none"
            ></textarea>
          </div>
        </div>
      </div>

      <!-- Footer -->
      <div class="flex justify-end gap-4 px-6 py-4 border-t border-gray-200 bg-gray-50 rounded-b-lg">
        <button
          class="px-5 py-2 border border-yellow-500 text-yellow-700 rounded-full hover:bg-yellow-50"
        >
          Exit
        </button>

        <button
          class="px-5 py-2 bg-gray-200 text-gray-500 rounded-full cursor-not-allowed"
          disabled
        >
          Add Characteristics
        </button>
      </div>

    </div>
  </div>
</template>

<script setup>
// You can add form logic here later
</script>