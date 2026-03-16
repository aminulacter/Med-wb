<template>
  <ion-page>
    <ion-header>
      <ion-toolbar class="header-toolbar header-content-container ">
        <ion-buttons slot="start">
          <ion-button class="" >
          <div class="primary-background" style="padding: 0.5rem; border-radius: 0.5rem;"> 
              <Stethoscope :size="24" />
          </div>
           
            <ion-text color="dark" style="margin-left: 0.5rem;">
            <b>Walinur Health</b></ion-text>
          </ion-button>
        </ion-buttons>
        <ion-buttons slot="end">
          <ion-button fill="clear">
            <div class="nav-btn-inner">
              <Home :size="24" />
              <ion-text color="dark">
                Home
              </ion-text>
            </div>
          </ion-button>
          <ion-button>
            <div class="nav-btn-inner">
              <Stethoscope :size="24" />
              <ion-text color="dark">
                Doctors
              </ion-text>
            </div>
          </ion-button>
          <ion-button>
            <div class="nav-btn-inner">
              <calendar :size="24" />
              <ion-text color="dark">
                Appointments
              </ion-text>
            </div>
          </ion-button>
          <ion-button>
            <div class="nav-btn-inner">
              <FileText :size="24" />
              <ion-text color="dark">
                Records
              </ion-text>
            </div>
          </ion-button>
          <ion-button>
            <div class="nav-btn-inner">
              <Package :size="24" />
              <ion-text color="dark">
                Packages
              </ion-text>
            </div>
          </ion-button>
          <ion-button>
            <div class="nav-btn-inner">
              <User :size="24" />
              <ion-text color="dark">
                Profile
              </ion-text>
            </div>
          </ion-button>
        </ion-buttons>
      </ion-toolbar>
    </ion-header>

    <ion-content :fullscreen="true" class="ion-padding">
    <main class="main-content-container">
     <div class="hero-container">
      <!-- Hero Section -->
      <section class="hero">
        <div class="hero-brand">
          <ion-icon :icon="heartCircle" />
          <span>Walinur Health</span>
        </div>
        <h1 class="hero-title">Your Health, Our Priority</h1>
        <p class="hero-subtitle">
          Book appointments, order medicines & get lab tests — all in one place.
        </p>
        <ion-button expand="block" class="btn-hero-cta">Get Started</ion-button>
      </section>

      <!-- Stats -->
      <ion-grid class="stats-grid">
        <ion-row>
          <ion-col size="6" size-md="3">
            <div class="stat-card">
              <ion-icon :icon="peopleOutline" class="stat-icon" />
              <span class="stat-value">50K+</span>
              <span class="stat-label">Happy Patients</span>
            </div>
          </ion-col>
          <ion-col size="6" size-md="3">
            <div class="stat-card">
              <ion-icon :icon="medkitOutline" class="stat-icon" />
              <span class="stat-value">500+</span>
              <span class="stat-label">Expert Doctors</span>
            </div>
          </ion-col>
          <ion-col size="6" size-md="3">
            <div class="stat-card">
              <ion-icon :icon="timeOutline" class="stat-icon" />
              <span class="stat-value">24/7</span>
              <span class="stat-label">Available</span>
            </div>
          </ion-col>
          <ion-col size="6" size-md="3">
            <div class="stat-card">
              <ion-icon :icon="checkmarkCircleOutline" class="stat-icon" />
              <span class="stat-value">100%</span>
              <span class="stat-label">Solved</span>
            </div>
          </ion-col>
        </ion-row>
      </ion-grid>

      <!-- Our Services -->
      <h2 class="section-title">Our Services</h2>
      <ion-grid>
        <ion-row>
          <ion-col size="12" size-md="6">
            <ion-card class="service-card">
              <ion-card-content>
                <ion-icon :icon="peopleOutline" class="service-icon" />
                <h3>Expert Doctors</h3>
                <p>500+ verified specialists across 30+ fields</p>
              </ion-card-content>
            </ion-card>
          </ion-col>
          <ion-col size="12" size-md="6">
            <ion-card class="service-card">
              <ion-card-content>
                <ion-icon :icon="videocamOutline" class="service-icon" />
                <h3>Online Consults</h3>
                <p>Video, audio & chat consultations 24/7</p>
              </ion-card-content>
            </ion-card>
          </ion-col>
          <ion-col size="12" size-md="6">
            <ion-card class="service-card">
              <ion-card-content>
                <ion-icon :icon="flaskOutline" class="service-icon" />
                <h3>Lab Tests</h3>
                <p>Home collection with fast digital reports</p>
              </ion-card-content>
            </ion-card>
          </ion-col>
          <ion-col size="12" size-md="6">
            <ion-card class="service-card">
              <ion-card-content>
                <ion-icon :icon="medicalOutline" class="service-icon" />
                <h3>Medicine Delivery</h3>
                <p>Genuine medicines delivered to your door</p>
              </ion-card-content>
            </ion-card>
          </ion-col>
        </ion-row>
      </ion-grid>

      <!-- Why Choose + Top Doctors row on larger screens -->
      <ion-grid>
        <ion-row>
          <!-- Why Choose Walinur Health -->
          <ion-col size="12" size-md="5">
            <h2 class="section-title">Why Choose Walinur Health?</h2>
            <ion-card class="feature-card">
              <ion-card-content>
                <ion-icon :icon="shieldCheckmarkOutline" class="feature-icon" />
                <div>
                  <h3>Verified Doctors</h3>
                  <p>All doctors are verified and experienced</p>
                </div>
              </ion-card-content>
            </ion-card>
            <ion-card class="feature-card">
              <ion-card-content>
                <ion-icon :icon="timeOutline" class="feature-icon" />
                <div>
                  <h3>Quick Appointments</h3>
                  <p>Book within minutes, consult same day</p>
                </div>
              </ion-card-content>
            </ion-card>
            <ion-card class="feature-card">
              <ion-card-content>
                <ion-icon :icon="flashOutline" class="feature-icon" />
                <div>
                  <h3>Digital Records</h3>
                  <p>All your health records in one place</p>
                </div>
              </ion-card-content>
            </ion-card>
          </ion-col>

          <!-- Top Doctors -->
          <ion-col size="12" size-md="7">
            <div class="section-header">
              <h2 class="section-title">Top Doctors</h2>
              <ion-button fill="clear" size="small" class="see-all">See All</ion-button>
            </div>
            <ion-grid>
              <ion-row>
                <ion-col size="12" size-sm="6" v-for="doctor in topDoctors" :key="doctor.name">
                  <ion-card class="doctor-card" button>
                    <ion-card-content>
                      <h3>{{ doctor.name }}</h3>
                      <p class="specialty">{{ doctor.specialty }}</p>
                      <div class="doctor-meta">
                        <span class="rating">
                          <ion-icon :icon="star" />
                          {{ doctor.rating }} ({{ doctor.reviews }})
                        </span>
                        <span class="price">${{ doctor.price }} per visit</span>
                      </div>
                    </ion-card-content>
                  </ion-card>
                </ion-col>
              </ion-row>
            </ion-grid>
          </ion-col>
        </ion-row>
      </ion-grid>

      <!-- Ready to get started CTA -->
      <section class="cta-section">
        <ion-card class="cta-card">
          <ion-card-content>
            <ion-icon :icon="heartCircle" class="cta-icon" />
            <h3>Ready to get started?</h3>
            <p>Join thousands of patients who trust Walinur Health</p>
            <ion-button expand="block" fill="outline" class="btn-signup">Sign Up Now</ion-button>
          </ion-card-content>
        </ion-card>
      </section>

      <!-- Health Tips -->
      <h2 class="section-title">Health Tips</h2>
      <ion-grid>
        <ion-row>
          <ion-col size="12" size-md="4">
            <ion-card class="tip-card">
              <ion-card-content>
                <ion-icon :icon="waterOutline" class="tip-icon" />
                <h3>Stay Hydrated</h3>
                <p>Drink 8 glasses of water daily</p>
              </ion-card-content>
            </ion-card>
          </ion-col>
          <ion-col size="12" size-md="4">
            <ion-card class="tip-card">
              <ion-card-content>
                <ion-icon :icon="moonOutline" class="tip-icon" />
                <h3>Sleep Well</h3>
                <p>Aim for 7-9 hours nightly</p>
              </ion-card-content>
            </ion-card>
          </ion-col>
          <ion-col size="12" size-md="4">
            <ion-card class="tip-card">
              <ion-card-content>
                <ion-icon :icon="bicycleOutline" class="tip-icon" />
                <h3>Stay Active</h3>
                <p>30 min exercise daily</p>
              </ion-card-content>
            </ion-card>
          </ion-col>
        </ion-row>
      </ion-grid>
    </div>
    </main>
    </ion-content>
  </ion-page>
