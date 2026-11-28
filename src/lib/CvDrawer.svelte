<script>
    import { cubicInOut } from "svelte/easing";
    import { MediaQuery } from "svelte/reactivity";
    import { fade, fly } from "svelte/transition";
    import { getI18n } from "./i18n";
    import { IconClose } from "./icons";
    import { modal } from "./modal";
    import { getPortfolioProjects } from "./portfolio-projects";

    const { t } = getI18n();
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

    const reducedMotion = new MediaQuery("(prefers-reduced-motion: reduce)", true);
    const motionDuration = $derived(reducedMotion.current ? 0 : 320);
    const projects = $derived(getPortfolioProjects($t));
    let isOpen = $state(false);
    let isClosing = $state(false);
    const isActive = $derived(isOpen || isClosing);

    function openCv(event) {
        event.currentTarget.focus({ preventScroll: true });
        isOpen = true;
    }

    function closeCv() {
        if (!isOpen) return;
        isClosing = true;
        isOpen = false;
    }

    function cancelCv(event) {
        event.preventDefault();
        closeCv();
    }

    function closeOnBackdrop(event) {
        if (event.target === event.currentTarget) closeCv();
    }

    function goToSection(event) {
        event.preventDefault();
        const heading = document.getElementById(event.currentTarget.hash.slice(1));

        heading.focus({ preventScroll: true });
        heading.scrollIntoView({ block: "start", behavior: "instant" });
    }
</script>

<div class="cv-tab" class:is-hidden={isActive}>
    <button
        type="button"
        class="cv-trigger"
        aria-haspopup="dialog"
        aria-expanded={isActive}
        aria-controls={isActive ? "cv-drawer" : undefined}
        onclick={openCv}
    >{$t("cv.title")}</button>
</div>

