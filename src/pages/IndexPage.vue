<template>
  <q-page class="q-pa-md">
    <!-- 1. Encabezado del Equipo -->
    <div class="row q-col-gutter-md">
      <div class="col-12 text-center">
        <h1>Club Deportivo FAS</h1>
        <img
          src="/public/imgs/plantilla.jpg"
          alt="Equipo"
          class="q-mt-md"
          style="max-width: 100%; height: auto"
        />
        <p>Santa Ana</p>
      </div>
    </div>
    <div class="row q-col-gutter-md"></div>
    <!-- 2. Cuerpo Técnico y Jugadores -->
    <!-- Cuerpo Técnico -->
    <div class="col-xs-12 col-sm-12 col-md-12 col-lg-3 col-xl-2">
      <h4 style="text-align: center">Cuerpo Tecnico</h4>
      <div class="q-card q-pa-sm q-mb-md">
        <div class="row q-col-gutter-sm items-start">
          <!-- primer entrenador-->
          <div>
            <img
              src="/public/imgs/dt.jpeg"
              alt="Entrenador"
              style="max-width: 100%; max-height: 200px; object-fit: cover"
            />
            <p class="text-center">Entrenador: Óscar Washington Tabárez</p>
          </div>

          <!-- primer entrenador-->
          <div>
            <img
              src="/public/imgs/dt2.jpeg"
              alt="SegundoEntrenador"
              style="max-width: 100%; max-height: 200px; object-fit: cover"
            />
            <p class="text-center">Segundo Entrenador: تامال دي كيسو</p>
          </div>
        </div>
      </div>

      <!-- div jugadores -->
      <div class="col-xs-12 col-sm-12 col-md-12 col-lg-9 col-xl-9">
        <h4 style="text-align: center">Plantilla</h4>

        <!-- -->
        <div class="row q-col-gutter-sm">
          <!-- porteros -->
          <div class="col-xl-3 col-lg-3 col-md-3 col-sm-6 col-xs-6">
            <div
              v-for="i in 3"
              :key="'defensa' + i"
              class="col-xs-6 col-sm-6 col-md-3 col-lg-3 col-xl-2"
            >
              <q-card class="q-pa-sm">
                <img src="/public/imgs/jugador1.jpg" alt="Jugador" style="width: 100%" />
                <p class="text-center">Portero {{ i }}</p>
              </q-card>
            </div>
          </div>

          <!-- defensas -->
          <div class="col-xl-3 col-lg-3 col-md-3 col-sm-6 col-xs-6">
            <div
              v-for="i in 3"
              :key="'defensa' + i"
              class="col-xs-6 col-sm-6 col-md-3 col-lg-3 col-xl-2"
            >
              <q-card class="q-pa-sm">
                <img
                  src="/public/imgs/miamigobromequedobonitoelcortedepelo.jpeg"
                  alt="Jugador"
                  style="width: 100%"
                />
                <p class="text-center">Defensa {{ i }}</p>
              </q-card>
            </div>
          </div>

          <!-- medio cammpo -->
          <div class="col-xl-3 col-lg-3 col-md-3 col-sm-6 col-xs-6">
            <div
              v-for="i in 3"
              :key="'volante' + i"
              class="col-xs-6 col-sm-6 col-md-3 col-lg-3 col-xl-2"
            >
              <q-card class="q-pa-sm">
                <img src="/public/imgs/jugador3.webp" alt="Jugador" style="width: 100%" />
                <p class="text-center">Volante {{ i }}</p>
              </q-card>
            </div>
          </div>

          <!-- delanteros -->
          <div class="col-xl-3 col-lg-3 col-md-3 col-sm-6 col-xs-6">
            <div
              v-for="i in 3"
              :key="'delantero' + i"
              class="col-xs-6 col-sm-6 col-md-3 col-lg-3 col-xl-2"
            >
              <q-card class="q-pa-sm">
                <img src="/public/imgs/crowstianoRonaldo.jpg" alt="Jugador" style="width: 100%" />
                <p class="text-center">Delantero {{ i }}</p>
              </q-card>
            </div>
          </div>
        </div>
      </div>
    </div>
  </q-page>
</template>

<script setup>
// Aquí podrías agregar lógica futura si decides cargar los jugadores desde una API o archivo JSON
</script>