</template>

<script setup lang="ts">
import {
  IonPage,
  IonHeader,
  IonToolbar,
  IonContent,
  IonButton,
  IonButtons,
  IonIcon,
  IonGrid,
  IonRow,
  IonCol,
  IonCard,
  IonCardContent,
} from '@ionic/vue';
import {
  heartCircle,
  peopleOutline,
  medkitOutline,
  timeOutline,
  checkmarkCircleOutline,
  videocamOutline,
  flaskOutline,
  medicalOutline,
  shieldCheckmarkOutline,
  flashOutline,
  star,
  waterOutline,
  moonOutline,
  bicycleOutline,
  homeOutline,
  calendarOutline,
} from 'ionicons/icons';

import { Home, Package, FileText, Calendar, User, Stethoscope } from 'lucide-vue-next'

const topDoctors = [
  { name: 'Dr. Sarah Johnson', specialty: 'Cardiologist', rating: 4.9, reviews: 234, price: 50 },
  { name: 'Dr. James Wilson', specialty: 'Dermatologist', rating: 4.8, reviews: 187, price: 40 },
  { name: 'Dr. Amira Hassan', specialty: 'Pediatrician', rating: 4.9, reviews: 312, price: 35 },
  { name: 'Dr. Robert Chen', specialty: 'Neurologist', rating: 4.7, reviews: 156, price: 60 },
];
</script>

