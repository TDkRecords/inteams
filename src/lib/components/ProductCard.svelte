<script>
    export let title = "";
    export let image = "";
    export let alt = "";
</script>

<div
    class="group bg-[#1f2937]/70 backdrop-blur-md rounded-2xl overflow-hidden
         border border-white/10 hover:border-white/20
         transition-all duration-300 hover:scale-[1.03] hover:shadow-xl"
>
    <!-- Imagen 4:3 -->
    <div class="aspect-9/10 overflow-hidden">
        <img
            src={image}
            {alt}
            class="w-full h-full object-cover transition-transform duration-500 group-hover:scale-110"
        />
    </div>

    <!-- Título -->
    <div class="p-4">
        <h3 class="text-white text-lg font-semibold tracking-wide">
            {title}
        </h3>
    </div>
</div>
