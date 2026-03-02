<script setup></script>


<template>
  <div class="bg-[#1a1c2e] min-h-screen flex justify-center items-center p-8 text-white">
    <div class="flex gap-6">
      
      <div class="w-80 bg-[#252841] p-10 rounded-lg  border-12 border-gray-700 flex flex-col items-center">
        <div class="text-sm tracking-widest mb-10">BASIC</div> 
        <div class="text-5xl font-bold mb-2">100GB</div> 
        <div class="text-white mb-10">$1.99/month</div> 
        <button class="w-40 py-3  border border-purple-600 rounded-md mb-10">
          Purchase
        </button>
        <ul class="text-sm space-y-4 text-center">
          <li>✓ 100 GB storage</li> 
          <li>✓ Option to add members</li> 
          <li>✓ Extra member benefits</li> 
        </ul>
      </div>

      <div class="w-80 bg-[#252841] p-10 rounded-lg border-12 border-purple-600 flex flex-col items-center  shadow-2xl">
        <div class="text-sm tracking-widest mb-10">STANDARD</div>
        <div class="text-5xl font-bold mb-2">200GB</div> 
        <div class="text-white mb-10">$3.99/month</div> 
        <button class="w-40 py-3 bg-purple-600 rounded-md mb-10">
          Purchase
        </button> 
        <ul class="text-sm space-y-4 text-center">
          <li>✓ 200 GB storage</li>
          <li>✓ Option to add members</li> 
          <li>✓ Extra member benefits</li> 
        </ul>
      </div>

      <div class="w-80 bg-[#252841] p-10 rounded-lg border-12 border-gray-700 flex flex-col items-center">
        <div class="text-sm tracking-widest mb-10">PREMIUM</div>
        <div class="text-5xl font-bold mb-2">2TB</div> 
        <div class="text-white mb-10">$8.99/month</div>
        <button class="w-40 py-3 border border-purple-600 rounded-md mb-10">
          Purchase
        </button> 
        <ul class="text-sm space-y-4 text-center">
          <li>✓ 2 TB storage</li> 
          <li>✓ Option to add members</li> 
          <li>✓ Extra member benefits</li> 
        </ul>
      </div>

    </div>
  </div>
</template>

<style scoped>
</style>
