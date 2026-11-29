<script>
    import { fade, scale } from "svelte/transition";
    import { cubicOut } from "svelte/easing";
    import { getI18n } from "./i18n";
    import { modal } from "./modal";
    import { IconClose, IconDownload, IconSpinner, IconZoomIn, IconZoomOut } from "./icons";

    const { t } = getI18n();

    export let showPdfModal = false;
    export let pdfUrl = "";
    export let title = "PDF";
    export let downloadName = "document.pdf";

    let zoomLevel = 100;
    const ZOOM_MIN = 50;
    const ZOOM_MAX = 300;
    const ZOOM_STEP = 25;

    let isLoading = true;
    let viewerUnavailable = false;
    let loadTimer;

    $: pdfSrc = `${pdfUrl}#toolbar=0&navpanes=0&zoom=${zoomLevel}`;

    function zoomIn() {
        zoomLevel = Math.min(ZOOM_MAX, zoomLevel + ZOOM_STEP);
        isLoading = true;
    }
    function zoomOut() {
        zoomLevel = Math.max(ZOOM_MIN, zoomLevel - ZOOM_STEP);
        isLoading = true;
    }
    function zoomReset() {
        if (zoomLevel !== 100) {
            zoomLevel = 100;
            isLoading = true;
        }
    }

    $: if (!showPdfModal) {
        zoomLevel = 100;
    } else {
        isLoading = true;
    }

    function prepareFrame() {
        isLoading = true;
        viewerUnavailable = false;
        loadTimer = setTimeout(() => {
            isLoading = false;
            viewerUnavailable = true;
        }, 10000);
        return { destroy: () => clearTimeout(loadTimer) };
    }

    function handleIframeLoad() {
        clearTimeout(loadTimer);
        isLoading = false;
        viewerUnavailable = false;
    }

    function closeOnBackdrop(event) {
        if (event.target !== event.currentTarget) return;
        const rect = event.currentTarget.getBoundingClientRect();
        if (event.clientX < rect.left || event.clientX > rect.right || event.clientY < rect.top || event.clientY > rect.bottom) {
            showPdfModal = false;
        }
    }
</script>

