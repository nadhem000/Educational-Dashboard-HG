GEOGRAPHY TOOLCHAIN (contract geo-v1)

  prompt geography.txt  ->  Geo Lesson Format Editor.html  ->  Geo Lesson Generator.html  ->  lesson .html
                                                                                      lesson .html -> geography-lesson-scanner.html (-> bulk text -> Editor)

Files
 1. prompt geography.txt            AI prompt (geography only)
 2. Geo Lesson Format Editor.html   QA / validation of the AI output
 3. Geo Lesson Generator.html       builds the lesson page from the bulk text (Bulk Import) -- stores its draft under its own
                                    localStorage key (lfe-geo-gen-state), so it never overwrites the history generator's draft
 4. geography-lesson-scanner.html   reads finished lesson pages, checks them, rebuilds the bulk text
 5. hgh-geo-additions.css           APPEND to hgh-lessons.css on the site (key-concept, key-figures-box, lesson-table).
                                    The generated lessons do not embed CSS (the scanner flags extra <style> selectors),
                                    so without this file concepts, figure boxes and tables are unstyled on the site.

Syntax (AR block; EN/FR are plain lines)
 ::figures ID    title line (+KEY), then "- value+unit: indicator year | KEY" items, ::end   -> <div class="key-figures-box">
 ::table ID      caption (+KEY), "^ a ¦ b ¦ c | KEY" header, "~ a ¦ b ¦ c | KEY" rows, ::end  -> <table class="lesson-table">
                 cells separated by ¦; each cell gets data-i18n = ROWKEY+C1, C2 ...
 Definitions     PERSONS, LOCATIONS, YEARS, CONCEPTS, ORGANIZATIONS, TREATIES, OTHERS (no EVENTS)
 Keyword classes key-person key-location key-year key-concept key-organization key-treaty key-other
 File names      HGH_<yearKey>[_section]_geo_lessons_mod<N>_lesson<N>.html ; gallery under .../lessons/geography/...

Generator changes: new categories + CONCEPTS labels (AR/EN/FR), ::figures / ::table rendering with translations,
 geography gallery heading ("خرائط ومعطيات مصورة"), validation (same block rules as the Editor), bulk import warns about
 unknown categories such as [EVENTS].
Scanner changes: converts key-figures-box and tables back to ::figures / ::table, new categories, new rules (TABLE_*,
 FIGURE_*, DEF_UNKNOWN_CATEGORY, ARABIC_INDIC_DIGITS, GEO_SUBJECT_MISMATCH, GALLERY_NAME_FORMAT), geography-only file-name
 and gallery patterns, key-figures-box / lesson-table known to the class check, inline-style hint for old figure boxes.
