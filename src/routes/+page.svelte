<script>
    import Hero from "../lib/Hero.svelte";
    import About from "../lib/About.svelte";
    import Projects from "../lib/Projects.svelte";
    import Contact from "../lib/Contact.svelte";
    import Footer from "../lib/Footer.svelte";
    import CvDrawer from "../lib/CvDrawer.svelte";

    export let data;

    let cvDrawer;

    function openCv(event) {
        cvDrawer.openCv(event.currentTarget);
    }
</script>

<main id="main-content" tabindex="-1">
    <Hero onOpenCv={openCv} />
    <Projects />
    <About onOpenCv={openCv} />
    <Contact turnstileSiteKey={data.turnstileSiteKey} />
</main>

<Footer />
<CvDrawer bind:this={cvDrawer} />
