<script>
    import { getI18n } from "./i18n";
    import PdfViewer from "./PdfViewer.svelte";
    import { getPortfolioProjects } from "./portfolio-projects";

    const { t } = getI18n();

    let showPdfModal = false;

    let currentPdfUrl = "";
    let currentPdfTitle = "";
    let currentPdfDownloadName = "";

    function openPdf(event, url, title) {
        if (event.button !== 0 || event.metaKey || event.ctrlKey || event.shiftKey || event.altKey) return;

        event.preventDefault();
        currentPdfUrl = url;
        currentPdfTitle = title;
        currentPdfDownloadName = title.replace(/\s+/g, "_") + ".pdf";
        showPdfModal = true;
    }

    $: projects = getPortfolioProjects($t);
    $: featuredProjects = projects.filter((project) => project.featured);
    $: otherProjects = projects.filter((project) => !project.featured);
</script>

{#snippet projectGrid(items)}
    <div class="project-grid">
        {#each items as project (project.id)}
            <article class="project">
                <a
                    class="project-link"
                    href={project.href}
                    target={project.pdf ? undefined : "_blank"}
                    rel={project.pdf ? undefined : "noopener noreferrer"}
                    aria-label={project.imageAlt ? undefined : project.title + ": " + (project.linkLabel || $t(project.pdf ? "projects.openPdf" : "projects.openProject"))}
                    on:click={(event) => {
                        if (project.pdf) openPdf(event, project.pdf, project.title);
                    }}
                >
                    <img
                        class="project-image"
                        src={project.image}
                        alt={project.imageAlt}
                        loading="lazy"
                        decoding="async"
                        width="600"
                        height="286"
                    />
                    <div class="project-link-heading">
                        <h3>{project.title}</h3>
                        {#if project.linkLabel}
                            <span class="project-evidence">{project.linkLabel}</span>
                        {/if}
                    </div>
                </a>

                <p class="project-tags">{project.tags.join(" · ")}</p>
                <p class="project-description">{project.description}</p>

                {#if project.article}
                    <a
                        class="project-article"
                        href={project.article}
                        target="_blank"
                        rel="noopener noreferrer"
                        aria-label={(project.articleType || $t("projects.moreInfo")) + ": " + project.title}
                    >{project.articleType || $t("projects.moreInfo")}</a>
                {/if}
            </article>
        {/each}
    </div>
{/snippet}

<section id="projects" class="portfolio-projects" aria-labelledby="projects-title">
    <PdfViewer
        bind:showPdfModal
        pdfUrl={currentPdfUrl}
        title={currentPdfTitle}
        downloadName={currentPdfDownloadName}
    />

    <div class="page-width">
        <div class="project-heading">
            <h2 id="projects-title">{$t("projects.title")}</h2>
            <a href="https://github.com/pablogozalvez?tab=repositories" target="_blank" rel="noopener noreferrer">
                {$t("projects.viewArchive")}
            </a>
        </div>

        {@render projectGrid(featuredProjects)}

        <details class="project-archive">
            <summary class="button button-disclosure">
                <span class="when-closed">{$t("projects.showMore")}</span>
                <span class="when-open">{$t("projects.hideMore")}</span>
            </summary>
            {@render projectGrid(otherProjects)}
        </details>
    </div>
</section>

<style>
    .portfolio-projects {
        padding-bottom: clamp(3rem, 5vw, 4.5rem);
        background: var(--color-paper);
        color: var(--color-ink);
    }

    .project-heading {
        display: flex;
        flex-wrap: wrap;
        align-items: baseline;
        justify-content: space-between;
        column-gap: 1rem;
        padding-bottom: 0.375rem;
        margin-bottom: 1.125rem;
        border-bottom: 1px solid var(--color-rule);
        color: var(--color-heading);
    }

    .project-heading h2 {
        font-size: clamp(1.5rem, 2vw, 1.6875rem);
        font-weight: 700;
        line-height: 1.2;
    }

    .project-heading a,
    .project-article {
        color: var(--color-heading);
        text-decoration: underline;
        text-underline-offset: 0.22em;
    }

    .project-grid {
        display: grid;
        grid-template-columns: repeat(2, minmax(0, 1fr));
        gap: 2rem 1.625rem;
    }

    .project-link {
        display: block;
    }

    .project-link:hover h3,
    .project-link:focus-visible h3 {
        text-decoration: underline;
        text-underline-offset: 0.22em;
    }

    .project-image {
        display: block;
        width: 100%;
        height: auto;
        aspect-ratio: 2.1;
        border: 1px solid var(--color-rule);
        object-fit: cover;
        content-visibility: visible;
    }

    .project-image[src="/img/outreal.webp"] {
        object-position: center 54%;
    }

    .project-link-heading {
        display: flex;
        flex-wrap: wrap;
        align-items: baseline;
        column-gap: 0.75rem;
        margin-top: 0.75rem;
    }

    .project h3 {
        font-size: 1.3125rem;
        font-weight: 700;
        line-height: 1.2;
    }

    .project-evidence {
        color: var(--color-heading);
        font-size: 0.9375rem;
        text-decoration: underline;
        text-underline-offset: 0.22em;
    }

    .project-tags {
        margin-top: 0.1875rem;
        color: var(--color-heading);
        font-size: 0.9375rem;
    }

    .project-description {
        margin-top: 0.3125rem;
        line-height: 1.5;
    }

    .project-article {
        display: inline-block;
        margin-top: 0.375rem;
    }

    .project-archive {
        margin-top: 2rem;
    }

    .project-archive[open] .project-grid {
        margin-top: 0.625rem;
    }

    details[open] .when-closed,
    details:not([open]) .when-open {
        display: none;
    }

    @media (max-width: 767px) {
        .project-grid {
            grid-template-columns: minmax(0, 1fr);
            row-gap: 1.5rem;
        }

        .project-heading a {
            margin-top: 0.25rem;
        }
    }
</style>
