<script setup>
defineProps({
    producto: Object
})

const formatoEuros = new Intl.NumberFormat('es-ES', { style: 'currency', currency: 'EUR' })
</script>

<template>
    <div class="card h-100">
        <img :src="producto.imagen" class="card-img-top" :alt="producto.nombre">
        <div class="card-body">
            <h5 class="card-title">{{ producto.nombre }}</h5>
            <p class="card-text">{{ producto.descripcion }}</p>
            <span v-if="producto.nuevo" class="badge bg-success me-2">Nuevo</span>
            <span v-if="producto.vegano" class="badge bg-success">Vegano</span>
            <p class="fw-bold mt-3 mb-0">{{ formatoEuros.format(producto.precio) }}</p>
        </div>
    </div>
</template>
