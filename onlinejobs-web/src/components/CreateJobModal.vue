<template>
  <div v-if="isOpen" class="fixed inset-0 bg-black bg-opacity-50 flex items-center justify-center z-50">
    <div class="bg-white rounded-lg p-6 w-full max-w-2xl mx-4 max-h-[90vh] overflow-y-auto">
      <div class="flex justify-between items-center mb-6">
        <h2 class="text-2xl font-bold text-gray-900">İş Talebi Oluştur</h2>
        <button @click="closeModal" class="text-gray-400 hover:text-gray-600">
          <svg class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M6 18L18 6M6 6l12 12"></path>
          </svg>
        </button>
      </div>

      <form @submit.prevent="handleSubmit" class="space-y-6">
        <!-- Title -->
        <div>
          <label for="title" class="block text-sm font-medium text-gray-700 mb-2">
            İş Başlığı *
          </label>
          <input
            id="title"
            v-model="form.title"
            type="text"
            required
            class="w-full px-3 py-2 border border-gray-300 rounded-md focus:outline-none focus:ring-2 focus:ring-blue-500"
            placeholder="Örn: Ev Temizliği İhtiyacı"
          />
        </div>

        <!-- Description -->
        <div>
          <label for="description" class="block text-sm font-medium text-gray-700 mb-2">
            Açıklama *
          </label>
          <textarea
            id="description"
            v-model="form.description"
            required
            rows="4"
            class="w-full px-3 py-2 border border-gray-300 rounded-md focus:outline-none focus:ring-2 focus:ring-blue-500"
            placeholder="İşin detaylarını açıklayın..."
          ></textarea>
        </div>

        <!-- Budget -->
        <div>
          <label for="budget" class="block text-sm font-medium text-gray-700 mb-2">
            Bütçe *
          </label>
          <input
            id="budget"
            v-model="form.budget"
            type="text"
            required
            class="w-full px-3 py-2 border border-gray-300 rounded-md focus:outline-none focus:ring-2 focus:ring-blue-500"
            placeholder="Örn: 500-800 TL"
          />
        </div>

        <!-- Date and Time -->
        <div class="grid grid-cols-2 gap-4">
          <div>
            <label for="scheduledDate" class="block text-sm font-medium text-gray-700 mb-2">
              Tarih *
            </label>
            <input
              id="scheduledDate"
              v-model="form.scheduledDate"
              type="date"
              required
              class="w-full px-3 py-2 border border-gray-300 rounded-md focus:outline-none focus:ring-2 focus:ring-blue-500"
            />
          </div>
          <div>
            <label for="scheduledTime" class="block text-sm font-medium text-gray-700 mb-2">
              Saat *
            </label>
            <input
              id="scheduledTime"
              v-model="form.scheduledTime"
              type="time"
              required
              class="w-full px-3 py-2 border border-gray-300 rounded-md focus:outline-none focus:ring-2 focus:ring-blue-500"
            />
          </div>
        </div>

        <!-- Category -->
        <div>
          <label for="categoryId" class="block text-sm font-medium text-gray-700 mb-2">
            Kategori *
          </label>
          <select
            id="categoryId"
            v-model="form.categoryId"
            required
            class="w-full px-3 py-2 border border-gray-300 rounded-md focus:outline-none focus:ring-2 focus:ring-blue-500"
          >
            <option value="">Kategori Seçin</option>
            <option v-for="category in categories" :key="category.id" :value="category.id">
              {{ category.name }}
            </option>
          </select>
        </div>

        <!-- Address Selection -->
        <div>
          <label for="userInfoId" class="block text-sm font-medium text-gray-700 mb-2">
            Adres *
          </label>
          <select
            id="userInfoId"
            v-model="form.userInfoId"
            required
            class="w-full px-3 py-2 border border-gray-300 rounded-md focus:outline-none focus:ring-2 focus:ring-blue-500"
          >
            <option value="">Adres Seçin</option>
            <option v-for="address in userAddresses" :key="address.id" :value="address.id">
              {{ address.address }}
            </option>
          </select>
        </div>

        <!-- Urgent Checkbox -->
        <div class="flex items-center">
          <input
            id="isUrgent"
            v-model="form.isUrgent"
            type="checkbox"
            class="h-4 w-4 text-blue-600 focus:ring-blue-500 border-gray-300 rounded"
          />
          <label for="isUrgent" class="ml-2 block text-sm text-gray-700">
            Acil İş (Öncelikli)
          </label>
        </div>

        <!-- Error Message -->
        <div v-if="error" class="bg-red-50 border border-red-200 rounded-lg p-4">
          <p class="text-red-600 text-sm">{{ error }}</p>
        </div>

        <!-- Submit Button -->
        <div class="flex justify-end space-x-3">
          <button
            type="button"
            @click="closeModal"
            class="px-4 py-2 text-gray-700 bg-gray-200 rounded-md hover:bg-gray-300 focus:outline-none focus:ring-2 focus:ring-gray-500"
          >
            İptal
          </button>
          <button
            type="submit"
            :disabled="loading"
            class="px-4 py-2 bg-blue-600 text-white rounded-md hover:bg-blue-700 focus:outline-none focus:ring-2 focus:ring-blue-500 disabled:opacity-50"
          >
            <span v-if="loading" class="flex items-center">
              <svg class="animate-spin -ml-1 mr-3 h-5 w-5 text-white" xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24">
                <circle class="opacity-25" cx="12" cy="12" r="10" stroke="currentColor" stroke-width="4"></circle>
                <path class="opacity-75" fill="currentColor" d="M4 12a8 8 0 018-8V0C5.373 0 0 5.373 0 12h4zm2 5.291A7.962 7.962 0 014 12H0c0 3.042 1.135 5.824 3 7.938l3-2.647z"></path>
              </svg>
              Oluşturuluyor...
            </span>
            <span v-else>İş Talebi Oluştur</span>
          </button>
        </div>
      </form>
    </div>
  </div>
