# Repères dans le code

Le code publié (HTML, CSS, JS, SVG) n'a pas de commentaires : tout ce qui est
servi se lit dans le code source (règle du 5 décembre 2026, voir
`~/Developer/CLAUDE.md`). Les explications qui étaient en commentaires sont
ici, par fichier ; chacune est rattachée à la ligne de code qu'elle précédait
(entre accents graves). Les fichiers communs sont expliqués dans
`outils/communs/CODE.md`.

## `assets/icon.svg`

- `<rect width="64" height="64" rx="14" fill="#0f6b72"/>` : Aide aux locataires : une maison qui contient une lettre (sarcelle du site, #0f6b72)

## `css/chargement-scanner.css`

- `.ch-scanner .ch-scene { border-radius: 24px; }` : Scène d’attente « lecture du bail » (base : css/chargement.css, modèle outils/communs/) La photo du bail est balayée par un faisceau de scanner ; les lignes lues se surlignent une à une (vraie progression de Tesseract, --ch-p) et une loupe suit le faisceau.
- `.l-ligne::after {` : surlignée quand elle est lue
- `.ch-scanner { --ch-rgb: 15, 107, 114; --ch-clair: #7cc7cc; }` : Couleur du formulaire (sarcelle) ; la carte d encadré

## `css/formulaire.css`

- `@font-face {` : Style C « plus coloré », avec la mise en page « formulaire informatif », adopté en novembre 2026 à la demande d information teintée à gauche, une question à la fois. Options sur fond gris clair qui deviennent vertes une fois choisies. Toujours sobre : aucun dégradé, coins de 4 à 10 px. Seule exception aux coins sobres : la pastille flottante de la voix.
- `font-family: 'Great Vibes';` : signature électronique (SIL OFL, fonts/OFL-GreatVibes.txt)
- `--navy: #0c2f3a;           /* titres */` : Palette sarcelle (novembre 2026).
- `--action: #0f6b72;` : boutons d information du générateur
- `--selected: #1a9455;` : option choisie (vert de marque)
- `--req: #b42318;` : astérisque des champs obligatoires
- `--primary: #0f6b72;` : Le bleu hérité du style C (liens, numéros, focus) passe aussi au sarcelle
- `:root:where([data-theme="dark"]) {` : Thème sombre forcé (futur bouton de thème : <html data-theme= >), mêmes règles que ci-dessus.
- `#view-wizard { padding-top: 32px; }` : Barre du haut en bleu pâle, comme la colonne d information + question
- `.choice-list { display: flex !important; flex-direction: column; gap: ` : Options : une par ligne, fond gris clair, verte une fois choisie
- `.esign-choice { margin-top: 26px; padding-top: 20px; border-top: 1px s` : Un champ placé sous une liste d ancienne case à cocher ; les boutons « Écouter » de chaque question restent ceux de js/speech.js. Le bouton « Écouter ce que j Great Vibes étape 13
- `.letter-view { display: flex; flex-wrap: wrap; align-items: center; ga` : Sous la lettre : les boutons d interface
- `.send-section { margin-top: 30px; padding-top: 26px; border-top: 1px s` : Étape 15 : Bravo, puis deux sections « Par courriel » et « Par la poste »
- `#stage-letter[hidden] { display: block !important; }` : Fenêtre d abord, l étape 15 : on imprime la lettre de l écran
- `.cta-card.cta-primary {` : Touches du style « verre » de gabfortin (style B, compteurvelo.com), novembre 2026. Même principe que l ombre du verre
- `.voice-pill {` : Repères en pilules (les boutons restent carrés)
- `.voice-pill {` : « Lecture et dictée » : bouton rond, à mi-hauteur de l écran).
- `.site-header { z-index: 30; }` : Sous 1280 px, il n empilement : garder la barre et le bouton de voix au-dessus
- `.terms-dialog, .map-dialog { background: var(--surface-solid); }` : Fenêtres modales opaques : le texte à lire et à accepter ne doit pas laisser voir la page dessous
- `@media print {` : Mouvement réduit / impression : rien d impression, fond blanc
- `[data-icon="camera"] { --icon: url("data:image/svg+xml,%3Csvg xmlns='h` : Lecteur de bail (étapes 4 et 6, js/scan.js)
- `.scan-summary {` : Replié par défaut : une seule ligne cliquable (icône + « Gagnez du temps… »)
- `:where(:root[data-theme="light"]) .scan-status.ok { color: #12733f; }` : Thème clair forcé (futur bouton de thème : <html data-theme= >), mêmes règles que ci-dessus.
- `.scan-lang { display: flex; flex-wrap: wrap; align-items: center; gap:` : Champ rempli à partir du bail : teinte verte jusqu étape 3
- `:root {` : Couleurs du bouton « i » (bloc commun ci-dessous). Ici, le bouton ouvre la page « À propos et avis légal » (data-goto= ) : la modale du bloc ne sert pas, mais le bloc reste identique à celui des autres sites.
- `.header-inner .gf-info-btn { margin-inline-start: auto; margin-inline-` : Le « i » se colle au sélecteur de langue (propriétés logiques : arabe et ourdou en RTL).
- `.cta-card,` : Sobriété (novembre 2026) : retirer ce qui fait « site généré ». Cartes sans icône, sans flèche ni ombre, coins presque droits ; accueil et pied de page alignés à gauche, comme un guide.

