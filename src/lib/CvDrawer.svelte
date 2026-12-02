<script>
    import { onDestroy, untrack } from "svelte";
    import { cubicInOut } from "svelte/easing";
    import { Tween } from "svelte/motion";
    import { MediaQuery } from "svelte/reactivity";
    import { cvJobs } from "./cv-experience";
    import { getI18n } from "./i18n";
    import { IconArrowUp, IconClose } from "./icons";
    import { localizePath } from "./locales";
    import { modal } from "./modal";
    import { getPortfolioProjects } from "./portfolio-projects";

    const { t, locale } = getI18n();
    const selectedProjects = $derived(getPortfolioProjects($t).filter((project) => project.featured).slice(0, 2));
    const reducedMotion = new MediaQuery("(prefers-reduced-motion: reduce)", true);
    const hover = new MediaQuery("(any-hover: hover)", false);
    const mobile = new MediaQuery("(width < 768px)", false);
    const motionDuration = $derived(reducedMotion.current ? 0 : 320);
    const canPreview = $derived(!mobile.current && hover.current && !reducedMotion.current);
    const reveal = new Tween(0, { easing: cubicInOut });
    const shade = new Tween(0, { easing: cubicInOut });
    let phase = $state("closed");
    let hoverTimer;
    let hoverOpening;
    let tab;
    const isActive = $derived(phase === "open" || phase === "closing");

    $effect(() => {
        if (!canPreview) untrack(cancelPreview);
        else if (phase === "preview" && reveal.current >= 0.75) untrack(openCv);
    });

    onDestroy(clearHoverTimer);

    function clearHoverTimer() {
        clearTimeout(hoverTimer);
        hoverTimer = undefined;
    }

    function schedulePreview(event) {
        if (!canPreview || phase !== "closed" || hoverTimer !== undefined) return;
        if ((event.pointerType !== "mouse" && event.pointerType !== "pen") || event.buttons !== 0) return;

        const pointerId = event.pointerId;
        hoverTimer = setTimeout(async () => {
            hoverTimer = undefined;
            const opening = { pointerId, keepOpenAt: Infinity };
            hoverOpening = opening;
            phase = "preview";
            await reveal.set(1, { duration: motionDuration });
            opening.keepOpenAt = performance.now() + 200;
        }, 150);
    }

    function cancelPreview() {
        clearHoverTimer();
        if (phase !== "preview") return;

        hoverOpening = undefined;
        phase = "closed";
        reveal.set(0, { duration: motionDuration / 2 });
    }

    function openCv(opener) {
        clearHoverTimer();
        if (isActive) return;

        if (opener) {
            hoverOpening = undefined;
            opener.focus({ preventScroll: true });
        }
        phase = "open";
        if (reveal.target !== 1) reveal.set(1, { duration: motionDuration });
        shade.set(1, { duration: motionDuration * (1 - reveal.current) });
    }

    async function closeCv() {
        if (phase !== "open") return;

        hoverOpening = undefined;
        phase = "closing";
        await Promise.all([
            reveal.set(0, { duration: motionDuration }),
            shade.set(0, { duration: motionDuration }),
        ]);
        phase = "closed";
    }

    function canCancelHoverOpening(event) {
        return hoverOpening?.pointerId === event.pointerId && performance.now() < hoverOpening.keepOpenAt;
    }

    function closeOnHoverLeave(event) {
        if (canCancelHoverOpening(event)) closeCv();
    }

    function closeOnBackdropHover(event) {
        if (event.target !== event.currentTarget || !canCancelHoverOpening(event)) return;

        const { left, right, top, bottom } = tab.getBoundingClientRect();
        const { clientX, clientY } = event;
        const overTab = clientX >= left && clientX < right && clientY >= top && clientY < bottom;
        if (overTab) return;

        closeCv();
    }

    function attachModal(dialog) {
        return modal(dialog).destroy;
    }

    function cancelCv(event) {
        event.preventDefault();
        closeCv();
    }

    function closeOnBackdrop(event) {
        if (event.target === event.currentTarget) closeCv();
    }
</script>

<div
    class="cv-handle"
    role="presentation"
    class:is-previewing={phase === "preview"}
    style:--cv-reveal={reveal.current}
    onpointerleave={cancelPreview}
    onpointercancel={cancelPreview}
>
    <div class="cv-tab" class:is-retracted={phase === "open"} bind:this={tab}>
        <button
            type="button"
            class="button button-primary cv-trigger"
            aria-haspopup="dialog"
            aria-expanded={isActive}
            aria-controls={isActive ? "cv-drawer" : undefined}
            onpointermove={schedulePreview}
            onpointerdown={clearHoverTimer}
            onclick={(event) => openCv(event.currentTarget)}
        >{$t("cv.preview")}</button>
    </div>
