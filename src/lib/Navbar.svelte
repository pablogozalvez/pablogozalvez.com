<script>
    import { afterNavigate } from "$app/navigation";
    import { getI18n } from "./i18n";
    import { localizePath } from "./locales";

    export let currentPath;
    export let isCvPage = false;

    let activeSection = "home";

    const { t, locale } = getI18n();
    const languages = [
        { code: "es", name: "Español" },
        { code: "en", name: "English" },
    ];

    let scrollY = 0;
    let innerWidth = 0;
    let innerHeight = 0;
    let isMenuOpen = false;
    let header;
    let menuToggle;

    $: if (innerWidth >= 768) closeMenu();

    afterNavigate(closeMenu);

    $: sections = [
        { id: "home", label: $t("nav.home") },
        { id: "projects", label: $t("nav.projects") },
        { id: "about", label: $t("nav.about") },
        { id: "contact", label: $t("nav.contact") },
    ];

    $: homeLink = isCvPage ? localizePath("/", $locale) : "";
    $: cvLink = localizePath("/cv", $locale);
    $: if (!isCvPage && typeof document !== "undefined" && innerWidth && innerHeight) {
        activeSection = getActiveSection(sections, scrollY);
    }

    function closeMenu() {
        isMenuOpen = false;
    }

    function handleOutsideClick(event) {
        if (isMenuOpen && !header.contains(event.target)) closeMenu();
    }

    function handleFocusOut(event) {
        if (isMenuOpen && event.relatedTarget && !header.contains(event.relatedTarget)) closeMenu();
    }

    function handleKeydown(event) {
        if (!isMenuOpen || event.key !== "Escape") return;
        event.preventDefault();
        closeMenu();
        menuToggle.focus({ preventScroll: true });
    }

    function getActiveSection(sections, scrollY) {
        const firstSection = sections[0].id;
        if (scrollY <= 1) return firstSection;

        const { scrollHeight, clientHeight } = document.scrollingElement;
        if (scrollY >= scrollHeight - clientHeight - 1) return sections.at(-1).id;

        let active = firstSection;
        for (const { id } of sections) {
            const section = document.getElementById(id);
            if (!section) continue;
            const anchorOffset = Number.parseFloat(getComputedStyle(section).scrollMarginTop);
            if (section.getBoundingClientRect().top <= anchorOffset + 1) active = id;
        }
        return active;
    }
</script>

<svelte:window bind:scrollY bind:innerWidth bind:innerHeight on:keydown={handleKeydown} />
<svelte:document on:click={handleOutsideClick} />