## `css/raffinements.css`

- `@font-face {` : Raffinements du style « institutionnel » (adoptés en novembre 2026). Chargé APRÈS style.css ; référence du style C dans ~/Developer/DESIGN-PAGES.md.1. Polices hébergées localement (aucune requête externe) : Source Serif 4 pour le texte, les titres et les questions, Schibsted Grotesk pour les intertitres et les cartes. 2. Touche « sceau » : filet sous les titres, numéros d ombre au repos, survol sobre, liens discrets, bloc « Sources ».
- `@font-face {` : 1. Source Serif 4 (SIL OFL, fonts/OFL-SourceSerif.txt) pour le texte courant
- `@font-face {` : Schibsted Grotesk (SIL OFL, fonts/OFL-SchibstedGrotesk.txt) pour les intertitres, cartes et repères
- `--font-head: 'Schibsted Grotesk', system-ui, -apple-system, 'Segoe UI'` : Les écritures non latines (arabe, ourdou, pendjabi) retombent sur les polices du système.
- `h1, legend { font-family: var(--font-body); font-weight: 600; }` : Titres de page et questions du formulaire dans la police du texte
- `.view h1::after {` : 2. Touche « sceau » en laiton
- `:where(:root[data-theme="light"]) .wizard-step-label { color: #12733f;` : Thème clair forcé (futur bouton de thème : <html data-theme= >), mêmes règles que ci-dessus.
- `.choice-card:has(input:checked) {` : vert foncé : >= 4.5:1 sur --bg
- `.choice-card:has(input:checked) {` : Choix sélectionné : fond clair conservé, bordure marine de 2 px, icône pleine
- `.definition::before { inset-block: 0; width: 4px; }` : Définitions : trait laiton collé au bord, sur toute la hauteur
- `.view h1[tabindex="-1"]:focus { outline: none; }` : Focus du titre après changement de page : souligné laiton plutôt qu'un cadre
- `.btn {` : 6. Harmonisation avec le style A (novembre 2026)
- `.btn {` : Boutons : couleurs du style A (noir, ou contour), forme rectangulaire du style C
- `.step:hover,` : Survol sobre : la bordure fonce, sans déplacement ; ombre seulement au survol
- `.view p a,` : Liens dans le texte : soulignement gris pâle décalé de 3 px, qui fonce au survol
- `.source-note {` : Bloc « Sources » en fin de page (.source-note du style A)

## `css/style.css`

