<script setup>
</script>

<template>
    <footer id="contacto" class="bg-dark text-white py-5">
        <div class="container">
            <div class="row g-4">
                <div class="col-12 col-md-6">
                    <h3 class="mb-3">Wake Up Coffee ☕</h3>
                    <p>Tu rincón favorito para disfrutar de un buen café.</p>
                    <h5 class="mt-4">Contacto</h5>
                    <p><strong>Dirección:</strong><br>Carrer Sant Francesc, 15<br>03801 Alcoi (Alacant)</p>
                    <p><strong>Teléfono:</strong> +34 600 123 456<br><strong>Email:</strong> info@wakeupcoffee.es</p>
                </div>
                <div class="col-12 col-md-6">
                    <h5 class="mb-3">Dónde encontrarnos</h5>
                    <div class="ratio ratio-16x9">
                        <iframe
                            src="https://www.google.com/maps?q=Carrer+Sant+Francesc,+15,+03801+Alcoi,+Alicante&output=embed"
                            title="Mapa d'Alcoi"
                            style="border: 0;"
                            allowfullscreen
                            loading="lazy"
                        ></iframe>
                    </div>
                </div>
            </div>
            <hr class="my-4">
            <p class="text-center mb-0">© {{ new Date().getFullYear() }} Wake Up Coffee. Todos los derechos reservados.</p>
        </div>
    </footer>
</template>