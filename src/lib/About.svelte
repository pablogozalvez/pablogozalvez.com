<script>
    import { getI18n } from "./i18n";
    import { CV_PDF_FILENAME, CV_PDF_URL } from "./site";

    export let onOpenCv;

    const { t } = getI18n();
</script>

<section id="about" class="portfolio-about" aria-labelledby="about-title">
    <div class="page-width">
        <h2 id="about-title">{$t("about.title")}</h2>

        <div class="about-copy">
            <p>{$t("about.p1")}</p>
            <p>{$t("about.p2")}</p>
            <p>{$t("about.trackRecord")}</p>
        </div>

        <div class="about-actions">
            <button type="button" aria-haspopup="dialog" on:click={onOpenCv}>{$t("cv.title")}</button>
            <a href={CV_PDF_URL} download={CV_PDF_FILENAME}>{$t("cv.download")}</a>
        </div>
    </div>
</section>

<style>
    .portfolio-about {
        background: var(--color-paper);
        color: var(--color-ink);
    }

    h2 {
        padding-bottom: 0.375rem;
        margin-bottom: 1.125rem;
        border-bottom: 1px solid var(--color-rule);
        color: var(--color-heading);
        font-size: clamp(1.5rem, 2vw, 1.6875rem);
        font-weight: 700;
        line-height: 1.2;
    }

    .about-copy {
        max-width: 70ch;
        line-height: 1.5;
    }

    .about-copy p + p {
        margin-top: 0.75rem;
    }

    .about-actions {
        display: flex;
        flex-wrap: wrap;
        gap: 0.625rem;
        margin-top: 1.25rem;
    }

    .about-actions button,
    .about-actions a {
        display: inline-flex;
        align-items: center;
        min-height: 2.75rem;
        padding-inline: 0.875rem;
        border: 1px solid var(--color-heading);
        color: var(--color-heading);
        font-weight: 700;
    }

    .about-actions button,
    .about-actions a:hover {
        background: var(--color-heading);
        color: var(--color-paper);
    }

    .about-actions button:hover {
        background: var(--color-ink);
    }
</style>