- `:root {` : Aide aux locataires — styles Flat, sober surfaces (no gradients, no frosted glass): a navy/brass palette closer to a law office than a tech product. Colours are tokens on :root, redefined for dark mode. --glass* names are kept from an earlier, translucent version of this stylesheet but now just mean . Icons are CSS masks (see at the end), so they survive the i18n code replacing element text.
- `--bg: #f7f7f5;` : Couleurs et fond du style A (website/css/site.css), adoptés en novembre 2026 : gris neutres, bleu nuit #1c3c6e, vert de marque #1a9455 à la place du laiton.
- `--text-soft: #5f6166;` : 5,9:1 sur --bg (WCAG 1.4.3)
- `--accent: #1a9455;` : vert de marque : filets, sceaux, liserés seulement
- `--primary-fill: #1c3c6e;` : surfaces pleines avec texte blanc : >= 4.5:1
- `--grad-1: #1c3c6e;` : filled surfaces carrying white text: keep >= 4.5:1
- `--shadow-sm: none;` : aucune ombre au repos (style A) : l apparaît qu Avenir Next Segoe UI Variable Display Segoe UI Helvetica Neue Segoe UI Helvetica Neue Noto Sans s actual rendered height.
- `.disclaimer {` : Information callout (informative tone, not a warning)
- `.choice-card::after {` : Check badge on the selected card
- `.field-grid .field > label,` : Reserve the same label height across a field-grid row, so a label that wraps to two lines doesn (e.g. vs ).

## `index.html`

- `<button type="button" class="gf-info-btn" data-goto="legal" aria-label` : Bouton « i » : ouvre la page « À propos et avis légal », déjà traduite (DESIGN-PAGES.md)
- `<section class="view" id="view-wizard">` : WIZARD VIEW : mise en page « formulaire informatif » (informations et base légale à gauche, une question à la fois à droite).
- `<div class="wz-asides">` : Informations et base légale propres à chaque étape (affichées par js/main.js)
- `<fieldset class="wizard-step active" data-step-id="informed">` : 1. Le locateur a-t-il déjà été informé ?
- `<fieldset class="wizard-step" data-step-id="problems">` : 7. Problèmes (une liste à puces : la ligne devient verte une fois cochée)
- `<div class="esign-choice">` : Signature électronique (facultative) : choisie ici pour que la page de la lettre ne montre que les boutons d'action
- `<div class="result-stage" id="stage-letter">` : Étape 14 : la lettre (lire, écouter, modifier), puis « Envoyer la lettre »
- `<div class="letter-view" id="letter-view" role="group" aria-labelledby` : Lire la lettre dans la langue de l'interface (traduction, lecture seulement)
- `<button type="button" class="btn btn-ghost" id="btn-back-step" data-ic` : Revenir à l'étape 13 (ex. cocher la signature électronique), puis aux autres
- `<div class="result-stage" id="stage-send" hidden>` : Étape 15 : Bravo, puis par courriel ou par la poste
- `<button type="button" class="voice-pill" id="voice-toggle" aria-presse` : Lecture à voix haute et dictée : pastille flottante à côté de la colonne de gauche
- `<dialog class="terms-dialog" id="terms-dialog" aria-labelledby="terms-` : À propos et avis légal : à lire et à accepter avant d'ouvrir le générateur, dans la langue du site (js/main.js)
- `<script src="js/i18n.js?v=1.6.0"></script>` : ?v= = version du site (version.txt), mis à jour à chaque commit par ~/Developer/outils/version.py.

## `js/dictation.js`

- `(function () {` : Voice dictation for the letter generator's text fields, using the browser's built-in speech
- `(function () {` : recognition (Chrome, Edge, Safari). The browser sends the audio to its vendor (Google, Microsoft
- `(function () {` : or Apple) to turn it into text, so the tenant is asked for consent before the first use.
- `(function () {` : Multiple-choice questions are not dictated: ticking a box is simpler and more reliable.
- `if (!Recognition) return;` : e.g. Firefox: only the keyboard-dictation hint is shown
- `const RECOGNITION_LANGS = {` : Interface language → recognition language (Montreal variants where they exist).
- `if (wasActive) return;` : second click on the same microphone stops the dictation
- `document.dispatchEvent(new CustomEvent('locataire:stop-speech'));` : Don't let the microphone pick up the read-aloud voice.
- `const base = multiline && field.value.trim() ? ${field.value.trim()} ` : Text fields are replaced by what is said; the description is appended to.
- `function attachMic(field) {` : Adds a microphone button next to a text field, and a status line under it.
- `e.preventDefault();` : don't focus or toggle the field the label belongs to
- `document.addEventListener('locataire:stop-dictation', stop);` : Stop when the context changes.

