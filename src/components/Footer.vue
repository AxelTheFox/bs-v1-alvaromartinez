<script setup>
</script>

<template>
    <footer id="contacto" class="bg-dark text-white py-5">
        <div class="container">
            <div class="row g-4">
                <div class="col-12 col-md-6">
                    <h3 class="mb-3">Wake Up Coffee</h3>
                    <p>Tu rincón favorito para disfrutar de un buen café.</p>
                    <h5 class="mt-4">Contacto</h5>
                    <p><strong>Dirección:</strong><br>Carrer Sant Francesc, 15<br>03801 Alcoi (Alacant)</p>
                    <p><strong>Teléfono:</strong> +34 600 123 456<br><strong>Email:</strong> info@wakeupcoffee.es</p>
                </div>
                <div class="col-12">
                    <h5 class="mb-3">Dónde encontrarnos</h5>
                    <div class="mapa-responsive">
                        <!--<iframe
                            src="https://www.google.com/maps?q=Carrer+Sant+Francesc,+15,+03801+Alcoi,+Alicante&output=embed"
                            title="Mapa d'Alcoi"
                            style="border: 0;"
                            allowfullscreen
                            loading="lazy"
                        ></iframe>-->
                        <iframe 
                            src="https://www.google.com/maps/embed?pb=!1m18!1m12!1m3!1d3888.331641621235!2d-0.476723123513006!3d38.696935258505974!2m3!1f0!2f0!3f0!3m2!1i1024!2i768!4f13.1!3m3!1m2!1s0xd61864c7bfbbee7%3A0xb3f2957a8e3dba9e!2sCarrer%20Sant%20Francesc%2C%2015%2C%2003801%20Alcoi%2C%20Alacant!5e1!3m2!1ses!2ses!4v1797526870578!5m2!1ses!2ses"
                            width="600"
                            height="450"
                            style="border:0;"
                            allowfullscreen=""
                            loading="lazy"
                            referrerpolicy="strict-origin-when-cross-origin"
                        ></iframe>
                    </div>
                </div>
            </div>
            <hr class="my-4">
            <p class="text-center mb-0">© {{ new Date().getFullYear() }} Wake Up Coffee. Todos los derechos reservados.</p>
        </div>
    </footer>
</template>