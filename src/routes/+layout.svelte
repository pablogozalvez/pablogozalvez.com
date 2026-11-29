<script>
    import SEO from "../lib/SEO.svelte";
    import Navbar from "../lib/Navbar.svelte";
    import LanguageSuggestion from "../lib/LanguageSuggestion.svelte";
    import { getLocaleFromPath, provideI18n } from "../lib/i18n";
    import { browser, dev } from "$app/env";
    import { page } from "$app/state";
    import { IconArrowUp } from "../lib/icons";
    import "../app.css";

    let { children } = $props();
    let scrollY = $state(0);
    let innerHeight = $state(0);
    let showScrollTop = $derived(innerHeight > 0 && scrollY > innerHeight * 0.8);
    let isCvPage = $derived(page.route.id === "/cv" || page.route.id === "/[lang=locale]/cv");

    const i18n = provideI18n(getLocaleFromPath(page.url.pathname));
    const { t, syncLocaleFromPath } = i18n;

    const currentPath = $derived(
        page.url.pathname + (browser ? page.url.search + page.url.hash : ""),
    );
    $effect(() => syncLocaleFromPath(page.url.pathname));

    function scrollToTop() {
        window.scrollTo({
            top: 0,
            behavior: window.matchMedia("(prefers-reduced-motion: reduce)").matches ? "instant" : "smooth",
        });
    }

    const analyticsBasePath = import.meta.env.VITE_VERCEL_OBSERVABILITY_BASEPATH || "/_vercel";
</script>

<svelte:window bind:scrollY bind:innerHeight />

<svelte:head>
    <script defer src={dev ? "https://va.vercel-scripts.com/v1/script.debug.js" : `${analyticsBasePath}/insights/script.js`}></script>
</svelte:head>

<SEO {isCvPage} />

<a class="skip-link" href="#main-content">{$t("common.skipToContent")}</a>

<Navbar {currentPath} {isCvPage} />

{#if showScrollTop}
    <button
        type="button"
        onclick={scrollToTop}
        class="button button-icon scroll-top"
        aria-label={$t("common.scrollToTop")}
    >
        <IconArrowUp class="w-5 h-5" />
    </button>
{/if}

{@render children()}

<LanguageSuggestion {currentPath} />

<style>
    .scroll-top {
        position: fixed;
        inset-inline-end: max(1.25rem, env(safe-area-inset-right));
        inset-block-end: max(1.25rem, env(safe-area-inset-bottom));
        z-index: 40;
    }

    @media (max-width: 767px) {
        .scroll-top {
            inset-block-end: calc(var(--cv-tab-height) + 1.25rem + env(safe-area-inset-bottom));
        }
    }
</style>