## `js/i18n.js`

- `const RTL_LANGS = ['ar', 'ur'];` : Translations for UI text. The generated mise-en-demeure letter is written in the language of the
- `const RTL_LANGS = ['ar', 'ur'];` : lease (French or English, see letter.js), regardless of the interface language selected here.
- `'wz.title': "Générer votre lettre de mise en demeure",` : Générateur et contenu révisés (novembre 2026)
- `'wz.title': "Generate your formal notice letter",` : Générateur et contenu révisés (novembre 2026)
- `} catch (e) {` : storage unavailable, ignore
- `} catch (e) {` : storage unavailable, ignore

## `js/letter.js`

- `const LETTER_TEXT = {` : Generates the tenant's letter: a formal "mise en demeure", or, when the landlord has not been
- `const LETTER_TEXT = {` : told about the problem yet, a first written notice ("avis") that asks for the correction.
- `const LETTER_TEXT = {` : IMPORTANT: the letter is written in the language of the lease (French or English),
- `const LETTER_TEXT = {` : regardless of the interface language the tenant used to fill in the form.
- `const LETTER_TEXT = {` : generateLetter() returns a list of lines { text, kind } so that the screen (letterToHtml),
- `const LETTER_TEXT = {` : the copied text (letterToText) and the PDF (js/pdf.js) all use the same content:
- `const LETTER_TEXT = {` : kind 'headline' big centred capitals (MISE EN DEMEURE / SOUS TOUTES RÉSERVES)
- `const LETTER_TEXT = {` : kind 'bold' bold line (subject)
- `const LETTER_TEXT = {` : kind 'sigline' signature line
- `const LETTER_TEXT = {` : kind 'esig' name added by the electronic signature, in a handwriting font
- `const LETTER_TEXT = {` : kind 'normal' everything else
- `headlines: ['FORMAL NOTICE (MISE EN DEMEURE)', 'UNDER RESERVE OF ALL R` : Not "without prejudice": in English that phrase marks settlement talks that cannot be used
- `headlines: ['FORMAL NOTICE (MISE EN DEMEURE)', 'UNDER RESERVE OF ALL R` : as evidence, the opposite of a formal notice.
- `function letterLang(data, lang) {` : Langue de la lettre : celle du bail. `lang` sert seulement à LIRE la lettre dans la
- `function letterLang(data, lang) {` : langue de l'interface (traductions de js/lettre-traductions.js) : la lettre envoyée,
- `function letterLang(data, lang) {` : téléchargée et imprimée reste dans la langue du bail.
- `function isAvisLetter(data) {` : The tenant chose "No, help me write a first letter": a notice, not a formal demand.
- `if (data.informed === 'oui') {` : 2. "I informed you…" (only when the tenant already did)
- `const harms = (data.prejudices || []).map((code) => L.prejudice[code])` : 3. Harm caused by the situation
- `add(isAvis ? L.request(isGrave, days) : L.demand(isGrave, days));` : 5. The demand (or request) and the deadline
- `function letterToText(lines) {` : Plain text (copy, email body, .txt fallback). The handwritten name is only a visual mark:
- `function letterToText(lines) {` : in plain text, the "Electronically signed: …" line below the signature line carries it.
- `function letterToHtml(lines) {` : HTML for the on-screen letter (inside a <pre>): one span per line, styled by kind.
- `if (l.kind === 'headline') return <span class="letter-${l.kind}">${te` : Block-level lines (headline) already break the line: no extra newline after them.

## `js/lettre-traductions.js`

