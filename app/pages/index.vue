<script setup lang="ts">
import { defineLocalBusiness, defineWebPage, defineWebSite, useSchemaOrg } from '#imports'

/**
 * Mian Law Associates - Landing Page
 * Professionally designed for a Law Firm based in Lahore, Pakistan.
 */

definePageMeta({
  colorMode: 'light'
})

// --- DATA FETCHING & NORMALIZATION ---

const { data: live } = await useFetch('/api/info.json', {
  default: () => null
})

// Business Data Source of Truth
const fallbackData = {
  "longitude": 74.3797645,
  "title": "MIAN LAW ASSOCIATES",
  "category": "Law firm",
  "address": "Office no 5A, MIAN LAW ASSOCIATES, Tufail Market, Police Officers Colony, Lahore, 53400, Pakistan",
  "open_hours": {
    "Friday": ["8 AM–8 PM"],
    "Monday": ["8 AM–8 PM"],
    "Saturday": ["8 AM–8 PM"],
    "Sunday": ["Closed"],
    "Thursday": ["8 AM–8 PM"],
    "Tuesday": ["8 AM–8 PM"],
    "Wednesday": ["8 AM–8 PM"]
  },
  "phone": "+92 323 4956626",
  "review_count": 0,
  "review_rating": 0,
  "latitude": 31.5456118,
  "longtitude": 74.3797645,
  "thumbnail": "https://lh3.googleusercontent.com/grass-cs/AABkmLdsME1z8CodZF9tDBaogbxmA5ifpifUkoVKoekbZR6s4zllH8Kla4uK2q18-oZZlEGM8K02XUys0q0l3ldQUVks5pI9w0Tvkl8uxpDc-QxqsgCByvJWjr_hogq7vIC1QNKEdvC7-tuGitLf=w408-h544-k-no",
  "timezone": "Asia/Karachi",
  "complete_address": {
    "borough": "Police Officers Colony",
    "street": "Office no 5A, Tufail Market",
    "city": "Lahore",
    "postal_code": "53400",
    "country": "PK"
  }
}

const b = computed(() => live.value || fallbackData)

// Helpers
const cleanString = (val: unknown) => (typeof val === 'string' ? val.trim().replace(/\s+/g, ' ') : '')
const isStringPopulated = (val: unknown) => typeof val === 'string' && val.trim().length > 0
const getFirst = <T>(arr: unknown): T | null => (Array.isArray(arr) && arr.length > 0 ? (arr[0] as T) : null)

const businessName = computed(() => cleanString(b.value?.title) || 'MIAN LAW ASSOCIATES')
const businessCategory = computed(() => cleanString(b.value?.category) || 'Law Firm')
const phoneNumber = computed(() => cleanString(b.value?.phone))
const emailAddress = computed(() => getFirst<string>(b.value?.emails))
const mainThumbnail = computed(() => b.value?.thumbnail)
const fullAddress = computed(() => cleanString(b.value?.address))

// Time logic
const mounted = ref(false)
const todayDay = ref('')
onMounted(() => {
  mounted.value = true
  try {
    const options: Intl.DateTimeFormatOptions = { weekday: 'long', timeZone: b.value?.timezone || 'Asia/Karachi' }
    todayDay.value = new Intl.DateTimeFormat('en-US', options).format(new Date())
  } catch {
    todayDay.value = new Intl.DateTimeFormat('en-US', { weekday: 'long' }).format(new Date())
  }
})

// --- SEO & META ---

const seoTitle = computed(() => `${businessName.value} | Professional ${businessCategory.value} in Lahore`)
const seoDesc = computed(() => `Mian Law Associates is a professional ${businessCategory.value.toLowerCase()} located in Police Officers Colony, Lahore. Providing dedicated legal services and advocacy.`)

useSeoMeta({
  title: seoTitle,
  description: seoDesc,
  ogTitle: seoTitle,
  ogDescription: seoDesc,
  ogType: 'website',
  twitterCard: 'summary_large_image'
})

useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  }
})