<style scoped>


.header-toolbar {
  --background: #fff;
  --border-width: 0 0 1px 0;
  --border-color: var(--ion-color-light);
}

.logo-icon {
  font-size: 1.5rem;
  color: var(--walinur-primary);
  margin-right: 0.25rem;
}

.nav-btn-inner {
  display: flex;
  align-items: center;
  gap: 0.5rem;
  padding: 0.5rem;
  border-radius: 0.5rem;
  font-size: 0.8rem;
}
.nav-btn-inner:hover{
 background: #E7f3f9;
} 

.logo-title {
  font-size: 1.1rem;
  font-weight: 600;
  color: #1e293b;
}

.btn-get-started {
  --background: var(--walinur-primary);
  --color: #fff;
  --border-radius: 8px;
  font-weight: 600;
}

/* Hero */
.hero {
  background: linear-gradient(135deg, #0d9488 0%, #0f766e 100%);
  border-radius: 16px;
  padding: 1.75rem;
  margin-bottom: 1.5rem;
  color: #fff;
}

.hero-brand {
  display: flex;
  align-items: center;
  gap: 0.5rem;
  font-weight: 600;
  font-size: 0.95rem;
  margin-bottom: 1rem;
  opacity: 0.95;
}

.hero-brand ion-icon {
  font-size: 1.25rem;
}

.hero-title {
  font-size: 1.75rem;
  font-weight: 700;
  margin: 0 0 0.5rem 0;
  line-height: 1.2;
}

.hero-subtitle {
  font-size: 0.95rem;
  opacity: 0.95;
  margin: 0 0 1.25rem 0;
  line-height: 1.4;
}

.btn-hero-cta {
  --background: #fff;
  --color: var(--walinur-primary);
  --border-radius: 8px;
  font-weight: 600;
}

/* Stats */
.stats-grid {
  padding: 0;
  margin-bottom: 1.5rem;
}

.stat-card {
  background: var(--walinur-bg);
  border-radius: 12px;
  padding: 1rem;
  text-align: center;
  margin-bottom: 0.75rem;
}

.stat-icon {
  font-size: 1.5rem;
  color: var(--walinur-primary);
  display: block;
  margin-bottom: 0.25rem;
}

.stat-value {
  display: block;
  font-size: 1.25rem;
  font-weight: 700;
  color: #1e293b;
}

.stat-label {
  font-size: 0.75rem;
  color: #64748b;
}

/* Sections */
.section-title {
  font-size: 1.25rem;
  font-weight: 700;
  color: #1e293b;
  margin: 0 0 1rem 0;
}

.section-header {
  display: flex;
  align-items: center;
  justify-content: space-between;
  margin-bottom: 1rem;
}

.section-header .section-title {
  margin: 0;
}

.see-all {
  --color: var(--walinur-primary);
  font-weight: 600;
}

/* Service cards */
.service-card {
  border-radius: 12px;
  box-shadow: 0 1px 3px rgba(0, 0, 0, 0.06);
  margin-bottom: 0.75rem;
}

.service-card ion-card-content {
  display: flex;
  flex-direction: column;
  gap: 0.5rem;
}

.service-icon {
  font-size: 1.75rem;
  color: var(--walinur-primary);
}

.service-card h3 {
  font-size: 1rem;
  font-weight: 600;
  margin: 0;
  color: #1e293b;
}

.service-card p {
  font-size: 0.875rem;
  color: #64748b;
  margin: 0;
}

/* Feature cards */
.feature-card {
  border-radius: 12px;
  box-shadow: 0 1px 3px rgba(0, 0, 0, 0.06);
  margin-bottom: 0.75rem;
}

.feature-card ion-card-content {
  display: flex;
  align-items: flex-start;
  gap: 1rem;
}

.feature-icon {
  font-size: 1.5rem;
  color: var(--walinur-primary);
  flex-shrink: 0;
}

.feature-card h3 {
  font-size: 1rem;
  font-weight: 600;
  margin: 0 0 0.25rem 0;
  color: #1e293b;
}

.feature-card p {
  font-size: 0.875rem;
  color: #64748b;
  margin: 0;
}

/* Doctor cards */
.doctor-card {
  border-radius: 12px;
  box-shadow: 0 1px 3px rgba(0, 0, 0, 0.06);
  margin-bottom: 0.75rem;
}

.doctor-card h3 {
  font-size: 1rem;
  font-weight: 600;
  margin: 0 0 0.25rem 0;
  color: #1e293b;
}

.specialty {
  font-size: 0.875rem;
  color: var(--walinur-primary);
  margin: 0 0 0.5rem 0;
}

.doctor-meta {
  display: flex;
  justify-content: space-between;
  align-items: center;
  flex-wrap: wrap;
  gap: 0.5rem;
}

.rating {
  font-size: 0.875rem;
  color: #64748b;
  display: inline-flex;
  align-items: center;
  gap: 0.25rem;
}

.rating ion-icon {
  color: #eab308;
  font-size: 1rem;
}

.price {
  font-size: 0.875rem;
  font-weight: 600;
  color: #1e293b;
}

/* CTA */
.cta-section {
  margin: 1.5rem 0;
}

.cta-card {
  background: linear-gradient(135deg, #0d9488 0%, #0f766e 100%);
  border-radius: 16px;
  color: #fff;
}

.cta-card ion-card-content {
  text-align: center;
  padding: 1.5rem;
}

.cta-icon {
  font-size: 2.5rem;
  margin-bottom: 0.75rem;
  opacity: 0.95;
}

.cta-card h3 {
  font-size: 1.25rem;
  font-weight: 700;
  margin: 0 0 0.5rem 0;
}

.cta-card p {
  font-size: 0.95rem;
  opacity: 0.95;
  margin: 0 0 1rem 0;
}

.btn-signup {
  --border-color: #fff;
  --color: #fff;
  font-weight: 600;
}

/* Health tips */
.tip-card {
  border-radius: 12px;
  box-shadow: 0 1px 3px rgba(0, 0, 0, 0.06);
  margin-bottom: 0.75rem;
}

.tip-card ion-card-content {
  text-align: center;
}

.tip-icon {
  font-size: 1.75rem;
  color: var(--walinur-primary);
  display: block;
  margin-bottom: 0.5rem;
}

.tip-card h3 {
  font-size: 1rem;
  font-weight: 600;
  margin: 0 0 0.25rem 0;
  color: #1e293b;
}

.tip-card p {
  font-size: 0.875rem;
  color: #64748b;
  margin: 0;
}

.main-content-container {
  margin-left: auto;
  margin-right: auto;
  max-width: 80rem;
  padding-left: 1.5rem;
  padding-right: 1.5rem;
  padding-top: 0.75rem;
  padding-bottom: 0.75rem;
  display: flex;
  justify-content: center;
  gap: 1rem;
}
.header-content-container {
  margin-left: auto;
  margin-right: auto;
  max-width: 80rem;
  padding-left: 1.5rem;
  padding-right: 1.5rem;
  padding-top: 0.75rem;
  padding-bottom: 0.75rem;
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 1rem;.primary-background {
  background: var(--walinur-primary) !important;
  color: #fff;
}
}
.primary-background {
  background: var(--walinur-primary) !important;
  color: #fff;
}
</style>
