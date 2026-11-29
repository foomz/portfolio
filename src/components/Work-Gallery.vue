<template>
  <section class="work-gallery-section w-full relative overflow-hidden" id="work-gallery">
    <!-- Video Background -->
    <video 
      autoplay 
      loop 
      muted 
      playsinline
      class="work-gallery-video absolute inset-0 w-full h-full object-cover z-0"
    >
      <source src="/WorkGalleryVid.mp4" type="video/mp4">
    </video>

    <!-- Gradient Overlay -->
    <div class="absolute inset-0 bg-gradient-to-br from-white/90 via-purple-50/85 to-blue-50/90 dark:from-gray-900/95 dark:via-purple-900/85 dark:to-indigo-900/90 z-5"></div>

    <!-- Animated Background Elements -->
    <div class="absolute top-1/4 left-1/4 w-24 h-24 sm:w-48 sm:h-48 md:w-64 md:h-64 lg:w-72 lg:h-72 bg-purple-300 dark:bg-purple-600 rounded-full mix-blend-multiply filter blur-xl opacity-20 animate-pulse z-5"></div>
    <div class="absolute top-1/3 right-1/4 w-24 h-24 sm:w-48 sm:h-48 md:w-64 md:h-64 lg:w-72 lg:h-72 bg-blue-300 dark:bg-blue-600 rounded-full mix-blend-multiply filter blur-xl opacity-20 animate-pulse animation-delay-2000 z-5"></div>
    <div class="absolute bottom-1/4 left-1/3 w-24 h-24 sm:w-48 sm:h-48 md:w-64 md:h-64 lg:w-72 lg:h-72 bg-indigo-300 dark:bg-indigo-600 rounded-full mix-blend-multiply filter blur-xl opacity-20 animate-pulse animation-delay-4000 z-5"></div>

    <div class="work-gallery-content relative z-10 w-full flex flex-col items-center px-3 sm:px-4 md:px-6 lg:px-8 py-6 sm:py-8 md:py-10 lg:py-12">
      <h3 class="work-gallery-title text-xl sm:text-2xl md:text-3xl lg:text-4xl font-bold text-center bg-gradient-to-r from-purple-600 to-blue-600 bg-clip-text text-transparent mb-2 sm:mb-3 md:mb-4 lg:mb-6 px-2"
          v-motion
          :initial="{ y: 30, opacity: 0 }"
          :visible="{ y: 0, opacity: 1, transition: { duration: 800, delay: 600 } }">
        Professional Experience Gallery
      </h3>
      <p class="work-gallery-subtitle text-sm sm:text-base md:text-lg text-gray-600 dark:text-gray-400 text-center mb-6 sm:mb-8 md:mb-10 lg:mb-12 px-2"
         v-motion
         :initial="{ y: 20, opacity: 0 }"
         :visible="{ y: 0, opacity: 1, transition: { duration: 800, delay: 700 } }">
        Showcasing selected work across various organizations and initiatives
      </p>
      <div class="work-gallery-inner w-full mx-auto px-1 sm:px-0">
        <div v-for="(position, index) in experience"
             :key="index"
             class="work-gallery-group mb-6 sm:mb-8 md:mb-10 lg:mb-12"
             v-motion
             :initial="{ y: 50, opacity: 0 }"
             :visible="{ y: 0, opacity: 1, transition: { duration: 800, delay: 700 + (index * 200) } }">
          <div class="work-gallery-group__header mb-3 sm:mb-4 md:mb-5">
            <h4 class="work-gallery-group__title text-sm sm:text-base md:text-lg lg:text-xl font-semibold text-gray-800 dark:text-white mb-1">{{ position.department }}</h4>
            <p class="work-gallery-group__period text-xs sm:text-sm md:text-base text-gray-600 dark:text-gray-400">{{ position.period }}</p>
            <a v-if="position.url" :href="position.url" target="_blank" rel="noopener noreferrer" class="text-xs sm:text-sm text-purple-600 dark:text-purple-400 hover:text-purple-700 dark:hover:text-purple-300 underline mt-1 inline-block">Event Highlights</a>
          </div>
          <!-- Photo Gallery -->
          <div v-if="position.photos && position.photos.length > 0" 
               class="work-gallery-grid grid gap-2 sm:gap-3 md:gap-4 lg:gap-6">
            <div v-for="(photo, photoIndex) in position.photos" 
                 :key="photoIndex"
                 class="work-gallery-card relative group overflow-hidden rounded-md sm:rounded-lg md:rounded-xl shadow-md sm:shadow-lg md:shadow-xl hover:shadow-2xl transition-all duration-500 hover:-translate-y-1 sm:hover:-translate-y-2 bg-white dark:bg-gray-800 border border-gray-200 dark:border-gray-700"
                 v-motion
                 :initial="{ scale: 0.8, opacity: 0 }"
                 :visible="{ scale: 1, opacity: 1, transition: { duration: 600, delay: 800 + (photoIndex * 150) } }">
              <div class="work-gallery-card__media w-full h-24 sm:h-32 md:h-40 lg:h-48 overflow-hidden bg-gray-100 dark:bg-gray-700">
                <img :src="photo.url" 
                     :alt="photo.description" 
                     class="w-full h-full object-cover transform transition-transform duration-700 group-hover:scale-110">
              </div>
              <div class="absolute inset-0 bg-gradient-to-t from-black/80 via-black/30 to-transparent opacity-0 group-hover:opacity-100 transition-opacity duration-300 flex items-end">
                <div class="work-gallery-card__caption p-2 sm:p-3 md:p-4 text-white w-full">
                  <p class="work-gallery-card__text font-semibold text-xs sm:text-sm md:text-base line-clamp-2">{{ photo.description }}</p>
                  <div class="w-full h-0.5 sm:h-1 bg-gradient-to-r from-purple-500 to-blue-500 rounded-full mt-1"></div>
                </div>
              </div>
              <!-- Photo Icon Overlay -->
              <div class="absolute top-2 sm:top-3 right-2 sm:right-3 w-6 sm:w-7 md:w-8 h-6 sm:h-7 md:h-8 bg-white/20 backdrop-blur-sm rounded-full flex items-center justify-center opacity-0 group-hover:opacity-100 transition-opacity duration-300">
                <svg class="w-3 sm:w-3.5 md:w-4 h-3 sm:h-3.5 md:h-4 text-white" fill="currentColor" viewBox="0 0 20 20">
                  <path fill-rule="evenodd" d="M4 3a2 2 0 00-2 2v10a2 2 0 002 2h12a2 2 0 002-2V5a2 2 0 00-2-2H4zm12 12H4l4-8 3 6 2-4 3 6z" clip-rule="evenodd"></path>
                </svg>
              </div>
            </div>
          </div>

          <!-- Certification -->
            <button v-if="position.certification"
              type="button"
              class="work-gallery-certificate mt-4 flex w-auto items-center gap-3 overflow-hidden rounded-lg border border-purple-200 bg-transparent p-3 text-left shadow-md transition-all duration-300 hover:-translate-y-1 hover:border-purple-400 hover:shadow-xl focus:outline-none focus:ring-2 focus:ring-purple-500 focus:ring-offset-2 dark:border-purple-700 dark:bg-transparent dark:focus:ring-offset-gray-900 sm:mt-5 sm:w-auto sm:min-w-80 mx-auto"
              :aria-label="`View certification for ${position.department}`"
              @click="openCertification(position)">
            <img :src="position.certification"
                 :alt="`Certification for ${position.department}`"
                 class="h-16 w-24 flex-none rounded-md bg-gray-100 object-cover dark:bg-gray-700 sm:h-20 sm:w-28">
            <span class="min-w-0">
              <span class="block text-xs font-medium uppercase tracking-wider text-purple-600 dark:text-purple-400">Certification</span>
              <span class="mt-1 block text-sm font-semibold text-gray-800 dark:text-white">Click to view full image</span>
            </span>
          </button>
        </div>
      </div>
    </div>

    <Teleport to="body">
      <transition name="certificate-modal">
        <div v-if="selectedCertification"
             class="fixed inset-0 z-[100] flex items-center justify-center bg-black/40 p-3 backdrop-blur-md sm:p-6"
             role="dialog"
             aria-modal="true"
             :aria-label="`Certification for ${selectedCertification.department}`"
             @click.self="closeCertification">
          <button type="button"
                  class="absolute right-3 top-3 z-10 flex h-11 w-11 items-center justify-center rounded-full bg-black/60 text-3xl text-white transition-colors hover:bg-white/20 focus:outline-none focus:ring-2 focus:ring-white sm:right-6 sm:top-6"
                  aria-label="Close certification viewer"
                  @click="closeCertification">
            <span aria-hidden="true">&times;</span>
          </button>
          <figure class="flex max-h-full max-w-full flex-col items-center gap-3">
            <img :src="selectedCertification.certification"
                 :alt="`Certification for ${selectedCertification.department}`"
                 class="max-h-[calc(100vh-6rem)] max-w-full rounded-md object-contain shadow-2xl">
            <figcaption class="max-w-3xl text-center text-sm font-medium text-white sm:text-base">
              {{ selectedCertification.department }}
            </figcaption>
          </figure>
        </div>
      </transition>
    </Teleport>
  </section>
