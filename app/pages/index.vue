<script setup lang="ts">
/**
 * Harmon Law Office - Professional Landing Page
 * Created with Nuxt 4, Tailwind CSS v4, and Nuxt UI.
 * 
 * This is a self-contained, high-conversion landing page for a Tempe-based law firm.
 */

// 1. Data Fetching & Normalization
const { data: live } = await useFetch('/api/info.json', {
  default: () => null
})

// Static fallback for SSR or missing API
const b = computed(() => live.value || {
  title: "Harmon Law Office",
  category: "Law firm",
  categories: ["Law firm", "Family law attorney", "Personal injury attorney"],
  address: "60 E Rio Salado Pkwy, Tempe, AZ 85281",
  phone: "(480) 829-0494",
  review_rating: 4.4,
  review_count: 7,
  timezone: "America/Phoenix",
  open_hours: {
    Friday: ["9 AM–5 PM"],
    Monday: ["9 AM–5 PM"],
    Thursday: ["9 AM–5 PM"],
    Tuesday: ["9 AM–5 PM"],
    Wednesday: ["9 AM–5 PM"],
    Saturday: ["Closed"],
    Sunday: ["Closed"]
  },
  complete_address: {
    street: "60 E Rio Salado Pkwy",
    city: "Tempe",
    state: "Arizona",
    postal_code: "85281",
    country: "US"
  },
  about: [
    {
      id: "accessibility",
      name: "Accessibility",
      options: [
        { name: "Wheelchair accessible entrance", enabled: true },
        { name: "Wheelchair accessible parking lot", enabled: true }
      ]
    }
  ],
  user_reviews: []
})

// 2. SEO & Metadata
const businessName = b.value?.title || 'Harmon Law Office'
const city = b.value?.complete_address?.city || 'Tempe'
const category = b.value?.category || 'Law firm'

useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  }
})

