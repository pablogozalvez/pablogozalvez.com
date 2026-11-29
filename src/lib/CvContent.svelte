<script>
    import { getI18n } from "./i18n";
    import { getPortfolioProjects } from "./portfolio-projects";
    import { CV_PDF_FILENAME, CV_PDF_URL } from "./site";

    let { standalone = false, onNavigate } = $props();
    const { t } = getI18n();
    const projects = $derived(getPortfolioProjects($t));
    const jobs = [
        { id: "accenture", company: "Accenture", expanded: true },
        { id: "university", company: "Universidad de Alicante", expanded: false },
    ];
    const sections = [
        { id: "cv-experience-title", label: "cv.index.experience" },
        { id: "cv-skills-title", label: "cv.index.skills" },
        { id: "cv-education-title", label: "cv.index.education" },
        { id: "cv-projects-title", label: "cv.index.projects" },
    ];

</script>

<div class="cv-body" class:standalone>
    <div class="cv-identity">
        <div>
            <svelte:element this={standalone ? "h1" : "h3"} class="cv-name">{$t("hero.title")}</svelte:element>
            <p class="cv-role">{$t("hero.role")}</p>
        </div>
        <p>{$t("hero.location")}</p>
    </div>

    <div class="cv-links">
        <a href="mailto:pablogozalvezr@gmail.com">{$t("contact.form.email")}</a>
        <span aria-hidden="true">/</span>
        <a href="https://github.com/pablogozalvez" target="_blank" rel="me noopener noreferrer">GitHub</a>
        <span aria-hidden="true">/</span>
        <a href="https://www.linkedin.com/in/pablogozalvez/" target="_blank" rel="me noopener noreferrer">LinkedIn</a>
        <a class="button cv-download" href={CV_PDF_URL} download={CV_PDF_FILENAME}>{$t("cv.download")}</a>
    </div>

    <nav class="cv-index" aria-label={$t("cv.index.title")}>
        {#each sections as section (section.id)}
            <a href={"#" + section.id} onclick={onNavigate}>{$t(section.label)}</a>
        {/each}
    </nav>

    <section class="cv-section" aria-labelledby="cv-experience-title">
        <svelte:element this={standalone ? "h2" : "h3"} id="cv-experience-title" class="cv-section-title" tabindex="-1">{$t("cv.experience.title")}</svelte:element>
        {#each jobs as job (job.id)}
            {@const key = "cv.experience." + job.id}
            <article class="cv-job">
                <svelte:element this={standalone ? "h3" : "h4"} class="cv-job-title">{job.company} <span aria-hidden="true">|</span> {$t(key + ".role")}</svelte:element>
                <p class="cv-job-meta">{$t(key + ".dates")} | {$t(key + ".location")}</p>
                <details open={standalone || job.expanded}>
                    <summary class="button button-disclosure">
                        <span class="when-closed">{$t("cv.showDetails")}</span>
                        <span class="when-open">{$t("cv.hideDetails")}</span>
                    </summary>
                    <ul>
                        {#each $t(key + ".details") as detail}
                            <li>{detail}</li>
                        {/each}
                    </ul>
                </details>
            </article>
        {/each}
    </section>

    <section class="cv-section" aria-labelledby="cv-skills-title">
        <svelte:element this={standalone ? "h2" : "h3"} id="cv-skills-title" class="cv-section-title" tabindex="-1">{$t("cv.skills.title")}</svelte:element>
        <ul class="cv-list">
            {#each $t("cv.skills.entries") as entry (entry.label)}
                <li><strong>{entry.label}:</strong> {entry.value}</li>
            {/each}
        </ul>
    </section>

    <section class="cv-section" aria-labelledby="cv-education-title">
        <svelte:element this={standalone ? "h2" : "h3"} id="cv-education-title" class="cv-section-title" tabindex="-1">{$t("cv.education.title")}</svelte:element>
        <p><strong>IES San Vicente</strong></p>
        <ul class="cv-list cv-entries">
            {#each $t("cv.education.entries") as entry (entry.title)}
                <li>
                    {entry.title}
                    <span class="cv-education-dates">{entry.dates}</span>
                </li>
            {/each}
        </ul>
    </section>

    <section class="cv-section" aria-labelledby="cv-projects-title">
        <svelte:element this={standalone ? "h2" : "h3"} id="cv-projects-title" class="cv-section-title" tabindex="-1">{$t("cv.index.projects")}</svelte:element>
        <ul class="cv-list cv-entries">
            {#each projects as project (project.id)}
                <li>
                    <a class="cv-project" href={project.href} target="_blank" rel="noopener noreferrer">{project.title}</a>
                    <span class="cv-project-separator" aria-hidden="true">|</span>{project.stack.join(" · ")}
                    <p>{project.summary}</p>
                </li>
            {/each}
        </ul>
    </section>
</div>

<style>
    .cv-body {
        padding: 2rem var(--cv-gutter, 0px) 3.25rem;
    }

    .cv-identity {
        display: flex;
        justify-content: space-between;
        align-items: baseline;
        gap: 1rem;
    }

    .cv-name {
        font-size: clamp(1.875rem, 4.7vw, 2.4375rem);
        font-weight: 700;
        line-height: 1.1;
    }

    .cv-role {
        margin-top: 0.375rem;
        font-size: clamp(1.125rem, 2.6vw, 1.375rem);
    }

    .cv-links {
        display: flex;
        align-items: baseline;
        flex-wrap: wrap;
        gap: 0.25rem 0.625rem;
        margin-top: 0.5625rem;
    }

    .cv-links a:not(.cv-download),
    .cv-index a,
    .cv-project {
        text-decoration: underline;
        text-underline-offset: 0.22em;
    }

    .cv-download {
        margin-inline-start: auto;
    }

    .cv-index {
        display: flex;
        flex-wrap: wrap;
        gap: 0.25rem 1rem;
        margin-top: 1.25rem;
        padding-block: 0.5rem;
        border-block: 1px solid var(--color-rule);
        color: var(--color-heading);
        font-size: 0.9375rem;
    }

    .cv-section {
        margin-top: 1.75rem;
    }

    .cv-section-title {
        padding-bottom: 0.25rem;
        margin-bottom: 0.5625rem;
        border-bottom: 1px solid var(--color-rule);
        color: var(--color-heading);
        font-size: 1.3125rem;
        font-weight: 700;
        scroll-margin-top: 4.25rem;
    }

    .cv-job + .cv-job {
        margin-top: 0.875rem;
    }

    .cv-job-title {
        font-weight: 700;
    }

    .cv-job-meta {
        margin-top: 0.1875rem;
        color: var(--color-heading);
        font-size: 0.9375rem;
    }

    .cv-job details {
        margin-top: 0.3125rem;
    }

    .cv-job ul,
    .cv-list {
        margin-top: 0.375rem;
        padding-inline-start: 1.375rem;
        list-style: square;
    }

    .cv-job li + li,
    .cv-list li + li {
        margin-top: 0.1875rem;
    }

    .cv-entries li + li {
        margin-top: 0.5rem;
    }

    .cv-project {
        font-weight: 700;
    }

    .cv-project-separator {
        margin-inline: 0.375em;
    }

    .cv-education-dates {
        display: block;
        color: var(--color-heading);
        font-size: 0.9375rem;
    }

    details[open] .when-closed,
    details:not([open]) .when-open {
        display: none;
    }

    .cv-body.standalone {
        width: min(53.75rem, calc(100% - 2.625rem));
        margin-inline: auto;
        padding-block-start: clamp(2rem, 5vw, 3.75rem);
    }

    @media (max-width: 767px) {
        .cv-body {
            padding-top: 1.625rem;
        }

        .cv-identity {
            display: block;
        }

        .cv-identity > p {
            margin-top: 0.25rem;
        }

        .cv-download {
            margin-inline-start: 0;
        }
    }
</style>