</template>

<script setup>
import { onMounted, onUnmounted, ref } from 'vue'

const certificateUrl = (filename) => `${import.meta.env.BASE_URL}CertificateImages/${filename}`
const selectedCertification = ref(null)

const openCertification = (position) => {
  selectedCertification.value = position
  document.body.style.overflow = 'hidden'
}

const closeCertification = () => {
  selectedCertification.value = null
  document.body.style.overflow = ''
}

const handleKeydown = (event) => {
  if (event.key === 'Escape' && selectedCertification.value) {
    closeCertification()
  }
}

onMounted(() => window.addEventListener('keydown', handleKeydown))
onUnmounted(() => {
  window.removeEventListener('keydown', handleKeydown)
  document.body.style.overflow = ''
})

const experience = ref([
  {
    department: 'Combating Cybercrime - NBI, Cagayan Valley Regional Office',
    period: 'November 2025',
    photos: [
        {
            url: 'https://i.ibb.co/8hCP6Mw/tarpaulin.jpg',
            description: 'Live Seminar Workshop'
        },
        {
            url: 'https://i.ibb.co/FbHQKhwv/me.jpg',
            description: 'Cybercrime Investigation'
        }
    ],
    certification: certificateUrl('DOJ%20.jpg')
  },
  {
    department: 'HL7 FHIR RoadSafety Connectathon - Knowledge Management and Information Technology Service',
    period: 'November 2025',
    url: 'https://www.upm.edu.ph/cpt_news/connectathon-national-telehealth-center-concerned-sectors-convene-to-create-road-safety-data-systems/',
    photos: [
        {
            url: 'https://i.ibb.co/m5rFXz4Z/1.jpg',
            description: 'FHIR Implementation Workshop'
        },
        {
            url: 'https://i.ibb.co/g8VmjZd/4.jpg',
            description: 'Healthcare Interoperability Testing'
        },
        {
            url: 'https://i.ibb.co/vnwfQPR/3.jpg',
            description: 'Data Exchange Standards'
        },
        {
            url: 'https://i.ibb.co/4wHqwt3F/2.jpg',
            description: 'API Integration Session'
        }
    ],
    certification: certificateUrl('UP-RoadSafety.jpg')
  },
  {
    department: 'HL7 FHIR & Immunization Connectathon - Knowledge Management and Information Technology Service',
    period: 'June 2025',
    url: 'https://web.facebook.com/upmsilab/posts/pfbid08w1v2F1P1meGg8p8McfU5XeJNcMk9fk7EG8vkzd8QVQpWnWpjmmA49pH2r5FbnsPl',
    photos: [
        {
            url: 'https://i.ibb.co/zWfkGw33/Fhir2.jpg',
            description: 'FHIR Implementation Workshop'
        },
        {
            url: 'https://i.ibb.co/VWmLXmGw/Connectathon2.jpg',
            description: 'Healthcare Interoperability Testing'
        },
        {
            url: 'https://i.ibb.co/pjbSj29Q/Fhir.jpg',
            description: 'Data Exchange Standards'
        },
        {
            url: 'https://i.ibb.co/GQtVfgLC/Me.jpg',
            description: 'API Integration Session'
        },
        {
            url: 'https://i.ibb.co/TxHrqD66/Fhir1.jpg',
            description: 'Clinical Data Modeling'
        },
        {
            url: 'https://i.ibb.co/XkX6Tx90/Connectathon.jpg',
            description: 'Collaborative Development'
        }
    ],
    certification: certificateUrl('UNICEF.jpg')
  },
{/* {
    department: 'Regional District Offices – Investigative Services',
    period: 'March 2024 – December 2024',
    photos: [
      {
        url: 'https://i.ibb.co/ks93sdSH/bdcd22a8-0b39-4ca4-8ce5-ddeae2f26d35.jpg',
        description: 'Build OCR Entries'
      },
      {
        url: 'https://i.ibb.co/gZ3zwqRN/88a35e3f-7f81-495c-a675-f4d43145f1a8.jpg',
        description: 'Assistant Director for Regional Operations Service'
      }
    ]
  },
  {
    department: 'Technology Infrastructure Division – Information and Communication Technology Services',
    period: 'October 2022 – February 2024',
    photos: [
      {
        url: 'https://i.ibb.co/rfHtmhgz/IMG-20221128-094301.jpg',
        description: 'Data center'
      },
      {
        url: 'https://i.ibb.co/35dNFk1M/IMG-20221214-205851.jpg',
        description: 'Monitoring'
      },
      {
        url: 'https://i.ibb.co/zhBYZJ8s/IMG-20230510-170511.jpg',
        description: 'Hybrid Server'
      }
    ]
  },
  {
    department: 'Cybercrime Division – Investigative Services',
    period: 'July 2018 – September 2022',
    photos: [
      {
        url: 'https://i.ibb.co/VcX5PzSD/IMG-20200120-211120.jpg',
        description: 'HackRF One on Rasberry Pi - Simple IMSI Catcher Experiment'
      },
      {
        url: 'https://i.ibb.co/FLwwbWhB/IMG-20200123-184210.jpg',
        description: 'Drone'
      },
      {
        url: 'https://i.ibb.co/zWt8RNQ4/IMG-20200311-220315.jpg',
        description: 'Investigation Custody'
      }
    ]
  },
  {
    department: 'Digital Forensics Laboratory – Forensic Investigation Services',
    period: 'March 2018 – June 2018',
    photos: [
      {
        url: 'https://i.ibb.co/jvYKNVdg/IMG-20210818-203044.jpg',
        description: 'Forensic Analysis'
      },
      {
        url: 'https://i.ibb.co/gZQdZP2w/IMG-20230710-073704.jpg',
        description: 'Mobile Forensic'
      },
      {
        url: 'https://i.ibb.co/nNN3j4Kz/IMG-20220711-160527.jpg',
        description: 'Forensic Imaging'
      }
    ]
  } */} 
])
</script>

