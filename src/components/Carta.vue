<script setup>
import { ref, computed } from 'vue'
import { productos } from '../data/productos'
import Producto from './Producto.vue'

const categoriaActiva = ref('bebidas')

const productosFiltrados = computed(() => {
    return productos.filter(producto => producto.categoria === categoriaActiva.value)
})
</script>

<template>
    <section id="carta" class="container py-5">
        <h2 class="text-center mb-4">Nuestra carta</h2>

        <ul class="nav nav-tabs justify-content-center mb-4">
            <li class="nav-item">
                <button class="nav-link" :class="{ active: categoriaActiva === 'bebidas' }"
                    @click="categoriaActiva = 'bebidas'">
                    Bebidas
                </button>
            </li>
            <li class="nav-item">
                <button class="nav-link" :class="{ active: categoriaActiva === 'dulces' }"
                    @click="categoriaActiva = 'dulces'">
                    Dulces
                </button>
            </li>
            <li class="nav-item">
                <button class="nav-link" :class="{ active: categoriaActiva === 'salados' }"
                    @click="categoriaActiva = 'salados'">
                    Salados
                </button>
            </li>
        </ul>

        <div class="row g-4">
            <div v-for="producto in productosFiltrados" :key="producto.nombre"
                class="col-12 col-md-6 col-lg-4">
                <Producto :producto="producto" />
            </div>
        </div>
    </section>
</template>
