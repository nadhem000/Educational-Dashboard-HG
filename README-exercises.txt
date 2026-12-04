EXERCISES UPDATE v2  (Tunisian history & geography site)
NOT TESTED IN A BROWSER (no JavaScript engine available): open sample-exercises.html first, in LTR (EN/FR) and RTL (AR), light and dark, and print "with answers".

FILES
 1. hgh-exercises-core.js        REPLACES the site file (same function names).
 2. hgh-exercices-additions.css  NEW. Load right after hgh-exercices.css. Add it to the sw.js precache list and bump the cache version.
 3. sample-exercises.html        old types 1-6 untouched + exercises 7-10 (new types).

v2 CHANGES
 - SCALE: every graphic can show a scale line (config.scaleKey / config.scale): circular + semi-circular ("radius = 3 cm; 1 % = 3.6 deg"),
   line graph ("x: 1 cm = 10 years; y: 1 cm = 100 thousand"). The timeline draws a scale bar ("Scale : bar = 10 years", automatic; config.scale:false hides it).
 - CIRCULAR DIAGRAM: the question table holds raw numbers; the student finds the percentage (value / total x 100), then the angle (percentage x 3.6).
   The answer shows the calculation table (value -> % -> angle, totals 100 % / 360 deg), the formula line, then the diagram (legend also shows the angle).
   Options: calc:true, calcLabels:{item,value,percent,degrees,total} (i18n keys), formulaKey.
 - SEMI-CIRCULAR DIAGRAM: a circle cut in half (180 deg, 1 % = 1.8 deg). The ring (donut) is only for the full circle and is ignored for mode:'half'.
 - PRESENT A DOCUMENT: new "General paragraph" row built from a model sentence where each [] is replaced, in order, by type, title, source, subject:
     AR  وثيقة في شكل [] تحت عنوان [] وأُخذت من [] وتتحدث عن []     (I corrected "شك" to "شكل")
     EN  This is a document in the form of [] entitled [], taken from [] and dealing with [].
     FR  Il s'agit d'un document sous forme de [], intitulé [], dont la source est [] et qui traite de [].
   HTML: the 4 field elements carry data-type12-field="type|title|source|subject"; the paragraph is
   <p class="hgh-exercices-type12-presentDocument-paragraph" data-type12-template="ex10_intro_tpl"></p> (no data-i18n on it).
   Rebuilt on load and on every language change; the 4 values must read naturally after the words around them
   (EN "a historical text (...)", "a speech by ..."). Placeholders may be written [], [...] or [...].
   Then the Problematic row: in points, then in one paragraph (unchanged).

v1 FEATURES (unchanged)
 - Timeline rewritten as SVG (no overlapping cards, year ticks, RTL, theme, redraw on language change); legacy <canvas> replaced automatically.
 - Type 10 circular / semi-circular:  hghExercicesType10ToggleAnswer(this,'ex7answer','ex7diagram',ex7DiagramOptions)
     config { mode:'full'|'half', donut, calc, calcLabels, formulaKey, titleKey, data:[{value,labelKey|label}], showAs:'percent'|'value', unit|unitKey, scaleKey, sourceKey }
 - Type 11 line graph:  hghExercicesType11ToggleAnswer(this,'ex9answer','ex9graph',ex9GraphOptions)
     config { titleKey, xLabelKey, yLabelKey, unit|unitKey, xValues, xMode, series:[{labelKey|label, values}], yMin,yMax,yStep, showValues, area, scaleKey, sourceKey }
 - Print registry (window.__hghExerciseGraphicConfigs): { type:'pie'|'line'|'timeline'|'chart', containerId, config|timelineConfig|chartOptions }
 - Answer container ids must still end with "answer". Sample data (budget, votes, two towns) is invented.

v3: CONTAINER FIT FIX
 - After a graphic is drawn, the code measures its content and enlarges the SVG frame (viewBox) so no text, label or card is cut at the edges (EN/FR/AR, long titles).
 - Frames no longer use overflow:hidden: on very narrow screens the graphic scrolls sideways (readable minimum width) instead of being cut; in print it fits the page.
 - Images, tables and text inside answer boxes are limited to the box width (max-width:100%, long words wrap).

v4: BASIC-LEVEL EXERCISES + DIAGRAM REVIEW
 - FILL IN THE BLANKS (type 7) and MATCH COLUMNS (type 8): both existed in the core file but were not shown in the sample and had no shuffle. Now:
   * the word bank (type 7), BOTH columns (type 8) and the options of multiple choice (type 9) are shuffled at every page load / refresh;
     the shuffle never returns the original order and avoids a layout where most pairs face each other. Opt out: data-shuffle="false" on the exercise section.
   * type 7: tap word then blank, or blank then word; tap a filled blank to remove the word; placed words follow a language switch; extra chips act as distractors.
   * type 8: linked pairs get the same number + colour; tapping a linked item now un-links BOTH items (before, the partner stayed linked).
   * Sample exercises 11 (fill blanks: Carthage) and 12 (match columns) with EN/FR/AR. Keys (data-key, data-correct, data-match) are language independent.
   * "Show Answer" check is unchanged (pupil's correct choices green, wrong red); the answer box shows the solution.
 - DIAGRAM REVIEW - found and fixed:
   * pie labels inside only if the slice is wide enough for the text (about 31 degrees, was 22); narrower slices get an outside label;
   * neighbouring outside labels no longer overlap (pushed apart, elbow leader);
   * with calc:true the slice shows percentage AND angle;
   * long titles wrap on several lines (pie and line graph);
   * line graph axis numbers with steps such as 0.25 / 2.5 were rounded wrongly (0.3): decimals now follow the step;
   * timeline layout re-checked by simulation (LTR and RTL): no card overlap on the sample data.
