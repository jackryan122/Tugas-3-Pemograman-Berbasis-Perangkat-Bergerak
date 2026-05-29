<template>
  <ion-page>
    <ion-content :fullscreen="true" class="ion-padding">
      
      <div class="refresh-container">
        <ion-button class="glass-btn" @click="fetchCryptoData">Refresh</ion-button>
      </div>

      <div class="crypto-list">
        <div class="crypto-item glass-card" v-for="crypto in cryptos" :key="crypto.id">
          
          <div class="col-rank">
            <span class="label">Rank</span>
            <span class="value">{{ crypto.rank }}</span>
          </div>

          <div class="col-name">
            <span class="label">{{ crypto.name }}</span>
            <span class="value symbol">{{ crypto.symbol }}</span>
          </div>

          <div class="col-price">
            <span class="label">USD</span>
            <span class="value">{{ crypto.price_usd }}</span>
          </div>

        </div>
      </div>

    </ion-content>
  </ion-page>
</template>

<script setup lang="ts">
import { ref, onMounted } from 'vue';
import { IonPage, IonContent, IonButton } from '@ionic/vue';

const cryptos = ref<any[]>([]);

const fetchCryptoData = async () => {
  try {
    const response = await fetch('https://api.coinlore.net/api/tickers/');
    const result = await response.json();
    cryptos.value = result.data; 
  } catch (error) {
    console.error('Gagal mengambil data:', error);
  }
};

onMounted(() => {
  fetchCryptoData();
});
</script>

<style scoped>
/* Background Gradient gelap-aesthetic */
ion-content {
  --background: linear-gradient(135deg, #1f1c2c 0%, #928dab 100%);
}

.refresh-container {
  display: flex;
  justify-content: center;
  margin-top: 20px;
  margin-bottom: 24px;
}

/* Tombol Refresh */
.glass-btn {
  --background: rgba(255, 255, 255, 0.12);
  --background-hover: rgba(255, 255, 255, 0.22);
  --background-activated: rgba(255, 255, 255, 0.32);
  --color: #ffffff;
  --border-radius: 12px;
  font-weight: 600;
  letter-spacing: 0.5px;
  border: 1px solid rgba(255, 255, 255, 0.2);
  backdrop-filter: blur(8px);
  -webkit-backdrop-filter: blur(8px);
  box-shadow: 0 4px 15px rgba(0, 0, 0, 0.2);
}

/* Container utama sekarang hanya mengatur jarak antar item */
.crypto-list {
  display: flex;
  flex-direction: column;
  gap: 16px; /* Jarak antar baris */
  padding-bottom: 20px;
}

/* Setiap Baris Menjadi Kartu Kaca (Glass Card) Terpisah */
.glass-card {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 16px 20px;
  
  /* Efek Glassmorphism dipindah ke sini */
  background: rgba(255, 255, 255, 0.07); 
  backdrop-filter: blur(16px);          
  -webkit-backdrop-filter: blur(16px);   
  border: 1px solid rgba(255, 255, 255, 0.15); 
  border-radius: 16px;                  
  box-shadow: 0 8px 24px rgba(0, 0, 0, 0.15); 
}

/* Layout Susunan Kolom */
.col-rank {
  display: flex;
  flex-direction: column;
  align-items: center;
  width: 50px;
}

.col-name {
  display: flex;
  flex-direction: column;
  flex: 1;
  padding-left: 20px;
}

.col-price {
  display: flex;
  flex-direction: column;
  align-items: flex-end; /* Diubah ke kanan agar lebih rapi di layout kartu terpisah */
  min-width: 90px;
}

/* Tipografi */
.label {
  font-size: 11px;
  color: rgba(255, 255, 255, 0.6); 
  text-transform: uppercase;
  letter-spacing: 0.8px;
  margin-bottom: 4px;
}

.value {
  font-size: 16px;
  font-weight: 600;
  color: #ffffff; 
  text-shadow: 0 1px 3px rgba(0, 0, 0, 0.2);
}

.symbol {
  font-size: 20px;
  font-weight: 700;
}
</style>