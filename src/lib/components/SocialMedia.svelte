<script>
    export let title = "Síguenos";
</script>

<section id="redes" class="social-section py-20 px-6">
    <div class="max-w-5xl mx-auto text-center">
        <h2 class="text-3xl font-semibold mb-3">{title}</h2>
        <p class="text-white/50 mb-10">
            Conecta con nosotros en redes sociales
        </p>

        <div class="grid md:grid-cols-4 sm:grid-cols-2 gap-6">
            <!-- WhatsApp -->
            <a
                href="https://wa.me/3168899007"
                target="_blank"
                class="social-card"
            >
                <i class="fa-brands fa-whatsapp text-2xl"></i>
                <span>WhatsApp</span>
            </a>

            <!-- Instagram -->
            <a
                href="https://www.instagram.com/inteams_?igsh=MXVzc2JtNG9ybmx5ZA=="
                target="_blank"
                class="social-card"
            >
                <i class="fa-brands fa-instagram text-2xl"></i>
                <span>Instagram</span>
            </a>

            <!-- Facebook -->
            <a
                href="https://www.facebook.com/profile.php?id=100075967055990&locale=es_LA"
                target="_blank"
                class="social-card"
            >
                <i class="fa-brands fa-facebook text-2xl"></i>
                <span>Facebook</span>
            </a>

            <!-- TikTok -->
            <a
                href="https://www.tiktok.com/@inteamspasto?_r=1&_t=ZS-9220l9plv3S&fbclid=PAY2xjawP92MZleHRuA2FlbQIxMQBzcnRjBmFwcF9pZA81NjcwNjczNDMzNTI0MjcAAaed1fU8gN_2mHCTtXgCwdLmHJ4S9NIdVbAvUqJk5OWOL1MMVxFKkO5_mVxIVQ_aem_FsBtmxCDuYLN4Nb-EmMq-w"
                target="_blank"
                class="social-card"
            >
                <i class="fa-brands fa-tiktok text-2xl"></i>
                <span>TikTok</span>
            </a>
        </div>
    </div>
</section>

<style>
    .social-card {
        display: flex;
        flex-direction: column;
        align-items: center;
        justify-content: center;
        gap: 10px;

        padding: 30px;
        border-radius: 16px;

        background: rgba(0, 0, 0, 0.8);
        border: 1px solid rgba(255, 255, 255, 0.1);

        transition: all 0.3s ease;
    }

    .social-card:hover {
        transform: translateY(-6px);
        border-color: rgba(255, 255, 255, 0.3);
        box-shadow: 0 10px 30px rgba(255, 255, 255, 0.08);
    }
</style>
