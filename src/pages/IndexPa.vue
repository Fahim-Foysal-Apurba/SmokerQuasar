<template>
  <q-page class="">
    <div class="row q-ma-lg q-pa-sm full-container">
      <!-- Cigarette Packet -->
      <div class="bor">
        <div class="top-area">
          <div v-if="!isOpen" class="top">Cigarettes</div>
          <div v-else class="cigarettes">
            <div v-for="n in r" :key="n" class="cigarette"/>
          </div>
        </div>

        <div class="middle column q-gutter-y-md">
          <div>Remaining: {{ r }}</div>

          <q-btn
            round dense color="warning" size="sm"
            :label="isOpen ? 'Close' : 'Open'"
            @click="toggleOpen"
            style="padding:0.7rem; font-size: 1.2rem;"
          />

          <q-btn
            dense color="secondary" size="md"
            label="Take Cigarette"
            class="take-btn"
            :disabled="!isOpen || r <= 0 || !t"
            @click="takeCig"
          />
        </div>

        <div class="bottom flex flex-center text-dark">
          Smoking is injurious to health
        </div>
      </div>

      <!-- Cigarette Display -->
      <div class="cigarette-container column q-gutter-y-md">
        
        <div class="cig-wrapper">
          <div class="row">
            <div class="space"></div>
            <div class="bsmoke" :style="{ width: currentWidth + 'rem' }"></div>
            <img v-if="smoke" src="~assets/smoke.png" alt="" style="width:1.5rem;"/>
          </div>
          <div class="cigg" v-if="take">
            <div class="filter"></div>
            <div class="body" :style="{ width: currentWidth + 'rem' }"></div>
            <div v-if="f" class="tip"></div>
          </div>
        </div>
       

        <div>
          <q-btn
            dense color="secondary" size="3rem"
            :disabled="fire || l==0"
            @click="fireOn" round
          >
            <q-avatar size="5rem">
              <img src="~assets/pyromania.png">
            </q-avatar>
          </q-btn>

          <q-btn
            dense color="warning" size="3rem" style="margin:1rem"
            :disabled="!fire" round
            @click="takePuff"
          >
            <q-avatar size="5rem">
              <img src="~assets/smoking.png">
            </q-avatar>
          </q-btn>

          <q-btn
            round size="lg"
            dense color="negative"
            class="remove-ash-btn"
            :disabled="ashtrayRows.length === 0 && currentRow.length === 0"
            @click="clearAshtray"
          >
            <q-avatar size="7rem">
              <img src="~assets/ash-tray.png" style="padding:1rem;">
            </q-avatar>
          </q-btn>
        </div>
      </div>

      <!-- Ashtray -->
      <div class="ashtray column ">
        <div class="ashtray-cup">
          <!-- completed cigarette rows (bottom-up) -->
          <div v-for="(row, i) in ashtrayRows" :key="i" class="ashtray-row row justify-start">
            <div v-for="(a,j) in row" :key="j" :class="[a.type==='ash'?'ash-piece':'filter-piece']"></div>
          </div>

          <!-- current cigarette row in progress (always on top) -->
          <div v-if="currentRow.length" class="ashtray-row row">
            <div v-for="(a,j) in currentRow" :key="'cur-'+j" :class="[a.type==='ash'?'ash-piece':'filter-piece']"></div>
          </div>
        </div>
        <div class="ashtray-label row justify-center">Ashtray</div>
        <div v-if="ashC>=6"  class="row justify-center text-negative bg-warning" >You Need to clear Ashtray <!--  --></div>
        
      </div>
    </div>
  </q-page>
</template>

<script setup>
import { ref, computed } from 'vue'

const r = ref(20)
const ashC= ref(0)
const take = ref(false)
const f = ref(false)
const t = ref(true)
const isOpen = ref(false)
const fire = ref(false)
const smoke = ref(false)

const lInitial = 6
const l = ref(lInitial)
const unitWidth = 12 / lInitial
const currentWidth = computed(() => l.value * unitWidth)

// ashtray
const ashtrayRows = ref([]) // completed cigarettes
const currentRow = ref([])  // current cigarette being smoked
const ashUnitsPerCig = 6   // fixed units per cigarette

const toggleOpen = () => {
  isOpen.value = !isOpen.value

  if(r.value === 20){
  t.value = true}
}

const takeCig = () => {
  r.value--
  take.value = true
  t.value = false
  l.value = lInitial
  f.value = false
  fire.value = false
  currentRow.value = []
  ashC.value=ashC.value+1
}