// Mandatory OG Image Declarations
defineOgImage(
  'BusinessInfo.takumi',
  {},
  {
    key: 'og',
    width: 1200,
    height: 630,
  }
)

defineOgImage(
  'BusinessInfoSquare.takumi',
  {},
  {
    key: 'whatsapp',
    width: 800,
    height: 800,
  }
)

useSchemaOrg([
  defineWebSite({ name: businessName.value }),
  defineWebPage(),
  defineLocalBusiness({
    '@type': 'LegalService',
    name: businessName.value,
    address: {
      '@type': 'PostalAddress',
      streetAddress: b.value?.complete_address?.street || '',
      addressLocality: b.value?.complete_address?.city || 'Lahore',
      postalCode: b.value?.complete_address?.postal_code || '',
      addressCountry: b.value?.complete_address?.country || 'PK'
    },
    geo: {
      '@type': 'GeoCoordinates',
      latitude: b.value?.latitude || 0,
      longitude: b.value?.longitude || b.value?.longtitude || 0
    },
    telephone: phoneNumber.value,
    image: mainThumbnail.value
  })
])

// --- STATE & UI ---

const isMenuOpen = ref(false)
const toggleMenu = () => { isMenuOpen.value = !isMenuOpen.value }
const closeMenu = () => { isMenuOpen.value = false }

// Contact Form State
const form = reactive({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // Honeypot
})
const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const formErrors = reactive({
  name: '',
  email: '',
  message: ''
})

const handleContactSubmit = () => {
  formErrors.name = !form.name.trim() ? 'Name is required' : ''
  formErrors.email = !/^\S+@\S+\.\S+$/.test(form.email) ? 'Valid email is required' : ''
  formErrors.message = !form.message.trim() ? 'Message is required' : ''

  if (formErrors.name || formErrors.email || formErrors.message) return
  if (form.website) { // Spam bot caught
    formStatus.value = 'success'
    return
  }

  formStatus.value = 'sending'

  const subject = encodeURIComponent(`Enquiry from ${form.name} via Website`)
  const body = encodeURIComponent(
    `Name: ${form.name}\n` +
    `Email: ${form.email}\n` +
    `Phone: ${form.phone || 'N/A'}\n\n` +
    `Message:\n${form.message}`
  )
  
  const mailtoUrl = `mailto:${emailAddress.value || 'info@mianlaw.example'}?subject=${subject}&body=${body}`
  
  window.location.href = mailtoUrl
  formStatus.value = 'success'
}

// Map Helper
const googleMapsUrl = computed(() => {
  const lat = b.value?.latitude
  const lng = b.value?.longitude || b.value?.longtitude
  if (lat && lng) return `https://www.google.com/maps/search/?api=1&query=${lat},${lng}`
  return `https://www.google.com/maps/search/?api=1&query=${encodeURIComponent(fullAddress.value)}`
})

const embedMapUrl = computed(() => {
  const lat = b.value?.latitude
  const lng = b.value?.longitude || b.value?.longtitude
  if (lat && lng) return `https://maps.google.com/maps?q=${lat},${lng}&z=15&output=embed`
  return null
})
</script>

