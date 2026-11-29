<script>
    import { onMount, tick } from "svelte";
    import { getI18n, localizePath } from "./i18n";
    import { modal } from "./modal";
    import {
        getSuggestedLocale,
        getLanguageSuggestionCopy,
        LANGUAGE_SUGGESTION_SESSION_KEY,
    } from "./language-suggestion";
    import { IconClose } from "./icons";

    export let currentPath;

    const { locale } = getI18n();
    let dialog;
    let suggestedLocale = null;
    let closing = false;
    let closeTimer;
    let mounted = false;

    onMount(() => {
        mounted = true;
        let dismissed = false;
        try {
            dismissed = Boolean(
                sessionStorage.getItem(LANGUAGE_SUGGESTION_SESSION_KEY),
            );
        } catch {
            // Sin almacenamiento, el layout conserva la decisión durante esta visita.
        }
        if (!dismissed) {
            suggestedLocale = getSuggestedLocale(
                navigator.languages?.length
                    ? navigator.languages
                    : [navigator.language],
                $locale,
            );
        }
        return () => {
            mounted = false;
            window.clearTimeout(closeTimer);
        };
    });

    function rememberDecision() {
        try {
            sessionStorage.setItem(LANGUAGE_SUGGESTION_SESSION_KEY, "1");
        } catch {
            // Cerrar y aceptar siguen disponibles si el navegador bloquea storage.
        }
    }

    function dismiss(destination = null) {
        if (closing || !suggestedLocale) return;
        closing = true;
        rememberDecision();
        const finish = async () => {
            suggestedLocale = null;
            // Restaurar foco y scroll antes de empezar la navegación de idioma.
            await tick();
            // Cargar el HTML del idioma elegido en lugar de reutilizar la página actual.
            if (mounted && destination) window.location.assign(destination);
        };
        if (window.matchMedia("(prefers-reduced-motion: reduce)").matches)
            finish();
        else closeTimer = window.setTimeout(finish, 140);
    }

    function handleAccept(event) {
        if (
            event.button !== 0 ||
            event.metaKey ||
            event.ctrlKey ||
            event.shiftKey ||
            event.altKey
        ) {
            rememberDecision();
            return;
        }
        event.preventDefault();
        dismiss(event.currentTarget.href);
    }

    function handleBackdropClick(event) {
        if (event.target !== dialog) return;
        const bounds = dialog.getBoundingClientRect();
        if (
            event.clientX < bounds.left ||
            event.clientX > bounds.right ||
            event.clientY < bounds.top ||
            event.clientY > bounds.bottom
        )
            dismiss();
    }
</script>

{#if suggestedLocale}
    {@const copy = getLanguageSuggestionCopy(suggestedLocale)}
    <dialog
        bind:this={dialog}
        use:modal
        on:cancel|preventDefault={() => dismiss()}
        on:click={handleBackdropClick}
        lang={suggestedLocale}
        aria-labelledby="language-suggestion-title"
        aria-describedby="language-suggestion-description"
        class="language-suggestion"
        class:is-closing={closing}
    >
        <div class="sheet-content">
            <div class="sheet-header">
                <h2 id="language-suggestion-title" data-modal-title tabindex="-1">
                    {copy.title}
                </h2>
                <button
                    type="button"
                    on:click={() => dismiss()}
                    aria-label={copy.close}
                    class="sheet-close"
                >
                    <IconClose class="w-5 h-5" />
                </button>
            </div>
            <p id="language-suggestion-description" class="sheet-description">
                {copy.description}
            </p>
            <div class="sheet-actions">
                <button type="button" on:click={() => dismiss()}>{copy.cancel}</button>
                <a
                    href={localizePath(currentPath, suggestedLocale)}
                    hreflang={suggestedLocale}
                    on:click={handleAccept}
                >
                    <img
                        src={suggestedLocale === "en"
                            ? "/img/icons/us.png"
                            : "/img/icons/es.png"}
                        alt=""
                        width="20"
                        height="20"
                        class="h-5 w-5 shrink-0 object-contain"
                    />
                    <span>{copy.accept}</span>
                </a>
            </div>
        </div>
    </dialog>
{/if}

<style>
    .language-suggestion {
        position: fixed;
        inset: auto 0 0;
        margin: 0 auto;
        width: min(40rem, calc(100% - 1rem));
        max-width: none;
        max-height: calc(100dvh - 2rem);
        overflow-y: auto;
        overflow-wrap: anywhere;
        padding: 0;
        color: var(--color-ink);
        background: var(--color-paper);
        border: 1px solid var(--color-rule);
        border-bottom: 0;
    }

    .language-suggestion::backdrop {
        background: #1f29373b;
    }

    .sheet-content {
        padding: 1rem clamp(1rem, 4vw, 1.5rem) max(1.25rem, env(safe-area-inset-bottom));
    }

    .sheet-header {
        display: flex;
        align-items: center;
        justify-content: space-between;
        gap: 0.75rem;
        padding-bottom: 0.625rem;
        border-bottom: 1px solid var(--color-rule);
        color: var(--color-heading);
    }

    .sheet-header h2 {
        font-size: 1.375rem;
        font-weight: 700;
        line-height: 1.2;
    }

    #language-suggestion-title:focus {
        outline: none !important;
    }

    .sheet-description {
        margin-top: 0.875rem;
        line-height: 1.5;
    }

    .sheet-actions {
        display: flex;
        flex-wrap: wrap;
        justify-content: flex-end;
        gap: 0.625rem;
        margin-top: 1.125rem;
    }

    .sheet-close,
    .sheet-actions button,
    .sheet-actions a {
        display: inline-flex;
        align-items: center;
        justify-content: center;
        min-height: 2.75rem;
        border: 1px solid var(--color-rule);
        color: var(--color-heading);
    }

    .sheet-close {
        width: 2.75rem;
        flex-shrink: 0;
    }

    .sheet-actions button,
    .sheet-actions a {
        gap: 0.5rem;
        padding-inline: 0.875rem;
        border-color: var(--color-heading);
        font-weight: 700;
    }

    .sheet-close:hover,
    .sheet-actions button:hover,
    .sheet-actions a {
        border-color: var(--color-heading);
        background: var(--color-heading);
        color: var(--color-paper);
    }

    .sheet-actions a:hover {
        background: var(--color-ink);
    }

    .language-suggestion :is(button, a):focus-visible {
        outline-color: var(--color-heading) !important;
    }

    @media (prefers-reduced-motion: no-preference) {
        .language-suggestion[open] {
            animation: sheet-enter 220ms ease-out;
        }
        .language-suggestion[open].is-closing {
            animation: sheet-exit 140ms ease-in forwards;
        }
        .language-suggestion.is-closing::backdrop {
            animation: backdrop-exit 140ms ease-in forwards;
        }
    }
    @keyframes sheet-enter {
        from {
            transform: translateY(100%);
        }
        to {
            transform: translateY(0);
        }
    }
    @keyframes sheet-exit {
        to {
            transform: translateY(100%);
            opacity: 0;
        }
    }
    @keyframes backdrop-exit {
        to {
            background-color: transparent;
        }
    }
</style>
