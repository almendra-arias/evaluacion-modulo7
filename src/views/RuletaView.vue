<template>
    <div class="container text-center mt-5">
        <h2 class="mb-4">🎬 ¿Qué vemos hoy?</h2>
        <select v-model="generoSeleccionado" class="form-select mb-4">
            <option disabled value="">Selecciona un género</option>
            <option v-for="g in generos" :key="g.id" :value="g.id">{{ g.nombre }}</option>
        </select>
        <button class="btn btn-primary" @click="elegirPelicula">🎲 Elegir al azar</button>
        <div v-if="cargando" class="mt-4">
        <p>Buscando película...</p>
        </div>
        <div v-if="seleccionada && !cargando" class="mt-5 card p-4 shadow">
        <h4>🎬 Te recomiendo:</h4>
        <img :src="seleccionada.poster" alt="poster" class="img-fluid mb-3" style="max-height: 400px; object-fit: cover;"/>
        <h3 class="fw-bold">{{ seleccionada.nombre }}</h3>
        <p>{{ seleccionada.year }}</p>
        </div>
    </div>
</template>

<script setup>
import { ref, computed, onMounted } from 'vue'
import { getPeliculas } from '@/services/peliculaService'
import { getGeneros } from '@/services/generosService'


const peliculas = ref([])
const generos = ref([])
const generoSeleccionado = ref('')
const seleccionada = ref(null)
const cargando = ref(false)


onMounted(async () => {
    try {
    peliculas.value = await getPeliculas()
    generos.value = await getGeneros()
    } catch (error) {
    console.error('Error cargando datos:', error)
    }
})


const peliculasFiltradas = computed(() => {
    return peliculas.value.filter(p =>
    p.generos?.includes(generoSeleccionado.value)
    )
})


const elegirPelicula = () => {
    if (!generoSeleccionado.value) {
    alert('Selecciona un género')
    return
    } if (peliculasFiltradas.value.length === 0) {
    alert('No hay películas en este género')
    return 
    }
    cargando.value = true
    seleccionada.value = null
    setTimeout(() => {
    const index = Math.floor(Math.random() * peliculasFiltradas.value.length)
    seleccionada.value = peliculasFiltradas.value[index]
    cargando.value = false
    }, 1000)
}
</script>

<style scoped>
.card {
    max-width: 400px;
    margin: 0 auto;
    border-radius: 15px;
}

img {
    border-radius: 10px;
}
</style>