</template>

<script setup lang="ts">
import { ref, reactive, onMounted } from 'vue'
import { jobService, categoryService, userService } from '@/services/api'
import { useAuthStore } from '@/stores/auth'
import Swal from 'sweetalert2'

const props = defineProps<{
  isOpen: boolean
}>()

const emit = defineEmits<{
  close: []
  jobCreated: [jobData: any]
}>()

const authStore = useAuthStore()
const loading = ref(false)
const error = ref('')
const categories = ref([])
const userAddresses = ref([])

const form = reactive({
  title: '',
  description: '',
  budget: '',
  scheduledDate: '',
  scheduledTime: '',
  isUrgent: false,
  categoryId: '',
  userInfoId: ''
})

const closeModal = () => {
  emit('close')
  // Reset form
  Object.assign(form, {
    title: '',
    description: '',
    budget: '',
    scheduledDate: '',
    scheduledTime: '',
    isUrgent: false,
    categoryId: '',
    userInfoId: ''
  })
  error.value = ''
}

const loadCategories = async () => {
  try {
    const response = await categoryService.getCategories()
    categories.value = response.data || response
  } catch (err) {
    console.error('Categories error:', err)
  }
}

const loadUserAddresses = async () => {
  try {
    const response = await userService.getUserAddresses()
    userAddresses.value = response.data || response || []
  } catch (err) {
    console.error('Addresses error:', err)
    // Fallback to mock data if API fails
    userAddresses.value = [
      { id: '1', address: 'Ev Adresi - İstanbul' },
      { id: '2', address: 'İş Adresi - Ankara' }
    ]
  }
}

const handleSubmit = async () => {
  loading.value = true
  error.value = ''

  try {
    const jobData = {
      title: form.title,
      description: form.description,
      budget: form.budget,
      scheduledDate: form.scheduledDate,
      scheduledTime: form.scheduledTime,
      isUrgent: form.isUrgent,
      categoryId: form.categoryId,
      userInfoId: form.userInfoId
    }

    console.log('🚀 Creating job with data:', jobData)
    console.log('📋 Form validation:', {
      title: !!form.title,
      description: !!form.description,
      budget: !!form.budget,
      scheduledDate: !!form.scheduledDate,
      scheduledTime: !!form.scheduledTime,
      categoryId: !!form.categoryId,
      userInfoId: !!form.userInfoId
    })
    
    const response = await jobService.createJob(jobData)
    console.log('✅ Job created successfully:', response)
    
    Swal.fire({
      icon: 'success',
      title: 'Başarılı!',
      text: 'İş talebiniz başarıyla oluşturuldu.',
      confirmButtonText: 'Tamam',
      confirmButtonColor: '#3b82f6'
    })

    emit('jobCreated', response)
    closeModal()
  } catch (err: any) {
    console.error('❌ Job creation error:', err)
    console.error('Error details:', {
      message: err.message,
      status: err.response?.status,
      data: err.response?.data
    })
    error.value = err.response?.data?.message || 'İş talebi oluşturulurken bir hata oluştu.'
  } finally {
    loading.value = false
  }
}

onMounted(() => {
  loadCategories()
  loadUserAddresses()
})
</script> 