<style scoped>
/* Animation delays for staggered effects */
.animation-delay-2000 {
  animation-delay: 2s;
}

.animation-delay-4000 {
  animation-delay: 4s;
}

/* Enhanced pulse animation */
@keyframes enhanced-pulse {
  0%, 100% {
    opacity: 0.2;
    transform: scale(1);
  }
  50% {
    opacity: 0.3;
    transform: scale(1.05);
  }
}

.animate-pulse {
  animation: enhanced-pulse 3s cubic-bezier(0.4, 0, 0.6, 1) infinite;
}

.work-gallery-section {
  width: 100%;
  min-height: 100svh;
}

.work-gallery-video {
  min-width: 100%;
  min-height: 100%;
  object-position: center;
}

.work-gallery-content {
  min-height: 100svh;
  justify-content: center;
}

.work-gallery-inner {
  width: min(100%, 88rem);
}

.work-gallery-title {
  font-size: clamp(1.75rem, 5vw, 3rem);
  line-height: 1.1;
}

.work-gallery-group {
  min-width: 0;
}

.work-gallery-group__title {
  overflow-wrap: anywhere;
  font-size: clamp(0.95rem, 2.2vw, 1.35rem);
  line-height: 1.35;
}

.work-gallery-group__period {
  line-height: 1.5;
}