{#if isOpen}
    <dialog
        id="cv-drawer"
        class="cv-modal"
        aria-labelledby="cv-drawer-title"
        use:modal
        oncancel={cancelCv}
        onclick={closeOnBackdrop}
    >
        <div
            class="cv-shade"
            aria-hidden="true"
            transition:fade={{ duration: motionDuration, easing: cubicInOut }}
        ></div>

        <div
            class="cv-drawer"
            transition:fly={{ x: "100%", opacity: 1, duration: motionDuration, easing: cubicInOut }}
            onoutroend={() => (isClosing = false)}
        >
            <header class="cv-header">
                <h2 id="cv-drawer-title" data-modal-title tabindex="-1">{$t("cv.title")}</h2>
                <button type="button" class="cv-close" aria-label={$t("cv.close")} onclick={closeCv}>
                    <IconClose class="w-5 h-5" />
                </button>
            </header>

            <div class="cv-body">
                <div class="cv-identity">
                    <div>
                        <h3>{$t("hero.title")}</h3>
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
                    <a class="cv-download" href="/media/pdf/cv.pdf" download="pablo-gozalvez-cv.pdf">{$t("cv.download")}</a>
                </div>

                <nav class="cv-index" aria-label={$t("cv.index.title")}>
                    {#each sections as section (section.id)}
                        <a href={"#" + section.id} onclick={goToSection}>{$t(section.label)}</a>
                    {/each}
                </nav>

                <section class="cv-section" aria-labelledby="cv-experience-title">
                    <h3 id="cv-experience-title" tabindex="-1">{$t("cv.experience.title")}</h3>
                    {#each jobs as job (job.id)}
                        {@const key = "cv.experience." + job.id}
                        <article class="cv-job">
                            <h4>{job.company} <span aria-hidden="true">|</span> {$t(key + ".role")}</h4>
                            <p class="cv-job-meta">{$t(key + ".dates")} | {$t(key + ".location")}</p>
                            <details open={job.expanded}>
                                <summary>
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
                    <h3 id="cv-skills-title" tabindex="-1">{$t("cv.skills.title")}</h3>
                    <ul class="cv-list">
                        {#each $t("cv.skills.entries") as entry (entry.label)}
                            <li><strong>{entry.label}:</strong> {entry.value}</li>
                        {/each}
                    </ul>
                </section>

                <section class="cv-section" aria-labelledby="cv-education-title">
                    <h3 id="cv-education-title" tabindex="-1">{$t("cv.education.title")}</h3>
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
                    <h3 id="cv-projects-title" tabindex="-1">{$t("cv.index.projects")}</h3>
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
        </div>
    </dialog>
{/if}

<style>
    .cv-tab {
        position: fixed;
        inset-inline-end: 0;
        top: 43%;
        z-index: 45;
        display: flex;
    }

    .cv-tab.is-hidden {
        opacity: 0;
        pointer-events: none;
    }

    .cv-trigger {
        min-height: var(--cv-tab-height);
        padding-inline: 1.0625rem;
        background: var(--color-heading);
        color: var(--color-paper);
        font-size: 0.875rem;
        font-weight: 700;
        letter-spacing: 0.02em;
        text-transform: uppercase;
    }

    .cv-trigger:hover {
        background: var(--color-ink);
    }

    .cv-modal {
        position: fixed;
        inset: 0;
        width: 100%;
        max-width: none;
        height: 100dvh;
        max-height: none;
        margin: 0;
        padding: 0;
        overflow: hidden;
        background: transparent;
    }

    .cv-modal::backdrop {
        background: transparent;
    }

    .cv-shade {
        position: absolute;
        inset: 0;
        background: #1f29373b;
        pointer-events: none;
    }

    .cv-drawer {
        --cv-gutter: clamp(1.3125rem, 5vw, 3rem);
        position: absolute;
        inset: 0 0 0 auto;
        width: min(53.75rem, 100%);
        overflow-y: auto;
        overscroll-behavior: contain;
        background: var(--color-paper);
        color: var(--color-ink);
    }

    .cv-header {
        position: sticky;
        top: 0;
        z-index: 1;
        display: flex;
        justify-content: space-between;
        align-items: center;
        gap: 1rem;
        min-height: 3.5rem;
        padding-inline: var(--cv-gutter);
        border-bottom: 1px solid var(--color-rule);
        background: var(--color-paper);
        color: var(--color-heading);
    }

    .cv-header h2 {
        font-size: 1.0625rem;
        font-weight: 700;
    }

    .cv-header h2:focus {
        outline: none !important;
    }

    .cv-close {
        display: grid;
        flex-shrink: 0;
        width: 2.75rem;
        height: 2.75rem;
        place-items: center;
        border: 1px solid var(--color-rule);
        background: var(--color-paper);
        color: var(--color-heading);
        transition: background-color 160ms ease, border-color 160ms ease, color 160ms ease;
    }

    .cv-close:hover {
        border-color: var(--color-heading);
        background: var(--color-heading);
        color: var(--color-paper);
    }

    .cv-body {
        padding: 2rem var(--cv-gutter) 3.25rem;
    }

    .cv-identity {
        display: flex;
        justify-content: space-between;
        align-items: baseline;
        gap: 1rem;
    }

    .cv-identity h3 {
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

    .cv-links a,
    .cv-index a,
    .cv-project,
    summary span {
        text-decoration: underline;
        text-underline-offset: 0.22em;
    }

    .cv-download {
        margin-inline-start: auto;
        font-weight: 700;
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

    .cv-section h3 {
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

    .cv-job h4 {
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

    .cv-job summary {
        width: fit-content;
        color: var(--color-heading);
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

    @media (prefers-reduced-motion: no-preference) {
        .cv-tab {
            transition: opacity 180ms ease-in-out;
        }

        @starting-style {
            .cv-tab {
                opacity: 0;
            }
        }
    }

    @media (max-width: 767px) {
        .cv-tab {
            inset: auto 0 0;
            justify-content: flex-end;
            border-top: 1px solid var(--color-rule);
            background: var(--color-paper);
        }

        .cv-trigger {
            padding-inline-end: calc(1.0625rem + env(safe-area-inset-right));
            min-height: calc(var(--cv-tab-height) + env(safe-area-inset-bottom));
            padding-bottom: env(safe-area-inset-bottom);
        }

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