- `Object.assign(LETTER_TEXT, {` : Traductions de la lettre, POUR LA LIRE SEULEMENT (bouton « Ma langue » de l'étape 14).
- `Object.assign(LETTER_TEXT, {` : La lettre envoyée, téléchargée ou imprimée reste dans la langue du bail (français ou
- `Object.assign(LETTER_TEXT, {` : anglais, js/letter.js). Ces modèles suivent exactement la structure de LETTER_TEXT.fr.
- `Object.assign(LETTER_TEXT, {` : Brouillons de novembre 2026, sans relecture par des locuteurs natifs : voir A-FAIRE.md.
- `Object.assign(LETTER_TEXT, {` : Les champs écrits par la personne (description, autre demande) ne sont pas traduits.

## `js/main.js`

- `const MAX_WORDS = 250;` : description of the problem: one or two good paragraphs
- `function focusHeading(el, preventScroll) {` : Moves focus to the new view's heading so screen reader and keyboard users notice the
- `function focusHeading(el, preventScroll) {` : navigation (the trigger element they just activated is now off-screen or gone).
- `if (name === 'wizard' && !termsAccepted()) openTerms(() => showView('w` : The generator opens only once « À propos et avis légal » has been read and accepted.
- `const termsDialog = document.getElementById('terms-dialog');` : « À propos et avis légal » : à lire et à accepter avant d'ouvrir le générateur
- `const termsDialog = document.getElementById('terms-dialog');` : Shown in the language selected on the site at that moment (already applied by applyLanguage).
- `function checkTermsScrolled() {` : The button is enabled once the text has been scrolled to the end (or fits without scrolling).
- `termsDialog.addEventListener('cancel', () => { afterTerms = null; });` : Escape closes it without accepting: the person stays where they were.
- `} catch (e) {` : storage unavailable: it will be asked again next visit
- `const voiceToggle = document.getElementById('voice-toggle');` : Voice features (read-aloud / dictation)
- `const voiceToggle = document.getElementById('voice-toggle');` : Off by default: a floating pill beside the form turns them on for those who want them.
- `} catch (e) {` : storage unavailable, ignore
- `const value = (name) => (form.querySelector(input[name="${name}"]:che` : Answers that change what is shown
- `function letterKind() {` : "No, help me write a first letter": a notice, not a formal demand.
- `const today = new Date();` : Dates: no date after today (the problem can't have been noticed in the future).
- `const RESULT_STAGES = ['letter', 'send'];` : Sidebar: information and legal basis of the current step
- `const RESULT_STAGES = ['letter', 'send'];` : Après les 13 questions : étape 14 « Votre lettre » et étape 15 « Envoi » (hors du formulaire).
- `let resultStage = null;` : null pendant les questions
- `let letterPdf = null;` : Promise of the PDF Blob (null if it could not be built)
- `let letterView = 'lease';` : Lettre affichée : dans la langue du bail (« lease », celle qui est envoyée) ou, pour la
- `let letterView = 'lease';` : lire seulement, dans la langue de l'interface (« mine », js/lettre-traductions.js).
- `letterLines = generateLetter(lastLetterData);` : Signature électronique : choisie à l'étape 13 (case « J'accepte de signer électroniquement »).
- `letterLines = generateLetter(lastLetterData);` : letterLines : toujours la lettre dans la langue du bail (PDF, courriel, impression).
- `getLetterPdf().catch(() => {});` : créé tout de suite : le PDF est prêt quand on clique sur Envoyer ou Télécharger
- `} catch (e) {` : storage unavailable, ignore
- `function showStage(name) {` : Étape 14 (la lettre) ou 15 (envoi : Bravo, par courriel, par la poste).
- `const panel = document.getElementById(name === 'letter' ? 'ready-panel` : « Bravo » animé en haut de chaque étape (14 : relire la lettre ; 15 : l'envoyer)
- `document.getElementById('btn-back-step').addEventListener('click', () ` : « Précédent » à l'étape 14 : retour à la dernière question (13 : ton et signature),
- `document.getElementById('btn-back-step').addEventListener('click', () ` : d'où le bouton « Précédent » du formulaire remonte aux autres étapes.
- `const pdfName = () => (isAvisLetter(lastLetterData || {}) ? 'avis-au-l` : Nom du fichier selon le type de lettre : « avis » (première lettre) ou mise en demeure.
- `function getLetterPdf() {` : Le PDF est créé dans le navigateur (jsPDF chargé à la demande). Un échec n'est pas gardé en
- `function getLetterPdf() {` : mémoire : un nouvel essai est fait (ex. connexion coupée pendant le chargement de jsPDF).
- `pdfError.hidden = false;` : jamais de .txt à la place : la personne réessaie
- `document.getElementById('btn-email').addEventListener('click', async (` : La lettre part TOUJOURS en PDF (jamais en texte ni en .txt) : le PDF est téléchargé, puis le
- `document.getElementById('btn-email').addEventListener('click', async (` : client de courriel s'ouvre directement (lien mailto:) avec l'objet et le message ; la personne
- `document.getElementById('btn-email').addEventListener('click', async (` : y joint le PDF. Un lien mailto: ne peut pas joindre de fichier lui-même. Le menu de partage
- `document.getElementById('btn-email').addEventListener('click', async (` : du système (navigator.share) n'est pas utilisé : il n'ouvre pas directement le courriel.
- `setTimeout(() => { window.location.href = mailto; }, 400);` : laisser partir le téléchargement
- `document.getElementById('btn-print').addEventListener('click', () => {` : Impression : toujours la lettre dans la langue du bail, même si la traduction est affichée.
- `document.getElementById('btn-read-details').addEventListener('click', ` : Read aloud: what the tenant wrote, and the letter
- `window.locataireSpeech.speakText(letterToText(shownLines()), shownLang` : La version affichée : la lettre (langue du bail) ou sa traduction

## `js/pdf.js`

- `(function () {` : Builds a PDF of the generated letter, entirely in the browser (the letter never leaves the device).
- `(function () {` : jsPDF is vendored in js/vendor and only loaded the first time a PDF is needed.
- `(function () {` : The letter is only ever in French or English, which the built-in Times font covers (accents,
- `(function () {` : guillemets, dashes). The handwriting font of the electronic signature (Great Vibes, SIL OFL,
- `(function () {` : fonts/GreatVibes-Regular.ttf, reduced to Latin characters) is only fetched when it is used.
- `(function () {` : Input: the lines from generateLetter() (js/letter.js), each { text, kind }.
- `function loadSignatureFont() {` : Base64 of the signature font, as jsPDF's virtual file system expects it.
- `return null;` : the PDF is still built, with the name in the regular font
- `y += size * 0.35;` : room for the tall handwritten letters above the line
- `const wrapped = text.trim() ? doc.splitTextToSize(text, width) : [''];` : An empty line still takes vertical space (paragraph break).

## `js/printmap.js`

- `(function () {` : Maps of nearby places (print shops, Bureau en Gros, libraries, Canada Post offices) around the
- `(function () {` : tenant's address, using OpenStreetMap data through Nominatim.
- `(function () {` : Nothing is sent anywhere until the tenant clicks a map button: the address is then geocoded,
- `(function () {` : nearby places are searched, and the map (js/vendor/carte/, OpenFreeMap base map) is loaded on demand.
- `(function () {` : Nominatim's usage policy allows at most 1 request per second, so requests are queued.
- `const CARTE_DIR = 'js/vendor/carte/';` : Composant de carte commun (API de Leaflet dessinée par MapLibre, fond OpenFreeMap), hébergé dans le site
- `accept: (r) => {` : OSM also tags private shipping stores as post offices: keep Canada Post outlets only.
- `function nominatim(params) {` : Runs Nominatim requests one at a time, at most one per second.
- `async function locateTenant() {` : Try the full address first, then fall back to the postal code alone.
- `const dLat = SEARCH_RADIUS_KM / 111;` : Search box of roughly SEARCH_RADIUS_KM around the tenant (1° latitude ≈ 111 km).
- `function i18nSpan(key) {` : Builds a label whose text follows the interface language (applyLanguage updates [data-i18n]).
- `}` : Fond de carte : OpenFreeMap (données OpenStreetMap), posé par le composant avec son crédit
- `state.map.invalidateSize();` : Leaflet needs the container to be visible to measure it.
- `if (state.loadedFor === addressKey) {` : Same address as last time: the results are still there.
- `function reset() {` : A new letter may use a different address: drop the old results.
- `dialog.addEventListener('click', (e) => {` : Clicking the dimmed backdrop (outside the dialog body) closes it.

## `js/scan.js`

- `(function () {` : Lecteur de bail : une photo de la première page du bail (formulaire obligatoire du TAL) est lue
- `(function () {` : sur l'appareil avec Tesseract.js (reconnaissance de texte en WebAssembly, js/vendor/tesseract/).
- `(function () {` : La photo n'est envoyée nulle part : la bibliothèque et les données de langue viennent de ce site.
- `(function () {` : Le texte reconnu sert à pré-remplir le nom et l'adresse du locataire, l'adresse du logement et
- `(function () {` : les coordonnées du locateur ; la personne vérifie et corrige chaque champ.
- `(function () {` : Sections du bail utilisées (français / anglais) :
- `(function () {` : A « Entre le locateur » / « Between the lessor » → nom et adresse du locateur
- `(function () {` : « Et le locataire » / « And the lessee » → nom (et courriel, téléphone) du locataire
- `(function () {` : B « Description et destination du logement » → adresse du logement, ville, code postal
- `const MAX_SIDE = 2400;` : px : assez pour un formulaire, sans ralentir les téléphones
- `const fold = (s) => s.normalize('NFD').replace(/[̀-ͯ]/g, '').toUpperCa` : Analyse du texte reconnu (fonction pure, testable)
- `const LABELS = [` : Libellés imprimés sur le formulaire, retirés des lignes avant de chercher les valeurs.
- `const TO_LETTER = { 0: 'O', 1: 'L', 2: 'Z', 3: 'J', 4: 'A', 5: 'S', 6:` : Code postal canadien : lettre-chiffre-lettre chiffre-lettre-chiffre. La reconnaissance confond
- `const TO_LETTER = { 0: 'O', 1: 'L', 2: 'Z', 3: 'J', 4: 'A', 5: 'S', 6:` : souvent les deux (« L » lu « 1 », « J » lu « 3 », « O » lu « 0 ») : on corrige selon la position.
- `const ok = chars.filter((c, i) => (i % 2 === 0 ? /[A-Z]/ : /\d/).test(` : Le Québec commence par G, H ou J ; on exige au moins 4 caractères déjà bien placés.
- `while ((idx = folded().search(new RegExp('(^|[\\s:])' + label.replace(` : Retire chaque occurrence du libellé (comparaison sans accents ni casse, mots entiers).
- `function formatAddress(line) {` : « 3725 avenue Laval 3 » → « 3725, avenue Laval, app. 3 » (dernier nombre seul = appartement).
- `const app = en && en.checked ? 'apt.' : 'app.';` : abréviation dans la langue du bail
- `const before = stripLabels(noEmail.slice(0, fold(noEmail).indexOf(post` : La ville est sur la même ligne, juste avant le code postal.
- `const rawLine = noEmail.replace(/^[\s:;,.|_-]+|[\s:;,|_-]+$/g, '').tri` : Ligne d'adresse : on la garde telle quelle (« rue », « avenue » font partie de la valeur).
- `const FR_WORDS = /\b(LOCATEUR|LOCATAIRES?|BAIL|LOGEMENT|ENTRE LE|ECRIR` : Langue du bail d'après les mots imprimés sur le formulaire (le TAL publie une version française
- `const FR_WORDS = /\b(LOCATEUR|LOCATAIRES?|BAIL|LOGEMENT|ENTRE LE|ECRIR` : et une version anglaise). Renvoie 'fr', 'en' ou null si le texte ne permet pas de trancher.
- `const f = fold(text).replace(/TRIBUNAL ADMINISTRATIF DU LOGEMENT|REGIE` : Le nom du Tribunal est en français sur les deux versions du formulaire : on ne le compte pas.
- `const boxes = document.querySelectorAll('.scan-box');` : Un encadré à l'étape 4 (locataire) et un à l'étape 6 (locateur) : une seule photo remplit les deux.
- `async function toCanvas(file) {` : Photo → canevas en niveaux de gris, côté le plus long ramené à MAX_SIDE.
- `function stepIndex(el) {` : Les champs de l'étape où l'on a pris la photo et des étapes suivantes sont toujours remplis
- `function stepIndex(el) {` : (photo à l'étape 4 → étapes 4, 5 et 6 remplies directement). Ceux des étapes déjà passées
- `function stepIndex(el) {` : (photo prise à l'étape 6 → étapes 4 et 5) seulement s'ils sont vides ou à leur valeur par
- `function stepIndex(el) {` : défaut (ex. « Montréal »), pour ne pas écraser ce que la personne a déjà vérifié.
- `el.dispatchEvent(new Event('input', { bubbles: true }));` : Prévenir le reste de l'application (brouillon, validation), puis teinter le champ
- `el.dispatchEvent(new Event('input', { bubbles: true }));` : jusqu'à ce que la personne le modifie.
- `function checkLeaseLang(box, found) {` : Avertir si la langue lue sur le bail n'est pas celle choisie à l'étape 3 (la lettre est rédigée
- `function checkLeaseLang(box, found) {` : dans la langue du bail), avec un bouton pour corriger le choix.
- `const SCENE_SCANNER = '<span class="l-page"><i class="l-titre"></i><i ` : Animation d'attente (base commune js/chargement.js, scène css/chargement-scanner.css) :
- `const SCENE_SCANNER = '<span class="l-page"><i class="l-titre"></i><i ` : le faisceau balaie le bail, les lignes lues se surlignent avec la vraie progression.
- `status.hidden = true;` : la carte d'attente porte le texte (role="status")

## `js/speech.js`

- `(function () {` : Reads the letter generator's questions aloud, for tenants who have difficulty reading.
- `(function () {` : Uses the browser's built-in speech synthesis (the voices installed on the user's device),
- `(function () {` : in the interface language: the questions and their choices, and — on request — what the tenant
- `(function () {` : wrote in the description and the generated letter (in the language of the lease), through
- `(function () {` : window.locataireSpeech.speakText(). Each question part is highlighted on screen while it is being
- `(function () {` : read, so the tenant can follow along.
- `document.documentElement.classList.add('no-tts');` : hides every "Listen" button
- `function voiceFor(lang) {` : Best voice for a language: prefer Canadian variants, then voices that run on the device.
- `function updateAvailability() {` : Hide the buttons when the device has no voice for the interface language.
- `return (text || '').replace(EMOJI, '').replace(/\*/g, '').replace(/\s+` : "*" marks required fields on screen; it is not read aloud.
- `function groupText(labelEl) {` : A question shown as a paragraph (e.g. "Check what applies") followed by its choices.
- `const prev = unit.previousElementSibling;` : Choices that directly follow the legend (no paragraph label of their own).
- `if (button.classList.contains('speak-text')) return;` : its label stays (e.g. "Listen to the letter")
- `session += 1;` : invalidates callbacks from the reading being stopped
- `function speakParts(parts, voice, index, id) {` : Parts are spoken one at a time, each one highlighted as it is handed to the voice.
- `function speakParts(parts, voice, index, id) {` : Queuing them all at once is unreliable: Safari (and sometimes Chrome) can garbage-collect
- `function speakParts(parts, voice, index, id) {` : queued utterances and never fire their events, so the highlight would not follow the voice.
- `currentUtterance = utterance;` : keep a reference so its events are not lost
- `if (wasActive) return;` : second click on the same button stops the reading
- `document.dispatchEvent(new CustomEvent('locataire:stop-dictation'));` : Don't read aloud while the microphone is listening (see dictation.js).
- `e.preventDefault();` : don't focus or toggle the field the label belongs to
- `function attachIcon(textEl, getTexts) {` : Wraps a question's text with a 🔊 button. The text element keeps its data-i18n attribute,
- `function attachIcon(textEl, getTexts) {` : so language changes still update it.
- `function speakText(text, lang, button) {` : Free text: the description written by the tenant, the generated letter
- `function speakText(text, lang, button) {` : Read paragraph by paragraph in the given language (the letter: the language of the lease).
- `document.getElementById('lang-select').addEventListener('change', () =` : Stop when the context changes

## Repris tels quels

Commentaires qui décrivent une structure de données, schémas en texte et code mis en commentaire : retirés des fichiers publiés, repris ici mot pour mot.

`js/dictation.js`, avant `let active = null;` :

```
{ recognition, field, button, status }
```
