<script>
    import { getI18n } from "./i18n";
    import { localizePath } from "./locales";
    import { SITE_URL } from "./site";

    export let isCvPage = false;

    const { locale, t } = getI18n();
    $: isSpanish = $locale === "es";
    $: socialImage = `${SITE_URL}/img/meta/og-image-${isSpanish ? "es" : "en"}.png`;
    $: name = $t("hero.title");
    $: profileTitle = name + " | " + $t("hero.role");
    $: title = isCvPage ? "CV | " + profileTitle : profileTitle;
    $: description = $t(isCvPage ? "seo.cvDescription" : "seo.description");
    $: path = isCvPage ? "/cv" : "/";
    $: canonicalUrl = SITE_URL + localizePath(path, $locale);
    $: ogLocale = isSpanish ? "es_ES" : "en_US";
    $: alternateLocale = isSpanish ? "en_US" : "es_ES";
    $: imageAlt = $t("seo.imageAlt");

    $: person = {
        "@type": "Person",
        "@id": `${SITE_URL}/#pablo-gozalvez`,
        name,
        alternateName: "Pablo Gozalvez",
        givenName: "Pablo",
        familyName: "Gozálvez",
        url: `${SITE_URL}/`,
        jobTitle: $t("hero.role"),
        description,
        worksFor: {
            "@type": "Organization",
            name: "Accenture",
            url: "https://www.accenture.com/",
        },
        alumniOf: {
            "@type": "EducationalOrganization",
            name: "IES San Vicente",
        },
        knowsLanguage: ["es", "ca-valencia", "en"],
        address: {
            "@type": "PostalAddress",
            addressLocality: "Alicante",
            addressCountry: "ES",
        },
        sameAs: [
            "https://www.linkedin.com/in/pablogozalvez/",
            "https://github.com/pablogozalvez",
            "https://pablogozalvez.itch.io/",
        ],
        knowsAbout: [
            "Java",
            "Spring Framework",
            "REST APIs",
            "SOAP",
            "Full-stack development",
            "Game development",
            "Unity",
            "SvelteKit",
            "Angular",
            "C#",
        ],
    };

    $: profileSchema = isCvPage
        ? {
            "@context": "https://schema.org",
            "@type": "ProfilePage",
            "@id": `${canonicalUrl}#profile`,
            url: canonicalUrl,
            name: title,
            inLanguage: $locale,
            mainEntity: person,
        }
        : { "@context": "https://schema.org", ...person };

    $: websiteSchema = {
        "@context": "https://schema.org",
        "@type": "WebSite",
        "@id": `${SITE_URL}/#website`,
        url: `${SITE_URL}/`,
        name,
        alternateName: [person.alternateName, `${name} Portfolio`],
        inLanguage: ["en", "es"],
        author: { "@id": person["@id"] },
    };
</script>

<svelte:head>
    <title>{title}</title>
    <meta name="description" content={description} />
    <meta name="robots" content="index, follow" />
    <link rel="canonical" href={canonicalUrl} />
    <link rel="alternate" hreflang="en" href={SITE_URL + localizePath(path, "en")} />
    <link rel="alternate" hreflang="es" href={SITE_URL + localizePath(path, "es")} />
    <link rel="alternate" hreflang="x-default" href={SITE_URL + localizePath(path, "en")} />

    <!-- Open Graph -->
    <meta property="og:site_name" content={name} />
    <meta property="og:type" content="website" />
    <meta property="og:locale" content={ogLocale} />
    <meta property="og:locale:alternate" content={alternateLocale} />
    <meta property="og:title" content={title} />
    <meta property="og:description" content={description} />
    <meta property="og:url" content={canonicalUrl} />
    <meta property="og:image" content={socialImage} />
    <meta property="og:image:secure_url" content={socialImage} />
    <meta property="og:image:width" content="1200" />
    <meta property="og:image:height" content="630" />
    <meta property="og:image:type" content="image/png" />
    <meta property="og:image:alt" content={imageAlt} />

    <!-- Twitter -->
    <meta name="twitter:card" content="summary_large_image" />
    <meta name="twitter:title" content={title} />
    <meta name="twitter:description" content={description} />
    <meta name="twitter:image" content={socialImage} />
    <meta name="twitter:image:alt" content={imageAlt} />

    {@html `<script type="application/ld+json">${JSON.stringify(profileSchema)}</script>`}
    {#if !isSpanish && !isCvPage}
        {@html `<script type="application/ld+json">${JSON.stringify(websiteSchema)}</script>`}
    {/if}
</svelte:head>
