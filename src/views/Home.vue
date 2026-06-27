
<script setup>
import { ref } from 'vue'

// 1. Variabel untuk mengatur apakah dropdown sedang terbuka atau tertutup
const isOpen = ref(false)

// 2. Data 3 Cabang
const branches = ref([
  {
    id: 1,
    name: 'WNM DIPATIUKUR',
    address: 'Jl. Dipati Ukur belakang No.120, Lebakgede, Kecamatan Coblong, Kota Bandung, Jawa Barat 40132'
  },
  {
    id: 2,
    name: 'WNM DAGO',
    address: 'Jl. Ir. H. Juanda No. 150, Dago, Kecamatan Coblong, Kota Bandung, Jawa Barat 40135'
  },
  {
    id: 3,
    name: 'WNM SETIABUDI',
    address: 'Jl. Dr. Setiabudi No. 45, Pasteur, Kecamatan Sukajadi, Kota Bandung, Jawa Barat 40161'
  }
])

// 3. Variabel untuk menyimpan cabang mana yang sedang dipilih (Bawaan: cabang pertama)
const selectedBranch = ref(branches.value[0])

// 4. Fungsi ketika user memilih salah satu cabang dari list
const selectBranch = (branch) => {
  selectedBranch.value = branch
  isOpen.value = false // Otomatis tutup dropdown setelah memilih
}
</script>

<template>
  <div class="min-h-screen bg-slate-100 pb-20 font-sans">

    <div class="w-full bg-white shadow-sm">
      
      <div class="max-w-8xl mx-auto px-4 py-8">
        
        <img src="/banner.webp" alt="banner" class="h-full w-full object-cover rounded-lg mb-4" />

        <div class="max-w-3xl mx-auto p-4 relative font-sans">
    
    <div 
      @click="isOpen = !isOpen"
      class="bg-white rounded-2xl shadow-sm border border-gray-200 p-4 sm:p-5 flex items-center justify-between cursor-pointer hover:shadow-md transition-shadow"
    >
      <div class="flex items-center gap-4 sm:gap-6">
        
        <svg xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" stroke-width="2" stroke="currentColor" class="w-10 h-10 sm:w-12 sm:h-12 text-[#f05a28] flex-shrink-0">
          <path stroke-linecap="round" stroke-linejoin="round" d="M15 10.5a3 3 0 11-6 0 3 3 0 016 0z" />
          <path stroke-linecap="round" stroke-linejoin="round" d="M19.5 10.5c0 7.142-7.5 11.25-7.5 11.25S4.5 17.642 4.5 10.5a7.5 7.5 0 1115 0z" />
        </svg>

        <div class="flex flex-col">
          <h2 class="text-[#f05a28] font-black text-lg sm:text-xl tracking-wide uppercase">
            {{ selectedBranch.name }}
          </h2>
          <p class="text-[#f05a28] text-xs sm:text-sm mt-1 leading-snug font-medium pr-4">
            {{ selectedBranch.address }}
          </p>
        </div>
      </div>

      <div 
        class="border-2 border-[#f05a28] rounded-full p-1 text-[#f05a28] transition-transform duration-300"
        :class="{ 'rotate-180': isOpen }"
      >
        <svg xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" stroke-width="3" stroke="currentColor" class="w-5 h-5 sm:w-6 sm:h-6">
          <path stroke-linecap="round" stroke-linejoin="round" d="M19.5 8.25l-7.5 7.5-7.5-7.5" />
        </svg>
      </div>
    </div>

    <div 
      v-if="isOpen"
      class="absolute z-50 w-full left-0 right-0 mt-2 bg-white rounded-2xl shadow-xl border border-gray-100 overflow-hidden"
    >
      <div 
        v-for="branch in branches" 
        :key="branch.id"
        @click="selectBranch(branch)"
        class="p-4 sm:p-5 border-b border-gray-100 cursor-pointer hover:bg-orange-50 transition-colors flex items-center gap-4 group"
      >
        <svg xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" stroke-width="2" stroke="currentColor" class="w-6 h-6 text-gray-400 group-hover:text-[#f05a28] transition-colors">
          <path stroke-linecap="round" stroke-linejoin="round" d="M15 10.5a3 3 0 11-6 0 3 3 0 016 0z" />
          <path stroke-linecap="round" stroke-linejoin="round" d="M19.5 10.5c0 7.142-7.5 11.25-7.5 11.25S4.5 17.642 4.5 10.5a7.5 7.5 0 1115 0z" />
        </svg>

        <div>
          <h3 class="font-bold text-gray-800 group-hover:text-[#f05a28]">{{ branch.name }}</h3>
          <p class="text-xs text-gray-500 mt-1">{{ branch.address }}</p>
        </div>
      </div>
    </div>

  </div>

      </div>
    </div>

    

    <div class="w-full mt-6">
      
      <div class="max-w-6xl mx-auto px-4 space-y-6">
        
        <div class="bg-white rounded-sm shadow-sm p-6">
          <h2 class="text-gray-500 font-bold mb-4 text-sm">KATEGORI</h2>
          
          <div class="grid grid-cols-5 md:grid-cols-10 gap-2 text-center border-t border-l border-gray-100">
            <div class="border-b border-r border-gray-100 p-4 hover:shadow-md cursor-pointer transition-shadow">
              <div class="w-16 h-16 bg-blue-100 mx-auto rounded-full mb-2"></div>
              <p class="text-xs text-gray-700">Elektronik</p>
            </div>
            <div class="border-b border-r border-gray-100 p-4 hover:shadow-md cursor-pointer transition-shadow">
              <div class="w-16 h-16 bg-emerald-100 mx-auto rounded-full mb-2"></div>
              <p class="text-xs text-gray-700">Pakaian</p>
            </div>
          </div>
        </div>

        <div class="bg-white rounded-sm shadow-sm p-6">
          <h2 class="text-orange-500 font-bold text-xl mb-4 italic">F⚡ASH SALE</h2>
          
          <div class="grid grid-cols-2 md:grid-cols-6 gap-4">
            <div class="flex flex-col gap-2">
              <div class="w-full h-40 bg-gray-200 rounded-sm"></div>
              <div class="text-orange-500 font-bold text-lg text-center">Rp 99.000</div>
              <div class="w-full bg-orange-200 rounded-full h-4 relative">
                <div class="bg-orange-500 h-4 rounded-full absolute left-0 top-0 w-1/2"></div>
              </div>
            </div>
          </div>
        </div>

      </div>
    </div>

  </div>
</template>