<header class="portfolio-header" bind:this={header} on:focusout={handleFocusOut}>
    <div class="page-width header-inner">
        <a href={homeLink + "#home"} class="wordmark" on:click={closeMenu}>{$t("hero.title")}</a>

        <button
            type="button"
            class="button menu-toggle"
            bind:this={menuToggle}
            on:click={() => (isMenuOpen = !isMenuOpen)}
            aria-label={$t(isMenuOpen ? "nav.closeMenu" : "nav.openMenu")}
            aria-expanded={isMenuOpen}
            aria-controls="header-navigation"
        >
            <span class="menu-icon" aria-hidden="true"></span>
            {$t("nav.menu")}
        </button>

        <div id="header-navigation" class="header-navigation" class:is-open={isMenuOpen}>
            <nav class="section-links" aria-label={$t("nav.primary")}>
                {#each sections as section, index (section.id)}
                    {#if index}<span class="separator" aria-hidden="true">/</span>{/if}
                    <a
                        href={homeLink + "#" + section.id}
                        aria-current={!isCvPage && activeSection === section.id ? "location" : undefined}
                        on:click={closeMenu}
                    >{section.label}</a>
                {/each}
                <span class="separator" aria-hidden="true">/</span>
                <a href={cvLink} aria-current={isCvPage ? "page" : undefined} on:click={closeMenu}>{$t("nav.cv")}</a>
            </nav>

            <nav class="language-links" aria-label={$t("nav.language")}>
                <span class="language-label" aria-hidden="true">{$t("nav.language")}</span>
                {#each languages as language, index (language.code)}
                    {#if index}<span class="separator" aria-hidden="true">/</span>{/if}
                    <a
                        href={localizePath(currentPath, language.code)}
                        lang={language.code}
                        hreflang={language.code}
                        aria-label={language.name}
                        aria-current={$locale === language.code ? "page" : undefined}
                        on:click={closeMenu}
                    >
                        <span class="language-code">{language.code.toUpperCase()}</span>
                        <span class="language-name">{language.name}</span>
                    </a>
                {/each}
            </nav>
        </div>
    </div>
</header>

<style>
    .portfolio-header {
        position: sticky;
        top: 0;
        z-index: 50;
        border-bottom: 1px solid var(--color-rule);
        background: var(--color-paper);
        color: var(--color-heading);
    }

    .header-inner {
        display: grid;
        grid-template-columns: 1fr auto 1fr;
        align-items: center;
        gap: 1.75rem;
        min-height: 3.75rem;
    }

    .wordmark {
        justify-self: start;
        font-weight: 700;
    }

    .header-navigation {
        display: contents;
    }

    .section-links,
    .language-links {
        display: flex;
        align-items: center;
        gap: 0.6875rem;
        font-size: 0.9375rem;
    }

    .language-links {
        justify-self: end;
    }

    .separator {
        color: var(--color-heading);
    }

    a[aria-current] {
        font-weight: 700;
    }

    a:hover {
        text-decoration: underline;
        text-underline-offset: 0.22em;
    }

    .menu-toggle,
    .language-label,
    .language-name {
        display: none;
    }

    @media (width < 768px) {
        .portfolio-header {
            --mobile-header-height: 3.75rem;
            --mobile-header-gutter: 1.3125rem;
        }

        .header-inner {
            display: flex;
            justify-content: space-between;
            gap: 0.75rem;
            min-height: var(--mobile-header-height);
        }

        .wordmark {
            display: flex;
            align-items: center;
            min-height: 2.75rem;
        }

        .header-navigation:not(.is-open),
        .separator,
        .language-code {
            display: none;
        }

        .menu-toggle {
            display: inline-flex;
            flex-shrink: 0;
        }

        .menu-toggle[aria-expanded="true"] {
            background: #e2e8f0;
        }

        .menu-icon {
            position: relative;
            width: 1.125rem;
            height: 2px;
            background: currentColor;
        }

        .menu-icon::before,
        .menu-icon::after {
            content: "";
            position: absolute;
            inset: 0;
            background: currentColor;
        }

        .menu-icon::before { transform: translateY(-5px); }
        .menu-icon::after { transform: translateY(5px); }

        .menu-toggle[aria-expanded="true"] .menu-icon { background: transparent; }
        .menu-toggle[aria-expanded="true"] .menu-icon::before { transform: rotate(45deg); }
        .menu-toggle[aria-expanded="true"] .menu-icon::after { transform: rotate(-45deg); }

        .header-navigation.is-open {
            display: block;
            position: absolute;
            inset: 100% 0 auto;
            max-height: calc(100dvh - var(--mobile-header-height));
            overflow-y: auto;
            overscroll-behavior: contain;
            padding: 0.5rem var(--mobile-header-gutter) max(0.75rem, env(safe-area-inset-bottom));
            border-block: 1px solid var(--color-rule);
            background: var(--color-paper);
            box-shadow: 0 0.75rem 1.25rem #1014181a;
        }

        .section-links {
            display: grid;
            gap: 0.25rem;
            font-size: 1.0625rem;
        }

        .section-links a,
        .language-links a {
            display: flex;
            align-items: center;
            min-height: 2.75rem;
            padding-inline: 0.75rem;
            border-radius: 0.1875rem;
        }

        .section-links a[aria-current] {
            background: #f1f5f9;
        }

        .language-links {
            flex-wrap: wrap;
            justify-self: stretch;
            gap: 0.375rem;
            margin-top: 0.625rem;
            padding-top: 0.625rem;
            border-top: 1px solid var(--color-rule);
        }

        .language-label,
        .language-name {
            display: inline;
        }

        .language-label {
            margin-inline-end: auto;
        }

        .language-links a {
            justify-content: center;
            border: 1px solid var(--color-rule);
        }

        .language-links a[aria-current] {
            border-color: var(--color-heading);
            background: #f1f5f9;
        }

        .section-links a:focus-visible,
        .language-links a:focus-visible {
            outline-offset: -2px;
        }
    }
</style>
