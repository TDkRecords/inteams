<script>
    import Buttons from "./Buttons.svelte";
</script>

<section
    class="px-6 py-24 text-center flex justify-center items-center gap-8 flex-col"
>
    <div>
        <h2 class="text-4xl font-bold">¿Qué producto estás buscando?</h2>
        <p class="text-gray-400 mt-2">
            Escríbenos y te respondemos de inmediato.
        </p>
    </div>
    <div class="flex justify-center w-full">
        <Buttons
            link="https://wa.me/3168899007"
            text="Pedir ahora"
            targets="_blank"
            icon=""
        />
    </div>
</section>
