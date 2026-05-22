<template>
  <ion-page>
    <ion-header :translucent="true">
      <ion-toolbar>
        <ion-title>Tugas 2 API Cuaca _ 050717324 _ Raihan Akbar
        </ion-title>
      </ion-toolbar>
    </ion-header>

    <ion-content :fullscreen="true">

      <ion-card>
        <ion-card-header>
          <ion-card-subtitle>
            Data Tempreratur PerJam
          </ion-card-subtitle>
        </ion-card-header>

        <ion-card-content>
          <ion-list v-if="dataCuaca.length > 0">
            <ion-item v-for="(item, index) in dataCuaca"
            :key="index">

            <ion-label>
              <h2>
                {{ item.waktu }}
              </h2>

              <p>
                suhu : {{ item.temperatur }} °C
              </p>
            </ion-label>
          </ion-item>
          </ion-list>

          <div v-else class="loading">
            Mengambil Data Cuaca.....
          </div>
        </ion-card-content>
      </ion-card>
    </ion-content>
  </ion-page>
</template>

<script setup lang="ts">
import { 
  IonCard,
  IonCardContent,
  IonCardHeader,
  IonCardSubtitle,
  IonContent, 
  IonHeader, 
  IonItem, 
  IonLabel, 
  IonList, 
  IonPage, 
  IonTitle, 
  IonToolbar 
  } from '@ionic/vue';

  import { ref, onMounted } from 'vue';
  const dataCuaca = ref<any[]>([])
  const getCuaca = async () => {
    try {
      const respon = await fetch (
        'https://api.open-meteo.com/v1/forecast?latitude=-6.2&longitude=106.8&hourly=temperature_2m'
      )

      const data = await respon.json()
      const waktu = data.hourly.time
      const temperatur = data.hourly.temperature_2m

      dataCuaca.value = waktu.map((waktu: string, index: number) => ({
        waktu: waktu,
        temperatur: temperatur[index]
      }))

    }

    catch (error)  {
      console.error('Error mengambil data : ', error)
    }
  }
  onMounted(() => {
    getCuaca()
  })
</script>

<style scoped>
.loading {
  text-align: center;
  margin-top: 20px;
  color: aliceblue;
}
</style>
