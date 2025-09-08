<template>
  <q-page class="q-pa-md">
    <!-- 1. Encabezado del Equipo -->
    <div class="row q-col-gutter-md">
      <div class="col-12 text-center">
        <h1>C.D.FAS</h1>
        <img
          src="/public/imgs/plantilla.jpg"
          alt="Equipo"
          class="q-mt-md"
          style="max-width: 100%; height: auto"
        />
        <p>Santa Ana</p>
      </div>
    </div>

    <!-- 2. Cuerpo Técnico y Jugadores -->
    <div class="row q-col-gutter-md">
      <!-- Cuerpo Técnico -->
      <div class="col-xs-12 col-sm-12 col-md-12 col-lg-3 col-xl-2">
        <h4 class="text-center">Cuerpo Técnico</h4>
        <div class="q-card q-pa-sm q-mb-md">
          <div class="row q-col-gutter-sm items-start">
            <div class="col-12">
              <img
                src="/public/imgs/dt.jpeg"
                alt="Entrenador"
                style="max-width: 100%; max-height: 200px; object-fit: cover"
              />
              <p class="text-center">Entrenador: Cristian Flores</p>
            </div>
            <div class="col-12">
              <img
                src="/public/imgs/dt2.jpeg"
                alt="Segundo Entrenador"
                style="max-width: 100%; max-height: 200px; object-fit: cover"
              />
              <p class="text-center">Segundo Entrenador: David Caneda</p>
            </div>
          </div>
        </div>
      </div>

      <!-- Jugadores -->
      <div class="col-xs-12 col-sm-12 col-md-12 col-lg-9 col-xl-10">
        <h4 class="text-center">Plantilla</h4>
        <div class="row q-col-gutter-sm">
          <!-- Porteros -->
          <div class="col-xl-3 col-lg-3 col-md-3 col-sm-6 col-xs-6">
            <div
              v-for="i in 3"
              :key="'portero' + i"
              class="q-pa-xs"
            >
              <q-card class="q-pa-sm">
                <img
                  src="/public/imgs/jugador.jpeg"
                  alt="Jugador"
                  style="display: block; margin: 0 auto; max-width: 150px; height: auto; object-fit: cover"
                />
                <p class="text-center">Portero {{ i }}</p>
              </q-card>
            </div>
          </div>

          <!-- Defensas -->
          <div class="col-xl-3 col-lg-3 col-md-3 col-sm-6 col-xs-6">
            <div
              v-for="i in 3"
              :key="'defensa' + i"
              class="q-pa-xs"
            >
              <q-card class="q-pa-sm">
                <img
                  src="/public/imgs/jugador.jpeg"
                  alt="Jugador"
                  style="display: block; margin: 0 auto; max-width: 150px; height: auto; object-fit: cover"
                />
                <p class="text-center">Defensa {{ i }}</p>
              </q-card>
            </div>
          </div>

          <!-- Volantes -->
          <div class="col-xl-3 col-lg-3 col-md-3 col-sm-6 col-xs-6">
            <div
              v-for="i in 3"
              :key="'volante' + i"
              class="q-pa-xs"
            >
              <q-card class="q-pa-sm">
                <img
                  src="/public/imgs/jugador.jpeg"
                  alt="Jugador"
                  style="display: block; margin: 0 auto; max-width: 150px; height: auto; object-fit: cover"
                />
                <p class="text-center">Volante {{ i }}</p>
              </q-card>
            </div>
          </div>

          <!-- Delanteros -->
          <div class="col-xl-3 col-lg-3 col-md-3 col-sm-6 col-xs-6">
            <div
              v-for="i in 3"
              :key="'delantero' + i"
              class="q-pa-xs"
            >
              <q-card class="q-pa-sm">
                <img
                  src="/public/imgs/jugador.jpeg"
                  alt="Jugador"
                  style="display: block; margin: 0 auto; max-width: 150px; height: auto; object-fit: cover"
                />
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

</script>