const fireOn = () => {
  f.value = true
  fire.value = true
}

const takePuff = () => {
  if (l.value > 0) {
    smoke.value = true
    setTimeout(() => { smoke.value = false }, 500)
    l.value--
    addAshUnit() // add one ash unit immediately
  }

  if (l.value === 0) {
    f.value = false
    fire.value = false
    addFilterToCurrentRow()
    // move the completed cigarette to the bottom
    ashtrayRows.value.push([...currentRow.value])
    take.value = false
    t.value = true
    currentRow.value = []
  }
}

const addAshUnit = () => {
  if (currentRow.value.length < ashUnitsPerCig) {
    currentRow.value.push({ type: 'ash' })
  }
}

const addFilterToCurrentRow = () => {
  currentRow.value.push({ type: 'filter' })
}

const clearAshtray = () => {
  ashtrayRows.value = []
  currentRow.value = []
  ashC.value=0;
}
</script>

<style scoped lang="scss">
.full-container {
  width: 100%;
  display: flex;
  align-items: flex-start;
  justify-content: space-around;
}

.bor {
  position: absolute;
  left: 2rem;
  top: 2rem;
  width: 14rem;
  height: 20rem;
  border: 2px solid #333;
  border-radius: 6px;
  display: flex;
  flex-direction: column;
  overflow: hidden;
  background: #f5f5f5;
  box-shadow: 2px 2px 8px rgba(0,0,0,0.2);
}

.top-area {
  height: 5rem;
  display: flex;
  justify-content: center;
  align-items: center;

  .top {
    width: 100%;
    height: 100%;
    background: #444;
    display: flex;
    justify-content: center;
    align-items: center;
    font-weight: bold;
    color: white;
  }

  .cigarettes {
    display: grid;
    grid-template-columns: repeat(10, 1fr);
    grid-gap: 2px;
    width: 90%;

    .cigarette {
      width: 1rem;
      height: 1.5rem;
      background: #65420d;
      border-top: 0.3rem solid #d46b2c;
      border-radius: 2px;
    }
  }
}

.middle {
  flex: 1;
  display: flex;
  justify-content: center;
  align-items: center;
  background-color: #7c7a7a;
}

.bottom {
  height: 3rem;
  background: #ccc;
}

.cigarette-container {
  margin-left: 18rem;
  display: flex;
  flex-direction: column;
  align-items: center;
  height: 20rem;
}

.cig-wrapper {
  /*position: relative;*/
  width: 20rem;
  height: 5rem;
}

.cigg {
  display: flex;
  align-items: center;
  height: 5rem;
}

.filter {
  width: 6rem;
  background: #d9a066;
  height: 2rem;
  border-radius: 0.5rem;
}

.body {
  height: 2rem;
  background: #d1cece;
  border-radius: 0.5rem;
  transition: width 0.3s ease;
}

.tip {
  width: 1.5rem;
  background: orange;
  box-shadow: 0 0 6px 2px rgba(255, 165, 0, 0.7);
  height: 2rem;
  border-radius: 0.5rem;
  margin-left: 0.3rem;
}

.space{
  width: 6.5rem;
  background: #ffff;
  height: 2rem;
}

.bsmoke {
  height: 2rem;
  background: #ffff;
  transition: width 0.3s ease;
}

.smoke-img {
  position: absolute;
  top: -1rem;
  left: 50%;
  transform: translateX(-50%);
  width: 1.5rem;
  pointer-events: none;
}

.ashtray {
  margin-left: 3rem;
  display: flex;
  flex-direction: column;
  align-items: center;
}

.ashtray-cup {
  width: 13rem;
  height: 11.5rem;
  margin-top: 7rem;
  background: rgba(200,200,200,0.2);
  border: 3px solid rgba(150,150,150,0.5);
  border-radius: 0 0 25% 25%;
  display: flex;
  flex-direction: column-reverse; /* bottom-up stacking */
  justify-content: flex-start;
  padding: 0.5rem;
  gap: 0.2rem;
  overflow: hidden;
}

.ashtray-row {
  display: flex;
  gap: 0.2rem;
}

.ash-piece {
  width: 1.2rem;
  height: 2rem;
  background: #444;
  border-radius: 2px;
}

.filter-piece {
  width: 3rem;
  height: 2rem;
  background: #d9a066;
  border-radius: 2px;
}

.ashtray-label {
  margin-top: 0.5rem;
  font-size: 0.9rem;
  font-weight: bold;
  color: #444;
}
</style>