</div>

{#if phase !== "closed" || reveal.current > 0}
    <dialog
        id="cv-drawer"
        class="cv-modal"
        class:is-preview={!isActive}
        inert={!isActive}
        aria-labelledby="cv-drawer-title"
        {@attach isActive ? attachModal : undefined}
        oncancel={cancelCv}
        onclick={closeOnBackdrop}
        onpointermove={closeOnBackdropHover}
        onpointerleave={closeOnHoverLeave}
        onpointercancel={closeOnHoverLeave}
    >
        <div
            class="cv-shade"
            aria-hidden="true"
            style:opacity={shade.current}
        ></div>

        <div
            class="cv-drawer"
            style:--cv-offset={`${(1 - reveal.current) * 100}%`}
        >
            <header class="cv-header">
                <h2 id="cv-drawer-title" data-modal-title tabindex="-1">{$t("cv.preview")}</h2>
                <button type="button" class="button button-icon" aria-label={$t("cv.close")} onclick={closeCv}>
                    <IconClose class="w-5 h-5" />
                </button>
            </header>

            <!-- svelte-ignore a11y_no_noninteractive_tabindex (Permite desplazar el resumen con el teclado.) -->
            <div class="cv-summary" role="region" aria-labelledby="cv-summary-name" tabindex="0">
                <h3 class="cv-summary-name" id="cv-summary-name">{$t("hero.title")}</h3>
                <p class="cv-summary-role">{$t("hero.role")}</p>
                <p class="cv-summary-meta">{$t("hero.location")}</p>

                <section class="cv-summary-section">
                    <h4>{$t("cv.index.experience")}</h4>
                    <ul class="cv-summary-entries">
                        {#each cvJobs as job (job.id)}
                            {@const key = "cv.experience." + job.id}
                            <li>
                                <strong>{job.company}</strong> · {$t(key + ".role")}
                                <span class="cv-summary-meta">{$t(key + ".dates")}</span>
                                <ul class="cv-highlights">
                                    {#each $t(key + ".details").slice(0, job.previewDetailCount) as detail}
                                        <li>{detail}</li>
                                    {/each}
                                </ul>
                            </li>
                        {/each}
                    </ul>
                </section>

                <section class="cv-summary-section">
                    <h4>{$t("cv.index.skills")}</h4>
                    <p>Java · Spring · REST · SOAP · SQL · Docker</p>
                </section>

                <section class="cv-summary-section">
                    <h4>{$t("cv.index.education")}</h4>
                    <ul class="cv-summary-entries">
                        {#each $t("cv.education.entries") as entry (entry.title)}
                            <li>
                                {entry.title}
                                <span class="cv-summary-meta">{entry.dates}</span>
                            </li>
                        {/each}
                    </ul>
                </section>

                <section class="cv-summary-section">
                    <h4>{$t("projects.title")}</h4>
                    <ul>
                        {#each selectedProjects as project (project.id)}
                            <li><strong>{project.title}</strong> · {project.summary}</li>
                        {/each}
                    </ul>
                </section>
            </div>

            <footer class="cv-footer">
                <a class="cv-footer-link" href={localizePath("/cv", $locale)}>
                    <span>{$t("cv.viewFull")}</span>
                    <IconArrowUp class="w-4 h-4 rotate-90" />
                </a>
            </footer>
        </div>
    </dialog>
{/if}

<style>
    .cv-handle,
    .cv-modal {
        --cv-panel-width: min(38rem, 100vw);
    }

    .cv-handle {
        position: fixed;
        inset: 0 auto 0 100vw;
        z-index: 52;
        width: var(--cv-panel-width);
        transform: translateX(calc(-100% * var(--cv-reveal)));
        pointer-events: none;
    }

    .cv-handle.is-previewing {
        pointer-events: auto;
    }

    .cv-tab {
        position: absolute;
        right: 100%;
        top: 43%;
        display: flex;
        width: max-content;
    }

    .cv-tab.is-retracted {
        transform: translateX(100%);
    }

    .cv-trigger {
        padding-inline: 1.0625rem;
        border-start-end-radius: 0;
        border-end-end-radius: 0;
        font-size: 0.875rem;
        letter-spacing: 0.02em;
        text-transform: uppercase;
        pointer-events: auto;
    }

    .cv-handle.is-previewing .cv-trigger {
        background-color: var(--button-hover);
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
        overflow: clip;
        background: transparent;
    }

    .cv-modal::backdrop {
        background: transparent;
    }

    .cv-modal.is-preview {
        display: block;
        width: 100vw;
        z-index: 51;
        pointer-events: none;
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
        display: grid;
        grid-template-rows: auto minmax(0, 1fr) auto;
        width: var(--cv-panel-width);
        transform: translateX(var(--cv-offset));
        background: var(--color-paper);
        color: var(--color-ink);
        box-shadow: -1px 0 var(--color-rule);
    }

    .cv-header {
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

    .cv-summary {
        padding: 2rem var(--cv-gutter);
        overflow-y: auto;
        overscroll-behavior: contain;
    }

    .cv-summary:focus-visible {
        outline-offset: -4px;
    }

    .cv-footer {
        display: flex;
        justify-content: center;
        padding: 0.5rem var(--cv-gutter) calc(0.5rem + env(safe-area-inset-bottom));
        border-top: 1px solid #e2e8f0;
    }

    .cv-footer-link {
        display: inline-flex;
        align-items: center;
        gap: 0.5rem;
        min-height: 2.75rem;
        color: var(--color-heading);
    }

    .cv-footer-link span {
        text-decoration: underline;
        text-underline-offset: 0.22em;
    }

    .cv-summary-name {
        font-size: clamp(1.75rem, 5vw, 2.25rem);
        font-weight: 700;
        line-height: 1.1;
    }

    .cv-summary-role {
        margin-top: 0.5rem;
        font-size: 1.125rem;
    }

    .cv-summary-meta {
        color: var(--color-heading);
        font-size: 0.9375rem;
    }

    .cv-summary-section {
        margin-top: 1.125rem;
    }

    .cv-highlights {
        margin-top: 0.375rem;
        padding-inline-start: 1.25rem;
        list-style: square;
    }

    .cv-summary-section h4 {
        padding-bottom: 0.1875rem;
        margin-bottom: 0.375rem;
        border-bottom: 1px solid var(--color-rule);
        color: var(--color-heading);
        font-size: 1.0625rem;
        font-weight: 700;
    }

    .cv-summary-section li + li {
        margin-top: 0.1875rem;
    }

    .cv-summary-entries .cv-summary-meta {
        display: block;
    }

    .cv-summary-entries li + li {
        margin-top: 0.375rem;
    }

    @media (prefers-reduced-motion: no-preference) {
        .cv-tab {
            transition: transform 120ms ease-in-out, opacity 180ms ease-in-out;
        }

        @starting-style {
            .cv-tab {
                opacity: 0;
            }
        }
    }

    @media (width < 768px) {
        .cv-handle {
            position: static;
            z-index: auto;
            width: auto;
            transform: none;
        }

        .cv-tab {
            position: static;
            width: auto;
        }

        .cv-tab.is-retracted {
            transform: none;
        }

        .cv-trigger {
            --button-background: var(--color-paper);
            --button-border: var(--color-rule);
            --button-color: var(--color-heading);
            --button-hover: #f1f5f9;
            --button-active: #e2e8f0;
            padding-inline: 0.875rem;
            border-radius: 0.1875rem;
            font-size: 0.9375rem;
            letter-spacing: normal;
            text-transform: none;
        }

        .cv-shade {
            background: #10141866;
        }

        .cv-drawer {
            --cv-gutter: 1.3125rem;
            inset: auto 0 0;
            width: 100%;
            height: min(86dvh, 43rem);
            overflow: hidden;
            transform: translateY(var(--cv-offset));
            border-radius: 1rem 1rem 0 0;
            box-shadow: 0 -0.5rem 2rem #10141826;
        }

        .cv-header {
            min-height: 3.75rem;
            padding-block: 0.375rem;
        }

        .cv-header h2 {
            font-size: 1.125rem;
        }

        .cv-header button {
            --button-border: transparent;
            --button-background: #f1f5f9;
            --button-hover: #e2e8f0;
        }

        .cv-summary {
            padding-block: 1.25rem 1.5rem;
        }

        .cv-footer {
            padding-block: 0.75rem max(0.75rem, env(safe-area-inset-bottom));
        }

        .cv-footer-link {
            justify-content: space-between;
            width: 100%;
            padding: 0.625rem 0.875rem;
            border-radius: 0.1875rem;
            background: var(--color-heading);
            color: var(--color-paper);
            font-weight: 700;
        }

        .cv-footer-link:hover {
            background: #334155;
        }

        .cv-footer-link span {
            text-decoration: none;
        }
    }
</style>
