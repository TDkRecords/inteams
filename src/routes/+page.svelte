<script>
  import SocialMedia from "$lib/components/SocialMedia.svelte";
  import Products from "$lib/components/Products.svelte";
  import Hero from "$lib/components/Hero.svelte";
  import About from "$lib/components/About.svelte";
  import Buttoncall from "$lib/components/Buttoncall.svelte";
  import Footer from "$lib/components/Footer.svelte";
  import "@fortawesome/fontawesome-free/css/all.css";
</script>

<main class="min-h-screen bg-black text-white">
  <!-- HERO -->
  <div>
    <Hero />
  </div>

  <div class="big-card-one">
    <!-- ABOUT -->
    <div>
      <About />
    </div>

    <!-- PRODUCTS -->
    <div id="productos">
      <Products />
    </div>
  </div>

  <div class="big-card-two">
    <div id="redes">
      <SocialMedia />
    </div>

    <!-- CTA FINAL -->
    <div>
      <Buttoncall />
    </div>
  </div>

  <!-- FOOTER -->
  <div class="footer-card">
    <Footer />
  </div>
</main>

<style>
  .big-card-one {
    background-image: url("/images/bg-big-card-one.webp");
    background-size: cover;
    background-position: center;
    background-repeat: no-repeat;
    background-attachment: fixed;
  }

  .big-card-two {
    background-image: url("/images/bg-big-card-two.webp");
    background-size: cover;
    background-position: center;
    background-repeat: no-repeat;
    background-attachment: fixed;
  }

  .footer-card {
    background-image: url("/images/bg-hero.webp");
    background-size: cover;
    background-position: center;
    background-repeat: no-repeat;
  }
</style>
