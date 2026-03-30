<template>
    <div class="card shadow">
        <img :src="pelicula.poster" :alt="pelicula.nombre" class="card-img-top">
        <div class="card-body">
            <h5 class="card-title">
                {{ pelicula.nombre }}
            </h5>
            <p class="card-text text-muted">
                {{ pelicula.year }}    
            </p>
            <p class="card-text text-muted small">
                <span class="me-3">🎭 Actores: {{ pelicula.actores ? pelicula.actores.length : 0 }}</span>
                <span>🎬 Géneros:  {{ pelicula.generos ? pelicula.generos.length : 0 }}</span>
            </p>
        </div>
        <div class="d-flex justify-content-center gap-2 card-footer">
                <RouterLink :to="`/peliculas/${pelicula.id}`" class="btn btn-sm btn-info">Detalles</RouterLink>
                <button v-if="isAdmin"@click="emit('edit', pelicula)" class="btn btn-sm btn-primary">Editar</button>
                <button v-if="isAdmin" @click="emit('delete', pelicula.id)" class="btn btn-sm btn-danger">Eliminar</button>
        </div>
    </div>
</template>
<script setup> 
import { computed } from 'vue'
import { useStore } from 'vuex'

const store = useStore()
const isAdmin = computed(() => store.state.rol === 'admin')
const props = defineProps({
    pelicula: Object
})
const emit = defineEmits([
    'edit',
    'delete'
])
</script>
<style>
</style>