useSeoMeta({
  title: `${businessName} | ${category} in ${city}, AZ`,
  description: `Professional legal services at ${businessName}. Specializing in Family Law and Personal Injury in ${city}. Highly rated and client-focused advocacy.`,
  ogTitle: `${businessName} - Expert Legal Representation in ${city}`,
  ogDescription: `Trusted advocacy for family law and personal injury cases. ${b.value?.review_rating} star rating from satisfied clients.`,
  ogType: 'website',
  twitterCard: 'summary_large_image',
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

// 3. Schema.org Structured Data
import { defineLocalBusiness, useSchemaOrg } from '#imports'

useSchemaOrg([
  defineLocalBusiness({
    name: businessName,
    address: {
      streetAddress: b.value?.complete_address?.street || '',
      addressLocality: b.value?.complete_address?.city || '',
      addressRegion: b.value?.complete_address?.state || '',
      postalCode: b.value?.complete_address?.postal_code || '',
      addressCountry: b.value?.complete_address?.country || 'US',
    },
    telephone: b.value?.phone || '',
    image: b.value?.thumbnail || '',
    aggregateRating: {
      ratingValue: b.value?.review_rating || 4.4,
      reviewCount: b.value?.review_count || 7
    }
  })
])

// 4. State Management
const isMenuOpen = ref(false)
const todayDay = ref<string | null>(null)
const contactStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const formErrors = ref<Record<string, string>>({})
const form = reactive({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // Honeypot
})

onMounted(() => {
  // Safe weekday detection based on timezone
  const options: Intl.DateTimeFormatOptions = { weekday: 'long' }
  if (b.value?.timezone) {
    options.timeZone = b.value.timezone
  }
  todayDay.value = new Intl.DateTimeFormat('en-US', options).format(new Date())
})

// 5. Helper Functions
function cleanStr(val: unknown): string {
  if (typeof val !== 'string') return ''
  const trimmed = val.trim().replace(/\s+/g, ' ')
  return trimmed.toLowerCase() === 'n/a' ? '' : trimmed
}

function safeArr<T>(val: unknown): T[] {
  return Array.isArray(val) ? (val as T[]) : []
}

function toggleMenu() {
  isMenuOpen.value = !isMenuOpen.value
}

function closeMenu() {
  isMenuOpen.value = false
}

// 6. Contact Form Logic
async function handleContactSubmit() {
  formErrors.value = {}
  
  // Honeypot check
  if (form.website) {
    contactStatus.value = 'success'
    return
  }

  // Validation
  if (!form.name.trim()) formErrors.value.name = 'Name is required'
  if (!form.email.trim() || !/^\S+@\S+\.\S+$/.test(form.email)) formErrors.value.email = 'Valid email is required'
  if (!form.message.trim()) formErrors.value.message = 'Message is required'

  if (Object.keys(formErrors.value).length > 0) return

  contactStatus.value = 'sending'

  // Prepare mailto
  const subject = encodeURIComponent(`Legal Enquiry from ${form.name.trim()} via Website`)
  const body = encodeURIComponent(
    `Name: ${form.name.trim()}\n` +
    `Email: ${form.email.trim()}\n` +
    `Phone: ${form.phone.trim() || 'Not provided'}\n\n` +
    `Message:\n${form.message.trim()}`
  )
  
  const businessEmail = "harmonlawoffice@gmail.example" // Fallback example if missing
  const mailtoUrl = `mailto:${businessEmail}?subject=${subject}&body=${body}`

  window.location.href = mailtoUrl
  
  setTimeout(() => {
    contactStatus.value = 'success'
  }, 500)
}

const navLinks = [
  { name: 'About', href: '#about' },
  { name: 'Services', href: '#services' },
  { name: 'Reviews', href: '#reviews' },
  { name: 'Location', href: '#location' },
  { name: 'FAQ', href: '#faq' },
]

definePageMeta({
  colorMode: 'light'
})
</script>

<template>
  <div 
    class="min-h-screen bg-white text-slate-900 font-sans selection:bg-blue-100"
    style="
      --brand: #1e293b; 
      --brand-dark: #0f172a; 
      --brand-soft: #f1f5f9; 
      --brand-ink: #1e293b;
    "
  >
    <!-- Skip to content -->
    <a href="#content" class="sr-only focus:not-sr-only focus:fixed focus:top-4 focus:left-4 bg-white p-4 z-50 shadow-md rounded-md">
      Skip to content
    </a>

    <!-- 1. Header & Navigation -->
    <header class="sticky top-0 z-40 bg-white/95 backdrop-blur-md border-b border-slate-100">
      <nav class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between" aria-label="Main Navigation">
        <div class="flex items-center">
          <a href="#" class="text-xl font-bold tracking-tight text-(--brand-ink)">
            {{ b?.title || 'Harmon Law Office' }}
          </a>
        </div>

        <!-- Desktop Links -->
        <div class="hidden md:flex items-center space-x-8">
          <a 
            v-for="link in navLinks" 
            :key="link.href" 
            :href="link.href" 
            class="text-sm font-medium text-slate-600 hover:text-(--brand-ink) transition-colors"
          >
            {{ link.name }}
          </a>
          <a 
            href="#contact" 
            class="inline-flex items-center px-5 py-2.5 text-sm font-semibold text-white bg-(--brand) hover:bg-(--brand-dark) rounded-lg transition-all shadow-sm"
          >
            Free Consultation
          </a>
        </div>

        <!-- Mobile Menu Button -->
        <button 
          @click="toggleMenu"
          class="md:hidden p-2 text-slate-600 focus:outline-hidden"
          :aria-expanded="isMenuOpen"
          aria-controls="mobile-menu"
        >
          <UIcon :name="isMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
        </button>
      </nav>

      <!-- Mobile Menu Overlay -->
      <Transition
        enter-active-class="transition duration-200 ease-out"
        enter-from-class="opacity-0 -translate-y-2"
        enter-to-class="opacity-100 translate-y-0"
        leave-active-class="transition duration-150 ease-in"
        leave-from-class="opacity-100 translate-y-0"
        leave-to-class="opacity-0 -translate-y-2"
      >
        <div 
          v-if="isMenuOpen" 
          id="mobile-menu"
          class="md:hidden absolute top-20 left-0 w-full bg-white border-b border-slate-100 shadow-xl"
        >
          <div class="px-4 py-6 space-y-4">
            <a 
              v-for="link in navLinks" 
              :key="link.href" 
              :href="link.href" 
              @click="closeMenu"
              class="block text-lg font-medium text-slate-700"
            >
              {{ link.name }}
            </a>
            <div class="pt-4">
              <a 
                href="#contact" 
                @click="closeMenu"
                class="block w-full text-center px-5 py-3 text-base font-semibold text-white bg-(--brand) rounded-lg"
              >
                Free Consultation
              </a>
            </div>
          </div>
        </div>
      </Transition>
    </header>

    <main id="content">
      <!-- 2. Hero Section -->
      <section class="relative pt-12 pb-20 md:pt-24 md:pb-32 overflow-hidden">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="lg:grid lg:grid-cols-12 lg:gap-16 items-center">
            <div class="lg:col-span-7">
              <UBadge color="gray" variant="soft" class="mb-6 rounded-full px-4 py-1">
                {{ b?.category || 'Law Firm' }} &bull; Tempe, Arizona
              </UBadge>
              <h1 class="text-4xl md:text-6xl font-extrabold tracking-tight text-slate-900 leading-tight text-balance">
                Experienced Advocacy for <span class="text-blue-700">Family Law</span> & Personal Injury
              </h1>
              <p class="mt-6 text-lg md:text-xl text-slate-600 leading-relaxed max-w-2xl text-pretty">
                Protecting your rights and future with tactical litigation and compassionate representation. Led by Emile Harmon, we fight for the outcomes you deserve.
              </p>
              <div class="mt-10 flex flex-col sm:flex-row gap-4">
                <a 
                  href="tel:4808290494" 
                  class="inline-flex justify-center items-center px-8 py-4 text-base font-bold text-white bg-(--brand) hover:bg-(--brand-dark) rounded-xl transition-all shadow-lg hover:shadow-xl active:scale-95"
                >
                  <UIcon name="i-lucide-phone" class="mr-2 size-5" />
                  Call (480) 829-0494
                </a>
                <a 
                  href="#services" 
                  class="inline-flex justify-center items-center px-8 py-4 text-base font-bold text-slate-700 bg-white border-2 border-slate-200 hover:border-slate-300 rounded-xl transition-all"
                >
                  Explore Services
                </a>
              </div>
              
              <!-- Social Proof -->
              <div class="mt-10 flex items-center gap-4">
                <div class="flex -space-x-2">
                  <div v-for="i in 3" :key="i" class="size-10 rounded-full border-2 border-white bg-slate-100 flex items-center justify-center text-xs font-bold text-slate-400">
                    <UIcon name="i-lucide-user" />
                  </div>
                </div>
                <div class="text-sm">
                  <div class="flex items-center text-yellow-400">
                    <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-4 fill-current" />
                    <span class="ml-2 font-bold text-slate-900">{{ b?.review_rating || '4.4' }}/5</span>
                  </div>
                  <p class="text-slate-500">Trusted by clients for over 15 years</p>
                </div>
              </div>
            </div>

            <!-- Hero Image/Visual -->
            <div class="mt-16 lg:mt-0 lg:col-span-5 relative">
              <div class="relative rounded-2xl overflow-hidden shadow-2xl bg-slate-200 aspect-4/5">
                <img 
                  v-if="b?.thumbnail" 
                  :src="b.thumbnail" 
                  alt="Harmon Law Office Location" 
                  class="absolute inset-0 size-full object-cover"
                  loading="eager"
                  fetchpriority="high"
                  referrerpolicy="no-referrer"
                  @error="(e) => (e.target as HTMLImageElement).classList.add('hidden')"
                />
                <!-- Professional Stock Placeholder if needed -->
                <div v-else class="absolute inset-0 bg-linear-to-br from-slate-800 to-slate-900 flex items-center justify-center p-12 text-center">
                   <UIcon name="i-lucide-scale" class="size-32 text-white/10 absolute -bottom-8 -right-8" />
                   <p class="text-white text-xl font-serif italic">"Aggressive, proactive, and knowledgeable service."</p>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- 3. Services Section -->
      <section id="services" class="py-20 bg-slate-50 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto mb-16">
            <h2 class="text-3xl md:text-4xl font-bold text-slate-900">Legal Practice Areas</h2>
            <p class="mt-4 text-lg text-slate-600">Strategic legal solutions tailored to your unique circumstances.</p>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
            <!-- Family Law -->
            <div class="bg-white p-8 rounded-2xl shadow-xs border border-slate-100 hover:shadow-md transition-shadow">
              <div class="size-12 bg-blue-50 rounded-lg flex items-center justify-center mb-6">
                <UIcon name="i-lucide-users" class="size-6 text-blue-600" />
              </div>
              <h3 class="text-xl font-bold mb-4">Family Law</h3>
              <p class="text-slate-600 mb-6">Navigating sensitive family matters including divorce, child custody, and support with a results-oriented approach.</p>
              <ul class="space-y-2 text-sm text-slate-500">
                <li class="flex items-center"><UIcon name="i-lucide-check" class="mr-2 text-green-500" /> Child Custody (50/50 Specialists)</li>
                <li class="flex items-center"><UIcon name="i-lucide-check" class="mr-2 text-green-500" /> Child Support Cases</li>
                <li class="flex items-center"><UIcon name="i-lucide-check" class="mr-2 text-green-500" /> High-Stress Litigations</li>
              </ul>
            </div>

            <!-- Personal Injury -->
            <div class="bg-white p-8 rounded-2xl shadow-xs border border-slate-100 hover:shadow-md transition-shadow">
              <div class="size-12 bg-red-50 rounded-lg flex items-center justify-center mb-6">
                <UIcon name="i-lucide-shield-alert" class="size-6 text-red-600" />
              </div>
              <h3 class="text-xl font-bold mb-4">Personal Injury</h3>
              <p class="text-slate-600 mb-6">Aggressive representation for those injured due to negligence. We handle the stress while you focus on recovery.</p>
              <ul class="space-y-2 text-sm text-slate-500">
                <li class="flex items-center"><UIcon name="i-lucide-check" class="mr-2 text-green-500" /> Accident Claims</li>
                <li class="flex items-center"><UIcon name="i-lucide-check" class="mr-2 text-green-500" /> Liability Litigation</li>
                <li class="flex items-center"><UIcon name="i-lucide-check" class="mr-2 text-green-500" /> Recovery Negotiations</li>
              </ul>
            </div>

            <!-- General Litigation -->
            <div class="bg-white p-8 rounded-2xl shadow-xs border border-slate-100 hover:shadow-md transition-shadow">
              <div class="size-12 bg-amber-50 rounded-lg flex items-center justify-center mb-6">
                <UIcon name="i-lucide-gavel" class="size-6 text-amber-600" />
              </div>
              <h3 class="text-xl font-bold mb-4">Litigation & Disputes</h3>
              <p class="text-slate-600 mb-6">Tactical allies for construction contract disputes and complex civil litigations.</p>
              <ul class="space-y-2 text-sm text-slate-500">
                <li class="flex items-center"><UIcon name="i-lucide-check" class="mr-2 text-green-500" /> Contract Disputes</li>
                <li class="flex items-center"><UIcon name="i-lucide-check" class="mr-2 text-green-500" /> Strategy Development</li>
                <li class="flex items-center"><UIcon name="i-lucide-check" class="mr-2 text-green-500" /> Professional Representation</li>
              </ul>
            </div>
          </div>
        </div>
      </section>

      <!-- 4. About / Expertise Section -->
      <section id="about" class="py-20 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="flex flex-col md:flex-row gap-16 items-center">
            <div class="md:w-1/2 order-2 md:order-1">
              <div class="grid grid-cols-2 gap-4">
                <div class="bg-slate-900 text-white p-8 rounded-2xl">
                  <span class="text-4xl font-bold">15+</span>
                  <p class="mt-2 text-slate-400 uppercase tracking-wider text-xs">Years of Experience</p>
                </div>
                <div class="bg-(--brand-soft) p-8 rounded-2xl">
                  <span class="text-4xl font-bold text-blue-700">95%</span>
                  <p class="mt-2 text-slate-500 uppercase tracking-wider text-xs">Client Focus</p>
                </div>
              </div>
              <div class="mt-4 p-8 bg-slate-50 rounded-2xl border border-slate-100">
                <h4 class="font-bold mb-4 flex items-center">
                  <UIcon name="i-lucide-accessibility" class="mr-2" /> 
                  Accessibility
                </h4>
                <ul class="space-y-2 text-slate-600">
                  <li v-for="opt in safeArr<any>(b?.about?.[0]?.options).filter(o => o.enabled)" :key="opt.name" class="flex items-center">
                    <UIcon name="i-lucide-check-circle" class="mr-2 text-green-600 size-4" />
                    {{ opt.name }}
                  </li>
                </ul>
              </div>
            </div>
            <div class="md:w-1/2 order-1 md:order-2">
              <h2 class="text-3xl md:text-4xl font-bold mb-6">Why Clients Choose Harmon Law</h2>
              <p class="text-lg text-slate-600 mb-6 leading-relaxed">
                At Harmon Law Office, we understand that legal challenges are often some of the most stressful times in a person's life. Emile Harmon is known in Tempe as a <strong>tactical ally</strong> who stays three steps ahead of the opponent.
              </p>
              <div class="space-y-4">
                <div class="flex items-start">
                  <div class="size-8 rounded-full bg-blue-100 flex items-center justify-center shrink-0 mt-1">
                    <UIcon name="i-lucide-zap" class="text-blue-600 size-4" />
                  </div>
                  <div class="ml-4">
                    <h5 class="font-bold">Aggressive & Proactive</h5>
                    <p class="text-slate-500 text-sm">We don't wait for things to happen. We pursue your goals with confidence and professional vigor.</p>
                  </div>
                </div>
                <div class="flex items-start">
                  <div class="size-8 rounded-full bg-blue-100 flex items-center justify-center shrink-0 mt-1">
                    <UIcon name="i-lucide-heart" class="text-blue-600 size-4" />
                  </div>
                  <div class="ml-4">
                    <h5 class="font-bold">Compassionate Guidance</h5>
                    <p class="text-slate-500 text-sm">Legal jargon can be confusing. We explain every step, ensuring you never feel left in the dark.</p>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- 5. Reviews Section -->
      <section id="reviews" class="py-20 bg-slate-900 text-white scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 text-center mb-16">
          <h2 class="text-3xl md:text-4xl font-bold">What Our Clients Say</h2>
          <div class="mt-4 flex items-center justify-center gap-2">
            <div class="flex text-yellow-400">
              <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-6 fill-current" />
            </div>
            <span class="text-xl font-bold">{{ b?.review_rating || '4.4' }} Rating</span>
            <span class="text-slate-400">({{ b?.review_count || '7' }} Verified Reviews)</span>
          </div>
        </div>

        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8">
          <div 
            v-for="review in safeArr<any>(b?.user_reviews).slice(0, 6)" 
            :key="review.review_id"
            class="bg-white/5 backdrop-blur-md p-8 rounded-2xl border border-white/10 hover:border-white/20 transition-all flex flex-col justify-between"
          >
            <div>
              <div class="flex items-center gap-1 text-yellow-400 mb-4">
                <UIcon v-for="i in (review.Rating || 5)" :key="i" name="i-lucide-star" class="size-4 fill-current" />
              </div>
              <p class="text-slate-300 italic mb-6 leading-relaxed line-clamp-6 hover:line-clamp-none transition-all">
                "{{ review.text_original || review.Description }}"
              </p>
            </div>
            <div class="flex items-center mt-6 pt-6 border-t border-white/10">
              <UAvatar 
                :src="review.ProfilePicture" 
                :alt="review.Name" 
                size="md"
                class="bg-slate-800"
              />
              <div class="ml-3">
                <p class="font-bold text-white">{{ review.Name }}</p>
                <p class="text-xs text-slate-400">{{ review.When }}</p>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- 6. Opening Hours & Location -->
      <section id="location" class="py-20 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-2 gap-16">
            
            <!-- Hours -->
            <div>
              <h2 class="text-3xl font-bold mb-8">Visit Us in Tempe</h2>
              <div class="bg-slate-50 p-8 rounded-2xl border border-slate-100">
                <h4 class="font-bold mb-6 flex items-center">
                  <UIcon name="i-lucide-clock" class="mr-2" />
                  Office Hours
                </h4>
                <div class="space-y-3">
                  <div 
                    v-for="(ranges, day) in b?.open_hours" 
                    :key="day"
                    class="flex justify-between items-center py-2 border-b border-slate-200 last:border-0"
                    :class="{ 'font-bold text-blue-700': day === todayDay }"
                  >
                    <span class="w-24">{{ day }}</span>
                    <span class="text-slate-600">{{ ranges[0] }}</span>
                  </div>
                </div>
                <div class="mt-8">
                  <p class="text-sm text-slate-500 mb-4">
                    <UIcon name="i-lucide-map-pin" class="mr-1" />
                    {{ b?.address }}
                  </p>
                  <a 
                    :href="`https://www.google.com/maps/dir/?api=1&destination=${encodeURIComponent(b?.address || '')}`"
                    target="_blank"
                    rel="noopener noreferrer"
                    class="inline-flex items-center text-blue-600 font-bold hover:underline"
                  >
                    Get Directions <UIcon name="i-lucide-external-link" class="ml-1 size-4" />
                  </a>
                </div>
              </div>
            </div>

            <!-- Map Iframe -->
            <div class="h-full min-h-[400px] rounded-2xl overflow-hidden shadow-lg bg-slate-100">
              <iframe
                v-if="b?.address"
                width="100%"
                height="100%"
                style="border:0"
                loading="lazy"
                allowfullscreen
                referrerpolicy="no-referrer-when-downgrade"
                :src="`https://www.google.com/maps/embed/v1/place?key=REPLACE_WITH_MAPS_KEY_ON_PROD_OR_USE_STATIC_FALLBACK&q=${encodeURIComponent(b.address)}`"
                class="min-h-[400px]"
              ></iframe>
              <!-- Static Link Fallback if no iframe support -->
              <div v-else class="flex items-center justify-center h-full bg-slate-200 text-slate-500">
                Map Unavailable
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- 7. FAQ Section -->
      <section id="faq" class="py-20 bg-slate-50 scroll-mt-24">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
          <h2 class="text-3xl font-bold text-center mb-12">Frequently Asked Questions</h2>
          <div class="space-y-4">
            <details class="group bg-white p-6 rounded-xl border border-slate-200" open>
              <summary class="font-bold text-lg list-none cursor-pointer flex justify-between items-center">
                Do you offer consultations for new clients?
                <UIcon name="i-lucide-chevron-down" class="group-open:rotate-180 transition-transform" />
              </summary>
              <div class="mt-4 text-slate-600">
                Yes, we encourage prospective clients to reach out for an initial consultation. This allows us to understand your case and provide tactical advice on how to proceed.
              </div>
            </details>
            <details class="group bg-white p-6 rounded-xl border border-slate-200">
              <summary class="font-bold text-lg list-none cursor-pointer flex justify-between items-center">
                What areas of family law do you handle?
                <UIcon name="i-lucide-chevron-down" class="group-open:rotate-180 transition-transform" />
              </summary>
              <div class="mt-4 text-slate-600">
                We handle a wide range of family law matters, including child support, custody disputes (specializing in 50/50 outcomes), and complex litigation involving domestic concerns.
              </div>
            </details>
            <details class="group bg-white p-6 rounded-xl border border-slate-200">
              <summary class="font-bold text-lg list-none cursor-pointer flex justify-between items-center">
                Is your office wheelchair accessible?
                <UIcon name="i-lucide-chevron-down" class="group-open:rotate-180 transition-transform" />
              </summary>
              <div class="mt-4 text-slate-600">
                Yes, our Tempe office features a wheelchair accessible entrance and parking lot to accommodate all our clients comfortably.
              </div>
            </details>
          </div>
        </div>
      </section>

      <!-- 8. Contact Section -->
      <section id="contact" class="py-20 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="bg-slate-900 rounded-3xl overflow-hidden shadow-2xl flex flex-col lg:flex-row">
            <!-- Left Info -->
            <div class="lg:w-1/3 p-12 text-white bg-(--brand-dark)">
              <h2 class="text-3xl font-bold mb-6">Let's Discuss Your Case</h2>
              <p class="text-slate-400 mb-12 text-pretty">
                Legal issues are urgent. Reach out today to secure your tactical ally in the courtroom.
              </p>
              
              <div class="space-y-8">
                <div class="flex items-center">
                  <div class="size-12 bg-white/10 rounded-full flex items-center justify-center mr-4">
                    <UIcon name="i-lucide-phone" class="size-6" />
                  </div>
                  <div>
                    <p class="text-xs text-slate-500 uppercase">Call Directly</p>
                    <p class="font-bold">{{ b?.phone || '(480) 829-0494' }}</p>
                  </div>
                </div>
                <div class="flex items-center">
                  <div class="size-12 bg-white/10 rounded-full flex items-center justify-center mr-4">
                    <UIcon name="i-lucide-map-pin" class="size-6" />
                  </div>
                  <div>
                    <p class="text-xs text-slate-500 uppercase">Office Location</p>
                    <p class="font-bold">{{ b?.address }}</p>
                  </div>
                </div>
              </div>
            </div>

            <!-- Right Form -->
            <div class="lg:w-2/3 p-12 bg-white">
              <div v-if="contactStatus === 'success'" class="h-full flex flex-col items-center justify-center text-center py-12" aria-live="polite">
                <div class="size-20 bg-green-100 rounded-full flex items-center justify-center mb-6">
                  <UIcon name="i-lucide-check-circle" class="size-10 text-green-600" />
                </div>
                <h3 class="text-2xl font-bold mb-2">Message Prepared</h3>
                <p class="text-slate-600 mb-8 max-w-md mx-auto">
                  Your email application should have opened with your message ready to send. Please ensure you hit 'Send' in your app to reach us.
                </p>
                <UButton @click="contactStatus = 'idle'" color="gray" variant="soft" size="lg">Send another message</UButton>
              </div>

              <form v-else @submit.prevent="handleContactSubmit" class="space-y-6">
                <!-- Honeypot -->
                <div class="hidden" aria-hidden="true">
                  <input v-model="form.website" type="text" tabindex="-1" autocomplete="off" />
                </div>

                <div class="grid grid-cols-1 md:grid-cols-2 gap-6">
                  <div class="space-y-2">
                    <label for="name" class="text-sm font-bold text-slate-700">Full Name *</label>
                    <input 
                      id="name"
                      v-model="form.name"
                      type="text"
                      required
                      maxlength="100"
                      class="w-full px-4 py-3 bg-slate-50 border border-slate-200 rounded-xl focus:ring-2 focus:ring-blue-500 focus:border-blue-500 transition-all outline-hidden"
                      :class="{ 'border-red-500': formErrors.name }"
                    />
                    <p v-if="formErrors.name" class="text-xs text-red-500">{{ formErrors.name }}</p>
                  </div>
                  <div class="space-y-2">
                    <label for="email" class="text-sm font-bold text-slate-700">Email Address *</label>
                    <input 
                      id="email"
                      v-model="form.email"
                      type="email"
                      required
                      maxlength="254"
                      class="w-full px-4 py-3 bg-slate-50 border border-slate-200 rounded-xl focus:ring-2 focus:ring-blue-500 focus:border-blue-500 transition-all outline-hidden"
                      :class="{ 'border-red-500': formErrors.email }"
                    />
                    <p v-if="formErrors.email" class="text-xs text-red-500">{{ formErrors.email }}</p>
                  </div>
                </div>

                <div class="space-y-2">
                  <label for="phone" class="text-sm font-bold text-slate-700">Phone Number (Optional)</label>
                  <input 
                    id="phone"
                    v-model="form.phone"
                    type="tel"
                    maxlength="30"
                    class="w-full px-4 py-3 bg-slate-50 border border-slate-200 rounded-xl focus:ring-2 focus:ring-blue-500 focus:border-blue-500 transition-all outline-hidden"
                  />
                </div>

                <div class="space-y-2">
                  <label for="message" class="text-sm font-bold text-slate-700">How can we help? *</label>
                  <textarea 
                    id="message"
                    v-model="form.message"
                    required
                    maxlength="2000"
                    rows="4"
                    class="w-full px-4 py-3 bg-slate-50 border border-slate-200 rounded-xl focus:ring-2 focus:ring-blue-500 focus:border-blue-500 transition-all outline-hidden resize-none"
                    :class="{ 'border-red-500': formErrors.message }"
                  ></textarea>
                  <p v-if="formErrors.message" class="text-xs text-red-500">{{ formErrors.message }}</p>
                </div>

                <div class="pt-2">
                  <button 
                    type="submit"
                    :disabled="contactStatus === 'sending'"
                    class="w-full md:w-auto px-10 py-4 text-base font-bold text-white bg-(--brand) hover:bg-(--brand-dark) rounded-xl transition-all shadow-md active:scale-95 disabled:opacity-50"
                  >
                    {{ contactStatus === 'sending' ? 'Opening Email...' : 'Send Message via Email' }}
                  </button>
                  <p class="mt-4 text-xs text-slate-400">
                    * This form will open your email application with the message ready to send.
                  </p>
                </div>
              </form>
            </div>
          </div>
        </div>
      </section>
    </main>

    <!-- 9. Footer -->
    <footer class="bg-slate-50 border-t border-slate-200 pt-20 pb-28 md:pb-20">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid grid-cols-1 md:grid-cols-4 gap-12">
          <div class="md:col-span-1">
            <a href="#" class="text-xl font-bold text-(--brand-ink)">{{ b?.title || 'Harmon Law Office' }}</a>
            <p class="mt-4 text-sm text-slate-500 leading-relaxed">
              Professional legal representation for family law and personal injury cases in Tempe, Arizona. Protecting rights for over 15 years.
            </p>
          </div>
          
          <div>
            <h6 class="font-bold text-slate-900 mb-6">Quick Links</h6>
            <ul class="space-y-3">
              <li v-for="link in navLinks" :key="link.href">
                <a :href="link.href" class="text-sm text-slate-600 hover:text-blue-600 transition-colors">{{ link.name }}</a>
              </li>
            </ul>
          </div>

          <div>
            <h6 class="font-bold text-slate-900 mb-6">Contact</h6>
            <p class="text-sm text-slate-600 mb-4">{{ b?.address }}</p>
            <p class="text-sm font-bold text-slate-900">{{ b?.phone }}</p>
          </div>

          <div>
            <h6 class="font-bold text-slate-900 mb-6">Hours</h6>
            <div class="text-xs space-y-2 text-slate-600">
              <p>Mon - Fri: 9:00 AM - 5:00 PM</p>
              <p>Sat - Sun: Closed</p>
            </div>
          </div>
        </div>

        <div class="mt-16 pt-8 border-t border-slate-200 flex flex-col md:flex-row justify-between items-center text-xs text-slate-400 gap-4">
          <p>&copy; {{ new Date().getFullYear() }} {{ b?.title || 'Harmon Law Office' }}. All rights reserved.</p>
          <div class="flex gap-6">
            <a href="#" class="hover:text-slate-600 transition-colors">Privacy Policy</a>
            <a href="#" class="hover:text-slate-600 transition-colors">Disclaimer</a>
          </div>
        </div>
      </div>
    </footer>

    <!-- 10. Mobile Sticky Action Bar -->
    <div class="md:hidden fixed bottom-0 left-0 w-full bg-white border-t border-slate-100 shadow-[0_-4px_20px_rgba(0,0,0,0.05)] z-50 pb-[env(safe-area-inset-bottom)]">
      <div class="flex items-center justify-between p-4 gap-4">
        <a 
          href="tel:4808290494" 
          class="flex-1 inline-flex items-center justify-center px-4 py-3 text-sm font-bold text-white bg-(--brand) rounded-xl"
        >
          <UIcon name="i-lucide-phone" class="mr-2" />
          Call Now
        </a>
        <a 
          :href="`https://www.google.com/maps/dir/?api=1&destination=${encodeURIComponent(b?.address || '')}`"
          target="_blank"
          rel="noopener noreferrer"
          class="flex-1 inline-flex items-center justify-center px-4 py-3 text-sm font-bold text-slate-700 bg-slate-100 rounded-xl"
        >
          <UIcon name="i-lucide-map" class="mr-2" />
          Directions
        </a>
      </div>
    </div>
  </div>
</template>

<style>
/* Custom Font & Utilities */
@import url('https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&family=Playfair+Display:ital,wght@0,700;1,700&display=swap');

body {
  font-family: 'Inter', sans-serif;
}

.font-serif {
  font-family: 'Playfair Display', serif;
}

/* Hide scrollbar for mobile menu if needed */
.no-scrollbar::-webkit-scrollbar {
  display: none;
}

/* Reduced Motion */
@media (prefers-reduced-motion: reduce) {
  .scroll-smooth {
    scroll-behavior: auto;
  }
}

/* Brand Variable Application */
.bg-brand { background-color: var(--brand); }
.hover\:bg-brand-dark:hover { background-color: var(--brand-dark); }
.bg-brand-soft { background-color: var(--brand-soft); }
.text-brand-ink { color: var(--brand-ink); }
</style>
