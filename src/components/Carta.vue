<script setup>
import { productos } from '../data/productos'
import Producto from './Producto.vue'
</script>

<template>
    <section id="carta" class="container py-5">
        <h2 class="text-center mb-4">Nuestra carta</h2>
        <div class="row g-4">
            <div v-for="producto in productos" :key="producto.nombre" class="col-12 col-md-6 col-lg-4">
                <Producto :producto="producto" />
            </div>
        </div>
    </section>
</template>
