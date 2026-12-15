# H3 Omni / Maestro & Seedance 2.5 — Empirischer Bug-Katalog (DE)

Vollständige Übersicht aller empirisch beobachteten Fehlerbilder, Quantisierungs-Stolperfallen und Prompt-Regeln für konsistente **30-Sekunden-Multi-Shot-Videoclips** (Maestro / H3 Omni / Qwen3-VL / Kugelaudio 360° / Seedance-Kamerachoreografie).

*English version: [`BUGS_EN.md`](./BUGS_EN.md) | Übersicht & Anleitung: [`README.md`](./README.md)*

---

## Inhaltsverzeichnis
1. [Prompt-Struktur, Token-Budget & Referenz-Slots](#1-prompt-struktur-token-budget--referenz-slots) (`#002`, `#040`, `#044`, `#051`, `#057`, `#073`, `#078`)
2. [Audio, Dialog-Timing, Sprache & Anti-Plappern](#2-audio-dialog-timing-sprache--anti-plappern) (`#042`, `#043`, `#046`–`#049`, `#052`–`#056`, `#059`, `#063`, `#067`, `#075`, `#084`)
3. [Anti-Loop-Choreografie, Kamera & 30s-Schnitt](#3-anti-loop-choreografie-kamera--30s-schnitt) (`#074`, `#076`, `#080`–`#083`, `#086`)
4. [Charakter-Isolation, Anatomie & Doppelgänger-Schutz](#4-charakter-isolation-anatomie--doppelgänger-schutz) (`#058`, `#060`–`#062`, `#072`, `#079`, `#085`, `#088`)
5. [Architektur, Licht, Farbe/S/W & Requisiten-Physik](#5-architektur-licht-farbesw--requisiten-physik) (`#050`, `#064`–`#066`, `#068`–`#071`, `#077`, `#087`)

---

## 1. Prompt-Struktur, Token-Budget & Referenz-Slots

### BUG #002 — Single-Line Window Integrity (Kein Zeilenumbruch im Window)
* **Symptom:** Mehrzeilige Prompts pro Clip führen in Batch-/Queue-Pipelines zu abgeschnittenen Audio- oder Negative-Blöcken.
* **Regel & Fix:** Jedes 30s-Window muss vollständig **einzeilig** formatiert sein (`\r` und `\n` durch Leerzeichen ersetzen).

### BUG #040 — Hartes 7.000-Zeichen-Limit (Qwen3-VL Attention-Zerfall)
* **Symptom:** Überschreitet ein Window-Prompt ~7.000 Zeichen, bricht die Attention des Qwen3-VL-Encoders ein: Figuren plappern unkontrolliert, Hausfronten morphen und Tiere oder Requisiten werden geklont.
* **Regel & Fix:** Hartes Maximum **7.000 Zeichen**, idealer Sweet-Spot **5.800–6.550 Zeichen** (~1.450–1.650 Tokens).

### BUG #044 — LoRA-Trigger-Positionierung
* **Symptom:** Fehlt der Stil-LoRA-Trigger im positiven Text oder rutscht versehentlich in den `negative_prompt`, verschwindet der Film-Look komplett.
* **Regel & Fix:** LoRA-Trigger (z. B. `ASTROCINEMAV01K2T`) immer direkt am Anfang von `[Shot 1]` im positiven Prompt setzen – **niemals** im `negative_prompt`.

### BUG #051 — Negierte Befehle & LoRA-Konflikte
* **Symptom:** Formulierungen wie `without orbiting`, `never panning`, `zero mouth movement` oder `zero daytime bricks` werden von Diffusionsmodellen häufig invertiert („orbiting“, „panning“, „daytime bricks“). Onomatopoesie (`KLANG-KRRRACK`) wird oft buchstäblich als Schrift ins Bild gemalt.
* **Regel & Fix:** Keine `without/never`-Konstruktionen mit starken Bildbegriffen mischen. Positiv formulieren (`locked-off static frame`, `straight ahead motion`) und keine Lautmalerei in den visuellen Prompt schreiben.

### BUG #057 — Full-Bleed 16:9 gegen Frame-Verkleinerung / Pillarbox
* **Symptom:** Bei stark gewichteten Film-LoRAs (`0.70–0.80`) schrumpft das Bild oft zusammen oder bekommt künstliche schwarze Ränder/Rahmen.
* **Regel & Fix:** Explizit im ersten Satz verankern: `full-bleed edge-to-edge 16:9 widescreen frame filling the entire canvas with zero borders`.

### BUG #073 — Lückenlose 1–9 Bildslot-Indizierung (`picture 1` bis `picture 9`)
* **Symptom:** Referenzen > `picture 9` oder übersprungene Slots (`picture 1`, `picture 3` ohne `picture 2`) verursachen Zuordnungsfehler und Identitäts-Vermischung.
* **Regel & Fix:** Pro 30s-Clip nur die aktiv sichtbaren Referenzen lokal von `picture 1` bis maximal `picture 9` **lückenlos** durchnummerieren.

### BUG #078 — Kamera-/Ton-Equipment-Leaks & Statuen-Trigger
* **Symptom:** Wörter wie `tripod`, `boom-mic`, `camera rig` oder unspezifisches `microphone` lassen echte Stative und Mikrofonangeln im Bild erscheinen. `stands still` / `stands completely motionless` / `body frozen` lässt Figuren zu leblosen Schaufensterpuppen erstarren.
* **Regel & Fix:** `locked-off fixed camera mount` und `spherical room acoustics` statt `tripod`/`boom-mic` verwenden; bei Bühnen-Requisiten präzisieren (`silver stage ribbon microphone`). Figuren immer mit minimaler Lebensbewegung beschreiben (`calm steady breathing, subtle weight shift`).

---

## 2. Audio, Dialog-Timing, Sprache & Anti-Plappern

### BUG #042 — Saubere Zeitstempel-Dialogsyntax
* **Symptom:** Fehlt ein expliziter Zeitrahmen pro Zeile, verteilt H3 Omni Sprache zufällig über den gesamten 30s-Clip.
* **Regel & Fix:** Immer exakte Millisekunden-Spannen nutzen:  
  `From 00:08.200 to 00:11.600, [SPEAKER // VOICE: Voice_ID] Speaker (picture X) says (tone): "Text"`

### BUG #043 — Stör- & Plapper-Giftwörter im positiven Text
* **Symptom:** Wörter wie `babble`, `gibberish`, `phantom chatter`, `talking puppet`, `fragile`, `unreal engine`, `3d render`, `cgi` lösen Kauderwelsch-Audio oder Plastik-Look aus. Auch `dog/canine` ohne aktives Tier im Cast lässt oft Zufallshunde auftauchen.
* **Regel & Fix:** Strikt aus dem positiven Prompt streichen.

### BUG #046 — Keine Roh-Ziffern im gesprochenen Text
* **Symptom:** Ziffern wie `"Pier 7"` oder `"1947"` im Dialog-String führen zu englischer Aussprache oder Verschluckern der TTS-Spur.
* **Regel & Fix:** Alle Zahlen im Dialog-Zitat konsequent ausschreiben (`"Pier sieben"`, `"neunzehnhundertsiebenundvierzig"`).

### BUG #047 — Fragmentfreie Audio-Steuerung
* **Symptom:** Gleichzeitige Verwendung von `Audio Delivery:` und `LIP-SYNC LOCK:` konkurriert im Encoder und destabilisiert die Stimmbindung.
* **Regel & Fix:** Genau einen einheitlichen Audio-Lock-Block (`spoken_dialogue:`) nutzen.

### BUG #048 — Window-Startpuffer, Endpuffer & Sprecher-Limit
* **Symptom:** Zu viele Sprecher pro Clip (>2) oder Dialog bis kurz vor `00:30.000` führen im Folge-Clip zu Sliding-Overlap-Geplapper.
* **Regel & Fix:**
  * Maximal **1 Dialogzeile** (höchstens 2 mit `>= 2.0–4.0s` Stille-Pause) pro 30s-Clip.
  * Ab Window 2 mindestens **`>= 1.8s`–`2.0s` stummer Startpuffer** am Anfang.
  * Mindestens **`>= 1.5s` stummer Endpuffer** vor `00:30.000`.

### BUG #049 — Wort-zu-Zeit-Budget (`1.90 – 2.45` Wörter/Sekunde)
* **Symptom:** Ist das Zeitfenster zu lang für wenige Wörter, füllt H3 Omni die Lücke mit erfundenem Kauderwelsch. Ist es zu kurz, wird der Satz abgeschnitten.
* **Regel & Fix:** Satzdauer exakt an `~2.0–2.45 Wörter/Sekunde` anpassen (z. B. 7–8 Wörter auf `3.2–3.6` Sekunden).

### BUG #052 — Instabile Stimm-Modifier (`whisper` / `trembling voice`)
* **Symptom:** Adjektive wie `whisper`, `whispering`, `trembling voice`, `mumbled` zerstören die deutsche Sprachsynthese (Stottern/Zischen).
* **Regel & Fix:** Klare Stimmführung verwenden (`low, grave, controlled`, `firm, urgent`).

### BUG #053 — Saubere Satzzeichen im Dialog
* **Symptom:** Ausrufe-/Frage-Kombinationen (`?!`, `!?`) oder Auslassungspunkte (`...`, `…`) zerreißen die Satzmelodie.
* **Regel & Fix:** Nur einfache, saubere Interpunktion (`.`, `,`, `!`, `?`).

### BUG #054 — Stille Hintergrund-Umgebung
* **Symptom:** Begriffe wie `onlookers scatter`, `panicked bystanders`, `crowd screams` erzeugen ungewollte englische Hintergrundrufe (*„Hey!“ / „Oh my god!“*).
* **Regel & Fix:** Stumme Hintergrundstatisten explizit ruhig beschreiben (`silent dark silhouettes walking past`).

### BUG #055 — Sichtbarer Sprechermund (`3/4`-Profil statt Hinterkopf)
* **Symptom:** `over-the-shoulder`- oder `rear-side`-Kamerawinkel verdecken den Mund – das Modell verliert die Lippenzuordnung und tauscht Stimmen zwischen Figuren.
* **Regel & Fix:** Während des Sprechens immer `locked front 3/4 close-up with unobstructed mouth clearly visible`.

### BUG #056 — Synchroner Lip-Lock direkt in den visuellen Shots
* **Symptom:** Steht die Sprechpause nur im Audio-Block, bewegen stumme Figuren im Bild trotzdem oft die Lippen.
* **Regel & Fix:** Sowohl im Audio-Block (`complete vocal silence from ... to ... with firmly closed unmoving lips`) als auch direkt in jedem stummen Human-Shot `firmly closed unmoving lips` verankern.

### BUG #059 — Natives Sprach-Lock ohne Akzent-Giftwörter im Negative Prompt
* **Symptom:** Wörter wie `British`, `English`, `American`, `foreign accent` **selbst im `negative_prompt`** werden vom H3-Omni-Encoder als aktive Audio-Trigger gelesen und erzeugen einen britischen Akzent im Deutschen!
* **Regel & Fix:** Fremdsprachen-/Akzentwörter komplett aus Positiv- **und** Negativ-Prompt verbannen. Stattdessen rein positiv verankern: `pure native standard German (native German speaker), natural on-set spherical room acoustics`.

### BUG #063 — Organische Raumakustik statt TTS-Begriffen
* **Symptom:** Begriffe wie `synthetic TTS`, `studio voiceover`, `ducking ambient audio`, `dry isolated vocal` lassen Stimmen wie aufgeklebte KI-Ansagen klingen.
* **Regel & Fix:** Immer `natural on-set spherical room acoustics / Kugelaudio 360°` verwenden.

### BUG #067 — Hartes Anti-Plappern- & Stille-Reinheits-Lock
* **Symptom:** Wörter wie `speaking`, `talking`, `voices`, `murmur`, `breathing`, `sigh`, `humming`, `radio static` (auch im Negative Prompt!) triggern Störgeräusche/Geplapper. Ein `spoken_dialogue:`-Header auf einem reinen Instrumental-Clip startet eine Phantom-Stimme.
* **Regel & Fix:** Bei stummen Clips `spoken_dialogue:` komplett weglassen. Keine Atem-/Stimm-Triggerwörter verwenden (`singing`/`vocals` nur bei expliziten Bühnen-/Club-Gesangsszenen mit Bändchenmikrofon erlauben). Statt Punkten mitten in einer Dialogzeile lieber ein Komma nutzen, damit zwischen zwei Teilsätzen kein Geplapper entsteht.

### BUG #075 — Post-Dialog-Stille & Gesichts-Cutaway gegen Satzwiederholung
* **Symptom:** Bleibt die Kamera nach dem letzten gesprochenen Wort >5–10 Sekunden auf dem Gesicht des Sprechers stehen, wiederholt das Modell den Satz ein zweites Mal!
* **Regel & Fix:** Sofort nach Dialogende `jaw locked` setzen **und** im direkt folgenden Shot hart vom Gesicht des Sprechers wegschneiden (auf ein 85mm-Hand-/Objekt-Makro oder einen Schauplatzwechsel).

### BUG #084 — Text-Encoder-Quantisierung & Konsonanten-Verhaspeler (`NVFP4` vs. `Quanto INT8`)
* **Symptom:** Die Sprachausgabe lispelt oder verschluckt komplexe deutsche Konsonantencluster (z. B. *„fälst“* statt *„fälscht“*), obwohl Text und Timing exakt stimmen.
* **Ursache:** 4-Bit-Quantisierung des Text-Encoders (`NVFP4 AWQ`) verliert feine Tokenizer-Nuancen bei Umlaut-Konsonanten-Kombinationen (`ä+l+sch+t`). **Mehr Sampling-Steps lösen dieses Problem nicht**, da Steps nur das Bildentrauschen steuern, nicht den Text-Encoder.
* **Regel & Fix:**
  1. Text-Encoder auf **8-Bit (`Quanto INT8`)** umstellen (benötigt ca. +2 GB VRAM statt OOM-Risiko bei BF16).
  2. Sampling-Steps stabil auf `30` belassen.
  3. Bekannte Zungenbrecher-Cluster im Skript durch flüssigere Synonyme ersetzen (z. B. *„manipuliert“* statt *„fälscht“*).

---

## 3. Anti-Loop-Choreografie, Kamera & 30s-Schnitt

### BUG #074 — Lineare Achsen statt Pendel- oder Spiral-Kamerafahrten
* **Symptom:** Beschreibungen wie `spiral tracking glide`, `upward spiral camera flight`, `rhythmic drips`, `hypnotic pulse` erzeugen endlose Wendeltreppen-Morphs und Zeitschleifen.
* **Regel & Fix:** Ausschließlich lineare, gerade A➔B-Bewegungsvektoren verwenden.

### BUG #076 — Sichtbares Umblättern auf Büchern & Akten
* **Symptom:** Aufgeschlagene Bücher, Tagebücher oder Aktenordner frieren das Modell ein und zwingen den Clip in einen Stillstands-Loop.
* **Regel & Fix:** Bei jedem Buch/Dossier aktive Fingerbewegung einbauen (`natural fingers turning damp pages one by one`), damit sich das Bild unumkehrbar weiterentwickelt.

### BUG #080 — Mindest-Shotdauer `>= 2.0` Sekunden
* **Symptom:** Schnitte unter `2.0s` lassen Kamerabewegungen in 30s-Diffusionsclips ruckeln oder kollabieren.
* **Regel & Fix:** Jeden Shot innerhalb der 30s auf mindestens `2.0s` ansetzen (optimal: 6–7 Shots à `3.2s–5.2s`).

### BUG #081 — Konstante Lichtführung statt Flackern/Pulsieren
* **Symptom:** Zyklische Lichtwörter (`flicker`, `flickering`, `pulsing`, `strobing`) im positiven Text verleiten das Temporale Netzwerk zu Bildwiederholungs-Loops.
* **Regel & Fix:** Immer konstante, gerichtete Lichtquellen nutzen (`steady directional tungsten lamp`, `steady tactical beam moving from A to B`).

### BUG #082 — Strikte A➔B-Kameravektoren (Berati-Choreografie)
* **Symptom:** Offene Begriffe wie `cinematic camera movement`, `camera explores the room` oder `360-degree orbit` erzeugen Pendel-Loops (vor-und-zurück) und Drehungen auf der Stelle.
* **Regel & Fix:** Jede Bewegung mathematisch auf eine Achse festnageln + Gegenbefehl setzen:
  * Dialoge: `locked 3/4 profile, zero pan/orbit`
  * Raumfahrt: `linear A-to-B forward dolly on locked Z-axis, zero reverse bounce, locked level horizon`
  * Seitlich: `lateral left-to-right parallel tracking at fixed height, zero bounce`
  * Schwenk: `single unidirectional snap pan locking on target` (niemals doppelter Schwenk; Hinweis: Schreibweise `whip-pan` vermeiden, `snap pan` nutzen).
  * Bogenfahrt: Hart begrenzen (`strictly limited 45-degree arc, zero 360 orbit`).

### BUG #083 — Unumkehrbare Zustandswechsel statt passiver Füll-Beats
* **Symptom:** Passive Zustände (`fog swirls`, `looks around`, `waits passively`, `stands staring`) laden das Modell zu Endlosschleifen ein.
* **Regel & Fix:** Jeder 4–5-Sekunden-Abschnitt braucht eine physisch **unumkehrbare Zustand-A-zu-Zustand-B-Veränderung** (Schloss bricht auf, Luke schwingt auf, Spiegel zerspringt, Heft wird zugeklappt, Hebel umgelegt), ergänzt durch abwechslungsreiche **85mm-Makros**.

### BUG #086 — Window-zu-Window Nahtstellen (Head-to-Tail Clip-Matching)
* **Symptom:** Beim Zusammenschneiden (Mergen) mehrerer 30s-Clips entstehen harte räumliche Brüche (Clip 1 endet am Boden im Stall, Clip 2 startet plötzlich wieder als 90°-Drohne über Dächern).
* **Regel & Fix:**
  * **Vektor-Kopplung:** Endet Clip `N` mit einer Vorwärtsbewegung durch eine Tür, startet Clip `N+1` mit derselben Vorwärtsbewegung im Zielraum.
  * **Makro-zu-Makro Match-Cuts:** Clip `N` endet auf 85mm-Detail (Hand drückt Klinke / schlägt Akte zu) ➔ Clip `N+1` beginnt auf passendem Detail (Tür schwingt auf / Autotür knallt zu).
  * **Drohnen-Disziplin:** Top-Down-Drohnenstürze (`90-degree top-down vertical descent`) nur am Anfang eines Akts bei komplettem Schauplatzwechsel einsetzen.

---

## 4. Charakter-Isolation, Anatomie & Doppelgänger-Schutz

### BUG #058 — Schutz vor Personen-/Bart-Klonen (`<= 2` ähnliche Männer-Refs)
* **Symptom:** Sind 3 oder mehr ähnliche männliche Charakter-Referenzen in einem Clip aktiv, kopiert das Modell Bärte, Brillen oder Glatzen auf alle Männer im Bild.
* **Regel & Fix:** Maximal **2 ähnliche männliche Hauptcharaktere** pro Clip aktiv referenzieren.

### BUG #060 — Reine Positiv-Sperre gegen Brillen-Leaks
* **Symptom:** Trägt Charakter B eine Brille und Charakter A keine, führt das Wort `eyeglasses` / `glasses` / `spectacles` im `negative_prompt` paradoxerweise dazu, dass **beide** Figuren Brillen tragen!
* **Regel & Fix:** Im `negative_prompt` **keine** Brillenwörter nennen. Stattdessen bei brillenlosen Figuren rein positiv im Cast- & Shot-Text verankern: `bare unobstructed natural eyes with zero eyeglasses`.

### BUG #061 — Gegenseitige Kleidungs-Isolation ohne Fremd-Tokens
* **Symptom:** Das Verbot bestimmter Kleidungsstücke im `negative_prompt` (z. B. `tactical vest`, `hoodie`) führt zum Einkopieren genau dieser Stücke.
* **Regel & Fix:** Jedes Outfit präzise und einfach positiv beschreiben (`solid dark charcoal-black plain smooth flat-front trenchcoat`) und keine Fremd-Kleidungsstücke im Negative Prompt aufführen.

### BUG #062 — Zwei-Arme-Anatomiesperre (Anti-3.-Arm)
* **Symptom:** Bei Greif-, Halte- oder Waffenszenen halluziniert das Modell leicht einen dritten Arm aus der Jackenseite.
* **Regel & Fix:** Positiv `two hands only` / `strictly two human arms` setzen und negativ `extra limbs, extra arm, third arm, three arms` im `negative_prompt` ergänzen.

### BUG #072 — Einzel-Tier-Schutz (Anti-Klon bei Hunden/Tieren)
* **Symptom:** Eine Tier-Referenz wird im Lauf oder Hintergrund oft verdoppelt („Zwillingshund“).
* **Regel & Fix:** Positiv immer `one single lone [Animal] (strictly one [animal] only)` und im `negative_prompt` explizit `duplicate dog, second dog, two dogs, cloned dog, twin dogs`.

### BUG #079 — Frame-Crop-Anatomie-Konsistenz
* **Symptom:** Wird in einem Gesichts- oder Brust-Close-Up beiläufig *Stiefel, Füße, Schuhe* oder *Knie* beschrieben, reißt die Kamera unkontrolliert in die Totale oder halluziniert Füße auf Schulterhöhe.
* **Regel & Fix:** In `3/4 close-up`, `face close-up` und `chest-up` **ausschließlich** sichtbare Oberkörper-Teile (Kiefer, Kragen, Augen, Schultern) erwähnen.

### BUG #085 — Antagonisten-Leak in Warnszenen (Präsenz-Logik)
* **Symptom:** Eine Figur warnt die Partner (*„Haltet euch von [Antagonist] fern!“*), während das Modell den Antagonisten durch die Cast-Erwähnung als Statist direkt drei Meter daneben stellt.
* **Regel & Fix:** In Warnszenen die abwesende Person entweder gar nicht namentlich im visuellen Kontext aktivieren (nur auf Taten/Akten beziehen) oder hart isolieren (`empty alley, zero presence of [Antagonist]`).

### BUG #088 — Finger- & Hand-Anatomie bei Feinmotorik („Hakenhand“-Schutz)
* **Symptom:** Beim Fummeln mit einzelnen Fingerspitzen an filigranen Objekten (z. B. Tonabnehmernadel, dünner Draht, winziger Riegel) deformieren sich Hände zu klauen- oder hakenartigen Gebilden.
* **Regel & Fix:** Keine mikroskopische Fingerspitzen-Fummelei verlangen. Mechanische Feinobjekte wie laufende Plattenspieler **komplett ohne Hände** im 85mm-Makro zeigen; Handlungen immer als kräftige Ganzhand-/Handflächen-Griffe (`natural five-fingered hands, firm whole-hand grip`) plus Negatives (`hook hand, claw hand, deformed fingers`) beschreiben.

---

## 5. Architektur, Licht, Farbe/S/W & Requisiten-Physik

### BUG #050 — Aufgemalte Fahrzeug-Schrift & Streifen vermeiden
* **Symptom:** Marken-/Musterbegriffe auf Fahrzeugen (`sprinter`, `martinshorn`, `orange stripe`) werden als verzerrte Fantasiebuchstaben auf Karosserien gemalt.
* **Regel & Fix:** Zeit- und formbezogene Begriffe ohne Schrift-Assoziation nutzen (`dark 1940s police sedan`, `unmarked patrol car`).

### BUG #064 / #065 / #066 / #068 — Verbundene Fahrzeuge & Schienen-/Rad-Physik
* **Symptome:** Bei Zügen oder Anhängern entstehen endlos viele Geisterwaggons (`#064`), Räder fahren neben den Schienen im Schotter (`#065`), Anhänger/Wagen rollen ohne Zugfahrzeug (`#066`) oder Unterböden fangen durch *Sparks/Embers*-Prompts Feuer (`#068`).
* **Regel & Fix:** Exakte Anzahl festlegen, Kontakt explizit beschreiben (`flanged wheels squarely on top of twin steel railheads`), Kopplung nennen (`coupled buffer-to-buffer with iron drawbars`) und Funken-/Glut-Wörter am Fahrwerk weglassen (`clean unlit undercarriage`).

### BUG #069 — Außen-Bewegungsschärfe & Steps
* **Symptom:** Schnelle Außenszenen (Regen, Verfolgung, Pferde, Autos) verschwimmen bei zu niedrigen Steps oder vagen Bewegungen.
* **Regel & Fix:** Mindestens `30` (bei reiner High-Speed-Action `50`) Steps wählen und Bewegungen hart an festen Umwelt-Ankern definieren (Bordstein, Pfützen, Ziegelbogen).

### BUG #070 — Vier-Punkt-Raumverankerung ohne Location-Referenzbild
* **Symptom:** Fehlt ein räumliches Referenzbild, morpht der Innenraum zwischen den Schnitten unlogisch.
* **Regel & Fix:** Vordergrund, linke Wand/Objekt, rechte Wand/Objekt und Ausgang/Fluchtpunkt in jedem Shot konsistent verankern (`fixed immovable architectural geometry`).

### BUG #071 — Rectilineare Optik gegen morphing von Hausfronten
* **Symptom:** Weitwinkel- und Linsenverzerrungs-Begriffe (`wide field distortion`, `barrel distortion`, `fisheye`) lassen Gebäudewände und Fenster atmen und verbiegen – und begünstigen Dreh-Loops.
* **Regel & Fix:** Immer `35mm rectilinear cinema prime, straight unwarped verticals` plus Negative (`warping walls, shifting background architecture`) verwenden.

### BUG #077 — Anti-Geisterbilder & massive Körper bei Türen/Lichtquellen
* **Symptom:** Betreten Personen einen Raum durch Türgegenlicht oder leuchten mit hellen Lampen durch Nebel/Dunkelheit, erscheinen Figuren halbtransparent wie „Geister“ oder ziehen Doppelbelichtungs-Schlieren.
* **Regel & Fix:** Starkes Gegenlicht in Eingängen vermeiden; Personen immer direkt beleuchtet, massiv und mit hartem Bodenschatten beschreiben (`solid opaque body illuminated by warm ceiling bulb, casting crisp dark floor shadows, zero mist translucency, zero ghosting`), ergänzt durch `ghosting, double exposure, afterimage, translucent trail, phantom figure` im `negative_prompt`.

### BUG #087 — S/W-zu-Farbe-Drift bei 30s-Clips (`Chroma Drift`)
* **Symptom:** Ein reiner Schwarzweiß-Clip kippt nach 10–15 Sekunden plötzlich in bunte oder warm getönte Farbe.
* **Ursachen:**
  1. Farbsemantische Requisiten-Wörter (`amber lamp`, `gold pocket watch`, `brass saxophone`, `whiskey`) triggern RGB-Kanäle im Text-Encoder.
  2. Ein stärker gewichteter Farb-/Cinematic-LoRA (`0.80`) überstimmt den S/W-LoRA (`0.75`).
  3. 30 Sekunden Dauerakkumulation ziehen das farbtrainierte Basismodell physikalisch zurück in RGB.
* **Regel & Fix:**
  * Für **striktes S/W**: Alle Farb-Metalle/Töne durch neutrale S/W-Materialien ersetzen (`silver lamp`, `dark tarnished steel`, `chrome trim`, `clear glass`) und den S/W-LoRA mindestens gleich stark oder stärker gewichten als andere Style-LoRAs.
  * **Als Stilmittel:** Bewusst dort zulassen, wo ein emotionaler/psychologischer Bruch (z. B. Illusion oder Verführung) inszeniert werden soll.
