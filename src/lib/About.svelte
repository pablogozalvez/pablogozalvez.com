<script>
    import { getI18n } from "./i18n";
    import { localizePath } from "./locales";
    import { CV_PDF_FILENAME, CV_PDF_URL } from "./site";

    const { t, locale } = getI18n();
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
            <a class="button button-primary" href={localizePath("/cv#cv-experience-title", $locale)}>{$t("about.viewExperience")}</a>
            <a class="button" href={CV_PDF_URL} download={CV_PDF_FILENAME}>{$t("cv.download")}</a>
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
</style>
