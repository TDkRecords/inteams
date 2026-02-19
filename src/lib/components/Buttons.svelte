<script>
    import "../../routes/layout.css";
    export let text;
    export let link;
    export let icon;
    export let targets;
</script>

<a
    href={link}
    target={targets}
    class="bg-black text-white px-6 py-4 rounded-xl font-semibold hover:text-gray-300 hover:bg-black/75 border border-gray-700 transition shadow-sm hover:shadow-gray-500 hover:-translate-y-1 duration-200"
>
    <p>
        {text}
        <i class={icon}></i>
    </p>
</a>
