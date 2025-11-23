<template>
  <ion-page>
    <ion-header>
      <ion-toolbar style=" --background : #3f322e; --color :#ece2df;">  
        <ion-title>Jakarta Weather</ion-title>
      </ion-toolbar>
    </ion-header>

    <ion-content>
      <ion-list>
        <ion-item v-for="(item,index) in weatherList" :key="index" class="weather-item">

          <div class="left">
            <div class="day">{{ formatDay(item.time) }}</div>
            <div class="hour">{{ formatHour(item.time) }}</div>
          </div>

          <div class="middle">
            <div class="icon">{{ item.icon }}</div>
            <div class="temp">{{ item.temperature }}</div>
          </div>

          <div class="right">
            <dic class="desc">{{ item.description }}</dic>
          </div>

        </ion-item>
      </ion-list>
    </ion-content>

  </ion-page>
</template>

<script setup lang="ts">
import { ref, onMounted } from 'vue';
import{
  IonPage,
  IonHeader,
  IonToolbar,
  IonTitle,
  IonContent,
  IonList,
  IonItem
} from "@ionic/vue";

const weatherList = ref<any[]>([]);

onMounted(async ()=> {
  await loadWeather();
});

async function loadWeather(){
  const url = "https://api.open-meteo.com/v1/forecast?latitude=-6.2&longitude=106.8&hourly=temperature_2m";

  const res = await fetch(url);
  const data = await res.json();

  const times = data.hourly.time;
  const temps = data.hourly.temperature_2m;

  weatherList.value = times.map((time:string,i:number)=> {
    const temperature = temps[i];
    const {icon,description} = getWeatherCondition(temperature);

    return {
      time,
      temperature,
      icon,
      description
    };
  });
}

function getWeatherCondition(temp:number){
  if (temp >= 30) return { icon: "☀️", description: "Cerah" };
  if (temp >= 25) return { icon: "🌤", description: "Cerah Berawan" };
  if (temp >= 20) return { icon: "☁️", description: "Berawan" };
  return { icon: "🌧", description: "Hujan" };
}

function formatDay(date:string){
  const d = new Date(date);
  return d.toLocaleDateString("en-US",{weekday : "short"}).toUpperCase();
}

function formatHour(date:string){
  const d = new Date(date);
  return d.toLocaleTimeString("en-US",{hour:"2-digit",minute:"2-digit"});
}
</script>

<style scoped>

.weather-item{
  display: flex;
  align-items: center;
  padding: 12px 10px;
  gap: 10px;
  border-bottom: 1px solid rgba(32, 32, 32, 0.986);
}

.left{
  width: 70px;
  text-align: center;
  display: flex;
  flex-direction: column;
  gap: 4px;
}

.day{
  font-weight: bold;
}

.hour{
  font-size: 12px;
  opacity: 0.7;
}

.midlle{
  display: flex;
  align-items: center;
  gap: 12px;
  flex: 1;
  justify-content: center;
}

.icon{
  font-size: 24px;
}

.temp{
  font-size: 20px;
  font-weight: 600;
}

.right{
  width: 140px;
  display: flex;
  align-items: center;
  justify-content: center;
  text-align: center;
  padding-right: 5px;
}

.desc{
  font-size: 14px;
  opacity: 0.85;
  line-height: 1.2;
}
</style>