{#if showPdfModal}
    <dialog
        use:modal
        class="pdf-dialog"
        in:fade={{ duration: 200 }}
        out:fade={{ duration: 120 }}
        on:click={closeOnBackdrop}
        on:cancel|preventDefault={() => (showPdfModal = false)}
        aria-labelledby="pdf-title"
    >
        <div
            class="flex h-full min-h-0 flex-col"
            in:scale={{ start: 0.95, duration: 200, easing: cubicOut }}
        >
            <div class="pdf-header">
                <h2 id="pdf-title" data-modal-title tabindex="-1">{title}</h2>

                <div class="pdf-toolbar">
                    <button
                        type="button"
                        on:click={zoomOut}
                        disabled={zoomLevel <= ZOOM_MIN}
                        title={$t("pdf.zoomOut")}
                        aria-label={$t("pdf.zoomOut")}
                    >
                        <IconZoomOut class="w-4 h-4" />
                    </button>

                    <button
                        type="button"
                        on:click={zoomReset}
                        class="pdf-zoom"
                        title={$t("pdf.resetZoom")}
                        aria-label={$t("pdf.resetZoom")}
                    >
                        {zoomLevel}%
                    </button>

                    <button
                        type="button"
                        on:click={zoomIn}
                        disabled={zoomLevel >= ZOOM_MAX}
                        title={$t("pdf.zoomIn")}
                        aria-label={$t("pdf.zoomIn")}
                    >
                        <IconZoomIn class="w-4 h-4" />
                    </button>

                    <a
                        href={pdfUrl}
                        download={downloadName}
                        title={$t("pdf.download")}
                        aria-label={$t("pdf.download")}
                    >
                        <IconDownload class="w-5 h-5" />
                    </a>
                    <button
                        type="button"
                        on:click={() => (showPdfModal = false)}
                        title={$t("pdf.close")}
                        aria-label={$t("pdf.close")}
                    >
                        <IconClose class="w-5 h-5" />
                    </button>
                </div>
            </div>
            <a href={pdfUrl} target="_blank" rel="noopener noreferrer" class="pdf-direct">{$t("pdf.openDirectly")}</a>
            <div class="pdf-document" aria-busy={isLoading}>
                {#if isLoading}
                    <div class="absolute inset-0 z-30 flex flex-col items-center justify-center gap-3 bg-inherit">
                        <IconSpinner class="w-10 h-10" />
                        <span role="status">{$t("pdf.loading")}</span>
                    </div>
                {/if}

                {#if viewerUnavailable}
                    <p role="status" class="pdf-notice">{$t("pdf.unavailable")}</p>
                {/if}
                <div
                    class="w-full h-full relative z-20 transition-opacity duration-500"
                    class:opacity-0={isLoading}
                    class:opacity-100={!isLoading}
                >
                    {#key pdfSrc}
                        <iframe
                            use:prepareFrame
                            src={pdfSrc}
                            class="absolute inset-0 w-full h-full border-0"
                            title={$t("pdf.viewer") + ": " + title}
                            on:load={handleIframeLoad}
                        ></iframe>
                    {/key}
                </div>
            </div>
        </div>
    </dialog>
{/if}

<style>
    .pdf-dialog {
        --pdf-gutter: clamp(0.75rem, 4vw, 1.5rem);
        width: calc(100% - 2rem);
        max-width: 1152px;
        height: calc(100dvh - 2rem);
        max-height: calc(100dvh - 2rem);
        margin: auto;
        padding: 0;
        border: 1px solid var(--color-rule);
        background: var(--color-paper);
        color: var(--color-ink);
        overflow: hidden;
    }

    .pdf-dialog::backdrop {
        background: #1f29373b;
    }

    .pdf-header {
        display: flex;
        flex-wrap: wrap;
        align-items: center;
        justify-content: space-between;
        gap: 0.5rem 1rem;
        padding: 0.625rem var(--pdf-gutter);
        border-bottom: 1px solid var(--color-rule);
        color: var(--color-heading);
    }

    .pdf-header h2 {
        font-size: 1.375rem;
        font-weight: 700;
        line-height: 1.2;
        overflow-wrap: anywhere;
    }

    .pdf-header h2:focus {
        outline: none !important;
    }

    .pdf-toolbar {
        display: flex;
        flex-wrap: wrap;
        gap: 0.25rem;
    }

    .pdf-toolbar button,
    .pdf-toolbar a {
        display: inline-flex;
        align-items: center;
        justify-content: center;
        min-width: 2.75rem;
        min-height: 2.75rem;
        border: 1px solid var(--color-rule);
        color: var(--color-heading);
    }

    .pdf-toolbar button:not(:disabled):hover,
    .pdf-toolbar a:hover {
        border-color: var(--color-heading);
        background: var(--color-heading);
        color: var(--color-paper);
    }

    .pdf-toolbar button:disabled {
        opacity: 0.4;
    }

    .pdf-toolbar .pdf-zoom {
        min-width: 3.25rem;
        font-family: var(--font-mono);
        font-size: 0.8125rem;
    }

    .pdf-direct {
        align-self: flex-start;
        margin: 0.5rem var(--pdf-gutter);
        color: var(--color-heading);
        font-size: 0.9375rem;
        text-decoration: underline;
        text-underline-offset: 0.22em;
    }

    .pdf-dialog :is(button, a):focus-visible {
        outline-color: var(--color-heading) !important;
    }

    .pdf-document {
        position: relative;
        flex: 1;
        min-height: 0;
        overflow: hidden;
        border-top: 1px solid var(--color-rule);
        background: #f8fafc;
    }

    .pdf-notice {
        position: absolute;
        z-index: 30;
        inset: 1rem 1rem auto;
        padding: 0.75rem;
        border: 1px solid var(--color-rule);
        background: var(--color-paper);
    }
</style>