<template>
  <div class="min-h-dvh bg-white text-zinc-900 selection:bg-blue-100 font-sans" :style="{
    '--brand': '#1e3a8a',
    '--brand-dark': '#172554',
    '--brand-soft': '#eff6ff',
    '--brand-ink': '#1e3a8a'
  }">
    
    <!-- Header -->
    <header class="sticky top-0 z-50 bg-white/95 backdrop-blur-sm border-b border-zinc-100">
      <nav class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
        <a href="#hero" class="flex flex-col group">
          <span class="text-xl font-bold tracking-tight text-(--brand-ink) leading-none">{{ businessName }}</span>
          <span class="text-[10px] uppercase tracking-widest text-zinc-400 font-semibold group-hover:text-zinc-600 transition-colors">Legal Associates</span>
        </a>

        <!-- Desktop Nav -->
        <div class="hidden md:flex items-center gap-8">
          <a href="#about" class="text-sm font-medium text-zinc-600 hover:text-(--brand-ink) transition-colors">About</a>
          <a href="#services" class="text-sm font-medium text-zinc-600 hover:text-(--brand-ink) transition-colors">Services</a>
          <a href="#contact" class="text-sm font-medium text-zinc-600 hover:text-(--brand-ink) transition-colors">Location</a>
          <UButton :to="`tel:${phoneNumber}`" color="blue" size="md" class="bg-(--brand) hover:bg-(--brand-dark) text-white rounded-full px-6">
            Call Associate
          </UButton>
        </div>

        <!-- Mobile Toggle -->
        <button 
          @click="toggleMenu" 
          class="md:hidden p-2 text-zinc-600 hover:bg-zinc-50 rounded-lg transition-colors"
          :aria-expanded="isMenuOpen"
          aria-label="Toggle Menu"
        >
          <UIcon :name="isMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
        </button>
      </nav>

      <!-- Mobile Menu Overlay -->
      <Transition 
        enter-active-class="transition duration-200 ease-out"
        enter-from-class="opacity-0 -translate-y-4"
        enter-to-class="opacity-100 translate-y-0"
        leave-active-class="transition duration-150 ease-in"
        leave-from-class="opacity-100 translate-y-0"
        leave-to-class="opacity-0 -translate-y-4"
      >
        <div v-if="isMenuOpen" class="md:hidden absolute top-full left-0 w-full bg-white border-b border-zinc-100 shadow-xl py-6 px-4 flex flex-col gap-4">
          <a @click="closeMenu" href="#about" class="px-4 py-3 text-lg font-medium text-zinc-700 active:bg-zinc-50 rounded-xl">About</a>
          <a @click="closeMenu" href="#services" class="px-4 py-3 text-lg font-medium text-zinc-700 active:bg-zinc-50 rounded-xl">Services</a>
          <a @click="closeMenu" href="#contact" class="px-4 py-3 text-lg font-medium text-zinc-700 active:bg-zinc-50 rounded-xl">Contact</a>
          <div class="h-px bg-zinc-100 my-2"></div>
          <UButton :to="`tel:${phoneNumber}`" block size="xl" class="bg-(--brand) text-white rounded-xl">
            Call {{ phoneNumber }}
          </UButton>
        </div>
      </Transition>
    </header>

    <main id="main-content">
      
      <!-- Hero Section -->
      <section id="hero" class="relative overflow-hidden pt-12 pb-20 md:pt-24 md:pb-32 scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-2 gap-12 items-center">
            <div class="max-w-xl">
              <UBadge color="blue" variant="soft" class="mb-6 font-semibold uppercase tracking-wider text-xs px-3 py-1">
                {{ businessCategory }}
              </UBadge>
              <h1 class="text-4xl md:text-6xl font-bold text-zinc-900 tracking-tight text-balance leading-[1.1] mb-6">
                Experienced Legal Advocacy in the Heart of Lahore
              </h1>
              <p class="text-lg md:text-xl text-zinc-600 mb-10 text-pretty leading-relaxed">
                Dedicated legal professionals at {{ businessName }} provide comprehensive representation and strategic legal solutions from our Tufail Market chambers.
              </p>
              <div class="flex flex-col sm:flex-row gap-4">
                <UButton size="xl" :to="`tel:${phoneNumber}`" class="bg-(--brand) hover:bg-(--brand-dark) text-white px-8 rounded-full shadow-lg shadow-blue-900/10 h-14">
                  <UIcon name="i-lucide-phone" class="mr-2" />
                  Consult an Expert
                </UButton>
                <UButton size="xl" href="#contact" variant="outline" class="border-zinc-200 text-zinc-700 hover:bg-zinc-50 px-8 rounded-full h-14">
                  Office Location
                </UButton>
              </div>
            </div>
            
            <div class="relative group">
              <div class="absolute -inset-4 bg-zinc-100 rounded-[2.5rem] rotate-2 scale-95 transition-transform group-hover:rotate-1"></div>
              <div class="relative bg-zinc-50 rounded-[2rem] overflow-hidden aspect-[4/3] shadow-2xl">
                <img 
                  v-if="mainThumbnail"
                  :src="mainThumbnail" 
                  :alt="businessName"
                  class="w-full h-full object-cover"
                  fetchpriority="high"
                  loading="eager"
                  decoding="async"
                  referrerpolicy="no-referrer"
                  @error="(e: any) => e.target.style.display = 'none'"
                />
                <div v-else class="w-full h-full flex items-center justify-center bg-(--brand-soft)">
                  <UIcon name="i-lucide-scale" class="size-24 text-(--brand-ink)/20" />
                </div>
              </div>
              <div class="absolute -bottom-6 -left-6 bg-white p-6 rounded-2xl shadow-xl hidden md:block">
                <div class="flex items-center gap-3">
                  <div class="size-10 rounded-full bg-green-50 flex items-center justify-center">
                    <UIcon name="i-lucide-check" class="text-green-600" />
                  </div>
                  <div>
                    <div class="text-sm font-bold text-zinc-900">Registered Law Firm</div>
                    <div class="text-xs text-zinc-500">Lahore High Court District</div>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Highlights Bar -->
      <section class="bg-zinc-50 py-12 border-y border-zinc-100">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-8">
            <div class="text-center md:text-left">
              <div class="text-sm font-medium text-zinc-500 uppercase tracking-widest mb-1">Established in</div>
              <div class="text-2xl font-bold text-zinc-900">Lahore</div>
            </div>
            <div class="text-center md:text-left">
              <div class="text-sm font-medium text-zinc-500 uppercase tracking-widest mb-1">Primary Area</div>
              <div class="text-2xl font-bold text-zinc-900">Law Firm</div>
            </div>
            <div class="text-center md:text-left">
              <div class="text-sm font-medium text-zinc-500 uppercase tracking-widest mb-1">Status</div>
              <div class="text-2xl font-bold text-green-600 flex items-center justify-center md:justify-start gap-2">
                <span class="size-2 rounded-full bg-green-600 animate-pulse"></span>
                Active
              </div>
            </div>
            <div v-if="mounted && todayDay" class="text-center md:text-left">
              <div class="text-sm font-medium text-zinc-500 uppercase tracking-widest mb-1">Today's Hours</div>
              <div class="text-2xl font-bold text-zinc-900">
                {{ b.value?.open_hours?.[todayDay]?.[0] || 'Consult Us' }}
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Services Section -->
      <section id="services" class="py-24 bg-white scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto mb-20">
            <h2 class="text-3xl md:text-4xl font-bold text-zinc-900 mb-4">Dedicated Legal Services</h2>
            <p class="text-lg text-zinc-600">Our associates provide thorough legal assistance across civil, criminal, and corporate matters, ensuring your rights are protected at every stage.</p>
          </div>

          <div class="grid md:grid-cols-3 gap-8">
            <div class="p-8 rounded-3xl bg-zinc-50 border border-zinc-100 hover:border-(--brand-ink) transition-colors group">
              <div class="size-14 rounded-2xl bg-white shadow-sm flex items-center justify-center mb-6 group-hover:scale-110 transition-transform">
                <UIcon name="i-lucide-gavel" class="size-7 text-(--brand-ink)" />
              </div>
              <h3 class="text-xl font-bold text-zinc-900 mb-3">Litigation & Advocacy</h3>
              <p class="text-zinc-600 leading-relaxed">Expert representation in courts for civil disputes, family law, and property matters, with a focus on achieving favorable verdicts.</p>
            </div>

            <div class="p-8 rounded-3xl bg-zinc-50 border border-zinc-100 hover:border-(--brand-ink) transition-colors group">
              <div class="size-14 rounded-2xl bg-white shadow-sm flex items-center justify-center mb-6 group-hover:scale-110 transition-transform">
                <UIcon name="i-lucide-briefcase" class="size-7 text-(--brand-ink)" />
              </div>
              <h3 class="text-xl font-bold text-zinc-900 mb-3">Corporate Advisory</h3>
              <p class="text-zinc-600 leading-relaxed">Providing businesses with legal frameworks for contracts, compliance, and dispute resolution to safeguard commercial interests.</p>
            </div>

            <div class="p-8 rounded-3xl bg-zinc-50 border border-zinc-100 hover:border-(--brand-ink) transition-colors group">
              <div class="size-14 rounded-2xl bg-white shadow-sm flex items-center justify-center mb-6 group-hover:scale-110 transition-transform">
                <UIcon name="i-lucide-shield-check" class="size-7 text-(--brand-ink)" />
              </div>
              <h3 class="text-xl font-bold text-zinc-900 mb-3">Consultation</h3>
              <p class="text-zinc-600 leading-relaxed">One-on-one legal counseling to understand your legal standing and craft a strategic path forward for complex situations.</p>
            </div>
          </div>
        </div>
      </section>

      <!-- About / Expertise Section -->
      <section id="about" class="py-24 bg-zinc-50 scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="bg-white rounded-[2.5rem] p-8 md:p-16 border border-zinc-100 shadow-sm overflow-hidden relative">
            <div class="absolute top-0 right-0 p-12 opacity-5 pointer-events-none">
              <UIcon name="i-lucide-landmark" class="size-64" />
            </div>
            <div class="grid md:grid-cols-2 gap-12 items-center">
              <div>
                <h2 class="text-3xl font-bold text-zinc-900 mb-6">Expert Legal Practice in Police Officers Colony</h2>
                <p class="text-zinc-600 mb-6 leading-relaxed">
                  Located conveniently in Tufail Market, {{ businessName }} is a pillar of the legal community in Lahore. We understand the local legal landscape and provide our clients with clear, actionable advice.
                </p>
                <div class="space-y-4">
                  <div class="flex items-start gap-3">
                    <UIcon name="i-lucide-check-circle-2" class="text-(--brand-ink) mt-1 shrink-0" />
                    <div>
                      <span class="font-bold text-zinc-900 block">Strategic Legal Planning</span>
                      <span class="text-sm text-zinc-500">Every case is handled with a unique, data-backed legal strategy.</span>
                    </div>
                  </div>
                  <div class="flex items-start gap-3">
                    <UIcon name="i-lucide-check-circle-2" class="text-(--brand-ink) mt-1 shrink-0" />
                    <div>
                      <span class="font-bold text-zinc-900 block">Transparent Communication</span>
                      <span class="text-sm text-zinc-500">We keep our clients informed at every step of their legal journey.</span>
                    </div>
                  </div>
                </div>
              </div>
              <div class="relative rounded-2xl overflow-hidden bg-zinc-100">
                <div class="aspect-square flex flex-col items-center justify-center p-12 text-center">
                  <UIcon name="i-lucide-map-pin" class="size-16 text-(--brand-ink) mb-6" />
                  <p class="text-zinc-900 font-bold text-xl mb-2">{{ b.value?.complete_address?.borough || 'Police Officers Colony' }}</p>
                  <p class="text-zinc-500 text-sm max-w-xs mx-auto">{{ fullAddress }}</p>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Hours & Location Grid -->
      <section id="location" class="py-24 bg-white scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-3 gap-8">
            
            <!-- Opening Hours -->
            <div class="lg:col-span-1 bg-zinc-50 rounded-3xl p-8 border border-zinc-100">
              <h3 class="text-xl font-bold text-zinc-900 mb-8 flex items-center gap-2">
                <UIcon name="i-lucide-clock" class="text-(--brand-ink)" />
                Office Hours
              </h3>
              <ul class="space-y-4">
                <li v-for="(hours, day) in b.value?.open_hours" :key="day" 
                  class="flex justify-between text-sm py-2 border-b border-zinc-200/50 last:border-0"
                  :class="{ 'text-(--brand-ink) font-bold bg-white -mx-4 px-4 rounded-lg shadow-sm': mounted && todayDay === day }"
                >
                  <span class="text-zinc-500">{{ day }}</span>
                  <span class="text-zinc-900">{{ hours[0] }}</span>
                </li>
              </ul>
            </div>

            <!-- Map & Directions -->
            <div class="lg:col-span-2 flex flex-col gap-8">
              <div class="bg-zinc-100 rounded-3xl overflow-hidden flex-grow shadow-inner relative min-h-[400px]">
                <iframe
                  v-if="embedMapUrl"
                  :src="embedMapUrl"
                  width="100%"
                  height="100%"
                  style="border:0;"
                  loading="lazy"
                  referrerpolicy="no-referrer-when-downgrade"
                  class="absolute inset-0"
                ></iframe>
                <div v-else class="absolute inset-0 flex items-center justify-center p-12 text-center">
                   <div>
                     <UIcon name="i-lucide-map" class="size-16 text-zinc-300 mb-4" />
                     <p class="text-zinc-500">Map view is being updated for this location.</p>
                   </div>
                </div>
              </div>
              <div class="flex flex-col sm:flex-row items-center justify-between p-8 bg-(--brand-soft) rounded-3xl gap-6">
                <div class="text-center sm:text-left">
                  <h4 class="text-zinc-900 font-bold mb-1">Visit our Chambers</h4>
                  <p class="text-sm text-zinc-600">{{ b.value?.complete_address?.street }}, Lahore</p>
                </div>
                <UButton size="xl" :href="googleMapsUrl" target="_blank" rel="noopener noreferrer" class="bg-(--brand) text-white rounded-full px-8 shadow-md">
                  Get Directions
                  <UIcon name="i-lucide-external-link" class="ml-2 text-xs" />
                </UButton>
              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- Contact Section -->
      <section id="contact" class="py-24 bg-zinc-900 text-white scroll-mt-20 relative overflow-hidden">
        <div class="absolute bottom-0 right-0 opacity-10 pointer-events-none translate-x-1/4 translate-y-1/4">
          <UIcon name="i-lucide-shield" class="size-96" />
        </div>
        
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-2 gap-20">
            
            <div>
              <h2 class="text-4xl font-bold mb-8">Secure Your Legal Future</h2>
              <p class="text-zinc-400 text-lg mb-12 text-pretty">Whether you need immediate representation or long-term legal counsel, {{ businessName }} is ready to assist. Use our contact form to initiate a consultation request.</p>
              
              <div class="space-y-8">
                <div class="flex items-center gap-6 p-6 rounded-2xl bg-white/5 border border-white/10">
                  <div class="size-12 rounded-full bg-blue-500/20 flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-phone" class="size-6 text-blue-400" />
                  </div>
                  <div>
                    <div class="text-xs text-zinc-500 uppercase tracking-widest font-bold mb-1">Direct Line</div>
                    <a :href="`tel:${phoneNumber}`" class="text-xl font-bold hover:text-blue-400 transition-colors">{{ phoneNumber }}</a>
                  </div>
                </div>
                
                <div v-if="emailAddress" class="flex items-center gap-6 p-6 rounded-2xl bg-white/5 border border-white/10">
                  <div class="size-12 rounded-full bg-blue-500/20 flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-mail" class="size-6 text-blue-400" />
                  </div>
                  <div>
                    <div class="text-xs text-zinc-500 uppercase tracking-widest font-bold mb-1">Email Correspondence</div>
                    <a :href="`mailto:${emailAddress}`" class="text-xl font-bold hover:text-blue-400 transition-colors">{{ emailAddress }}</a>
                  </div>
                </div>

                <div class="flex items-center gap-6 p-6 rounded-2xl bg-white/5 border border-white/10">
                  <div class="size-12 rounded-full bg-blue-500/20 flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-map-pin" class="size-6 text-blue-400" />
                  </div>
                  <div>
                    <div class="text-xs text-zinc-500 uppercase tracking-widest font-bold mb-1">Location</div>
                    <div class="text-zinc-300">{{ b.value?.complete_address?.borough || 'Lahore' }}</div>
                  </div>
                </div>
              </div>
            </div>

            <!-- Contact Form -->
            <div class="bg-white rounded-[2rem] p-8 md:p-12 text-zinc-900 shadow-2xl">
              <div v-if="formStatus === 'success'" class="text-center py-12" aria-live="polite">
                <div class="size-20 rounded-full bg-green-50 flex items-center justify-center mx-auto mb-6">
                  <UIcon name="i-lucide-check-circle" class="size-12 text-green-600" />
                </div>
                <h3 class="text-2xl font-bold mb-4">Request Initiated</h3>
                <p class="text-zinc-600 mb-8">Your email application has been opened with your details. Please remember to hit 'Send' to complete your enquiry.</p>
                <UButton size="lg" @click="formStatus = 'idle'" variant="soft" color="zinc">Send Another</UButton>
              </div>

              <form v-else @submit.prevent="handleContactSubmit" class="space-y-6">
                <div class="grid sm:grid-cols-2 gap-6">
                  <div class="space-y-2">
                    <label for="form-name" class="text-sm font-bold text-zinc-700">Full Name</label>
                    <input 
                      id="form-name"
                      v-model="form.name"
                      type="text" 
                      required
                      maxlength="100"
                      placeholder="Enter your name"
                      class="w-full px-4 py-3 rounded-xl border border-zinc-200 focus:ring-2 focus:ring-(--brand-ink) outline-none transition-all placeholder:text-zinc-400"
                      :aria-invalid="!!formErrors.name"
                    />
                    <p v-if="formErrors.name" class="text-xs text-red-500 font-medium">{{ formErrors.name }}</p>
                  </div>
                  <div class="space-y-2">
                    <label for="form-email" class="text-sm font-bold text-zinc-700">Email Address</label>
                    <input 
                      id="form-email"
                      v-model="form.email"
                      type="email" 
                      required
                      maxlength="254"
                      placeholder="email@example.com"
                      class="w-full px-4 py-3 rounded-xl border border-zinc-200 focus:ring-2 focus:ring-(--brand-ink) outline-none transition-all placeholder:text-zinc-400"
                      :aria-invalid="!!formErrors.email"
                    />
                    <p v-if="formErrors.email" class="text-xs text-red-500 font-medium">{{ formErrors.email }}</p>
                  </div>
                </div>

                <div class="space-y-2">
                  <label for="form-phone" class="text-sm font-bold text-zinc-700">Phone (Optional)</label>
                  <input 
                    id="form-phone"
                    v-model="form.phone"
                    type="tel" 
                    maxlength="30"
                    placeholder="+92 XXX XXXXXXX"
                    class="w-full px-4 py-3 rounded-xl border border-zinc-200 focus:ring-2 focus:ring-(--brand-ink) outline-none transition-all placeholder:text-zinc-400"
                  />
                </div>

                <!-- Honeypot -->
                <div class="hidden" aria-hidden="true">
                  <input v-model="form.website" type="text" tabindex="-1" autocomplete="off" />
                </div>

                <div class="space-y-2">
                  <label for="form-message" class="text-sm font-bold text-zinc-700">Your Case or Enquiry</label>
                  <textarea 
                    id="form-message"
                    v-model="form.message"
                    required
                    maxlength="2000"
                    rows="4"
                    placeholder="Briefly describe your legal needs..."
                    class="w-full px-4 py-3 rounded-xl border border-zinc-200 focus:ring-2 focus:ring-(--brand-ink) outline-none transition-all placeholder:text-zinc-400 resize-none"
                    :aria-invalid="!!formErrors.message"
                  ></textarea>
                  <p v-if="formErrors.message" class="text-xs text-red-500 font-medium">{{ formErrors.message }}</p>
                </div>

                <div class="pt-2">
                  <button 
                    type="submit" 
                    :disabled="formStatus === 'sending'"
                    class="w-full h-14 bg-(--brand) hover:bg-(--brand-dark) disabled:opacity-50 text-white font-bold rounded-xl shadow-lg transition-all active:scale-[0.98] flex items-center justify-center gap-2"
                  >
                    <UIcon v-if="formStatus === 'sending'" name="i-lucide-loader-2" class="animate-spin" />
                    {{ formStatus === 'sending' ? 'Opening Mailer...' : 'Connect with Associates' }}
                  </button>
                  <p class="text-center text-[11px] text-zinc-400 mt-4 leading-relaxed">
                    This form launches your default email client. Data is not stored on our servers.
                  </p>
                </div>
              </form>
            </div>

          </div>
        </div>
      </section>

    </main>

    <!-- Footer -->
    <footer class="bg-zinc-50 border-t border-zinc-100 pt-20 pb-12">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid md:grid-cols-4 gap-12 mb-16">
          <div class="md:col-span-2">
            <div class="text-2xl font-bold text-(--brand-ink) mb-6">{{ businessName }}</div>
            <p class="text-zinc-500 text-sm max-w-sm mb-8">
              A dedicated law firm based in Lahore, providing comprehensive legal services with excellence, integrity, and professional advocacy across Pakistan.
            </p>
            <div class="flex gap-4">
              <a :href="`tel:${phoneNumber}`" class="size-10 rounded-full bg-white border border-zinc-200 flex items-center justify-center text-zinc-600 hover:text-(--brand-ink) transition-colors">
                <UIcon name="i-lucide-phone" />
              </a>
              <a :href="googleMapsUrl" class="size-10 rounded-full bg-white border border-zinc-200 flex items-center justify-center text-zinc-600 hover:text-(--brand-ink) transition-colors">
                <UIcon name="i-lucide-map-pin" />
              </a>
            </div>
          </div>
          <div>
            <h5 class="text-xs font-bold uppercase tracking-widest text-zinc-900 mb-6">Quick Links</h5>
            <ul class="space-y-4 text-sm text-zinc-500 font-medium">
              <li><a href="#about" class="hover:text-(--brand-ink) transition-colors">Firm Overview</a></li>
              <li><a href="#services" class="hover:text-(--brand-ink) transition-colors">Practice Areas</a></li>
              <li><a href="#location" class="hover:text-(--brand-ink) transition-colors">Office Hours</a></li>
              <li><a href="#contact" class="hover:text-(--brand-ink) transition-colors">Legal Enquiry</a></li>
            </ul>
          </div>
          <div>
            <h5 class="text-xs font-bold uppercase tracking-widest text-zinc-900 mb-6">Chambers</h5>
            <div class="text-sm text-zinc-500 leading-relaxed">
              {{ b.value?.complete_address?.street }}<br />
              {{ b.value?.complete_address?.city }}, {{ b.value?.complete_address?.postal_code }}<br />
              Pakistan
            </div>
          </div>
        </div>
        <div class="pt-12 border-t border-zinc-200 flex flex-col md:flex-row justify-between gap-6">
          <div class="text-xs text-zinc-400 font-medium">
            &copy; {{ new Date().getFullYear() }} {{ businessName }}. All rights reserved. Professional Legal Services.
          </div>
          <div class="flex gap-8 text-[10px] text-zinc-400 uppercase tracking-widest font-bold">
            <span class="hover:text-zinc-600 cursor-default">Privacy</span>
            <span class="hover:text-zinc-600 cursor-default">Terms</span>
          </div>
        </div>
      </div>
    </footer>

    <!-- Mobile Sticky Action Bar -->
    <div class="md:hidden fixed bottom-6 left-4 right-4 z-40 pb-[env(safe-area-inset-bottom)] pointer-events-none">
      <div class="flex gap-3 pointer-events-auto">
        <UButton 
          block 
          size="xl" 
          :to="`tel:${phoneNumber}`" 
          class="flex-1 h-14 bg-(--brand) text-white rounded-2xl shadow-2xl shadow-blue-900/40"
        >
          <UIcon name="i-lucide-phone" class="mr-2" />
          Call Associate
        </UButton>
        <UButton 
          size="xl" 
          :href="googleMapsUrl" 
          target="_blank" 
          class="size-14 bg-white border border-zinc-100 text-zinc-900 rounded-2xl shadow-2xl flex items-center justify-center p-0"
        >
          <UIcon name="i-lucide-map-pin" class="size-6" />
        </UButton>
      </div>
    </div>

  </div>
</template>
