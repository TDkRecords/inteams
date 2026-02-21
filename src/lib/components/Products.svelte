<script>
    import ProductCard from "$lib/components/ProductCard.svelte";
    let products = [
        {
            title: "Audifonos",
            alt: "audifonos-image",
        },
        {
            title: "Microfonos",
            alt: "microfonos-image",
        },
        {
            title: "Rasuradoras",
            alt: "rasuradora-image",
        },
        {
            title: "Altavoces",
            alt: "altavoces-image",
        },
    ];
</script>

<section class="px-6 py-20">
    <div class="max-w-6xl mx-auto">
        <h2 class="text-3xl md:text-4xl font-bold text-center">
            Productos destacados
        </h2>

        <div class="mt-12 grid sm:grid-cols-2 md:grid-cols-3 gap-8">
            {#each products as product}
                <div class="bg-gray-500 rounded-2xl border-2 border-gray-500">
                    <ProductCard
                        title={product.title}
                        image={product.image
                            ? product.image
                            : "/images/product-not-found.png"}
                        alt={product.image}
                    />
                </div>
            {/each}

            <!-- <div class="space-y-4">
                <ProductCard
                    title="Audífonos"
                    image="/images/audifonos.webp"
                    alt="Audífonos"
                />
            </div>

            <div class="space-y-4">
                <ProductCard
                    title="Esferas"
                    image="/images/esferas.webp"
                    alt="Esferas"
                />
            </div>

            <div class="space-y-4">
                <ProductCard
                    title="Parlantes"
                    image="/images/parlantes.webp"
                    alt="Parlantes"
                />
            </div>

            <div class="space-y-4">
                <ProductCard
                    title="Karaokes"
                    image="/images/karaoke.webp"
                    alt="Karaokes"
                />
            </div>

            <div class="space-y-4">
                <ProductCard
                    title="Termos"
                    image="/images/termos.webp"
                    alt="Termos"
                />
            </div>

            <div class="space-y-4">
                <ProductCard
                    title="Rasuradoras"
                    image="/images/rasuradoras.webp"
                    alt="Rasuradoras"
                />
            </div>

            <div class="space-y-4">
                <ProductCard
                    title="Maquinas de cortar"
                    image="/images/Maquinas-de-corte.webp"
                    alt="Maquinas de cortar"
                />
            </div> -->
        </div>
    </div>
</section>