.work-gallery-grid {
  grid-template-columns: repeat(auto-fit, minmax(min(100%, 14rem), 1fr));
  gap: clamp(0.75rem, 2vw, 1.5rem);
}

.work-gallery-card {
  min-width: 0;
}

.work-gallery-card__media {
  height: auto;
  aspect-ratio: 4 / 3;
}

.work-gallery-card__caption {
  padding: clamp(0.625rem, 2vw, 1rem);
}

.work-gallery-card__text {
  overflow-wrap: anywhere;
  line-height: 1.35;
}

.certificate-modal-enter-active,
.certificate-modal-leave-active {
  transition: opacity 200ms ease;
}

.certificate-modal-enter-from,
.certificate-modal-leave-to {
  opacity: 0;
}

/* Ensure gradient and animations stay non-interactive */
#work-gallery > div:nth-child(2),
#work-gallery > div:nth-child(3),
#work-gallery > div:nth-child(4) {
  pointer-events: none;
}

@media (max-width: 420px) {
  .work-gallery-content {
    padding-left: 0.875rem;
    padding-right: 0.875rem;
  }

  .work-gallery-grid {
    grid-template-columns: 1fr;
  }
}

@media (min-width: 768px) {
  .work-gallery-inner {
    width: min(100%, calc(100vw - 3rem));
  }
}

@media (min-width: 1280px) {
  .work-gallery-inner {
    width: min(100%, 82rem);
  }
}

@media (min-width: 1536px) {
  .work-gallery-inner {
    width: min(100%, 92rem);
  }

  .work-gallery-grid {
    grid-template-columns: repeat(4, minmax(0, 1fr));
  }
}

@supports not (height: 100svh) {
  .work-gallery-section,
  .work-gallery-content {
    min-height: 100vh;
  }
}

/* Line clamping for text overflow */
.line-clamp-2 {
  display: -webkit-box;
  -webkit-line-clamp: 2;
  -webkit-box-orient: vertical;
  line-clamp: 2;
  overflow: hidden;
}

</style>
