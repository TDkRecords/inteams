<script>
    import Buttons from "./Buttons.svelte";
</script>

<div>
    <section class="header-container">
        <div class="grid lg:grid-cols-2 md:grid-cols-1 sm:grid-cols-1">
            <div class="flex justify-center p-5">
                <img
                    src="/images/InTeamsLogo.webp"
                    alt="Inteams logo"
                    class="rounded-full border-2 border-white/25 lg:w-120 md:w-100 sm:w-80"
                />
            </div>
            <div class="flex flex-col justify-center px-5">
                <div>
                    <h1 class="font-semibold">Lo ves, te gusta, lo pides.</h1>
                    <p class="mt-2">
                        Esferas, smartwatches, gadgets y mucho más con pagos
                        contraentrega.
                    </p>
                </div>
                <div class="grid grid-cols-2 text-center gap-5 mt-3">
                    <Buttons
                        link="#productos"
                        text="Productos"
                        icon="fa-solid fa-store"
                    />
                    <Buttons
                        link="#redes"
                        text="Redes"
                        icon="fa-solid fa-share-nodes"
                    />
                </div>
            </div>
        </div>
        <div class="flex justify-center items-center mt-5">
            <p class="text-white/25">
                <i class="fa-solid fa-truck"></i>
                Pasto — Entrega el mismo día
            </p>
        </div>
    </section>
</div>

<style>
    .header-container {
        background-image: url("/images/bg-hero.webp");
        background-size: cover;
        background-position: center;
        background-repeat: no-repeat;
        background-attachment: fixed;
    }
</style>
