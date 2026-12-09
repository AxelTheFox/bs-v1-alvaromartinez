<script setup>
import hero1 from '../assets/hero-1.jpg'
import hero2 from '../assets/hero-2.jpg'
import hero3 from '../assets/hero-3.webp'
</script>

<template>
    <div id="inicio" class="carousel slide" data-bs-ride="carousel">
        <div class="carousel-indicators">
            <button type="button" data-bs-target="#inicio" data-bs-slide-to="0" class="active"></button>
            <button type="button" data-bs-target="#inicio" data-bs-slide-to="1"></button>
            <button type="button" data-bs-target="#inicio" data-bs-slide-to="2"></button>
        </div>
        <div class="carousel-inner">
            <div class="carousel-item active">
                <img :src="hero1" class="d-block w-100" alt="Interior cafetería">
            </div>
            <div class="carousel-item">
                <img :src="hero2" class="d-block w-100" alt="Cafés">
            </div>
            <div class="carousel-item">
                <img :src="hero3" class="d-block w-100" alt="Desayunos">
            </div>
        </div>
        <button class="carousel-control-prev" type="button" data-bs-target="#inicio" data-bs-slide="prev">
            <span class="carousel-control-prev-icon"></span>
        </button>
        <button class="carousel-control-next" type="button" data-bs-target="#inicio" data-bs-slide="next">
            <span class="carousel-control-next-icon"></span>
        </button>
    </div>
</template>


<style scoped>
.carousel-item img {
    width: 100%;
    height: 550px;
    object-fit: cover;
    object-position: center;
}

.carousel-item {
    transition: transform 0.8s ease-in-out;
}

.carousel-indicators {
    margin-bottom: 20px;
}

.carousel-indicators button {
    width: 35px;
    height: 5px;
    border-radius: 5px;
    margin: 0 5px;
}

.carousel-control-prev,
.carousel-control-next {
    width: 8%;
}

@media (max-width: 576px) {
    .carousel-item img {
        height: 300px;
    }
}

@media (min-width: 577px) and (max-width: 991px) {
    .carousel-item img {
        height: 380px;
    }
}
</style>