---
name: zlap-trend-film-produkcja
description: Produkcja filmów AI dla złaptrend.com (Złap Trend Terminal / Traders PRO) w ElevenLabs ElevenCreative – od briefu przez lektora głosem Doriana, postać i storyboard ze stopklatek, wideo ze start/end frame, muzykę i SFX po montaż w Studio i wersje na platformy. Używaj, gdy Dorian chce nowy film, teaser, reklamę, short, zwiastun lub serię ujęć AI dla ZTT.
---

# Produkcja filmów AI dla złaptrend.com

Odpowiadaj po polsku. Metoda opiera się na oficjalnym tutorialu ElevenLabs „How to Make Your First AI Short Film" (ElevenCreative: Flows + Studio) oraz na lekcjach z teasera „ZTT: Licencja na zysk" (`ztt-film/`).

## Zasady twarde

1. **Wszystko generujemy w ElevenLabs (ElevenCreative)** – obraz, wideo, głos, muzyka, SFX, montaż w Studio. Nie używamy vidIQ ani innych generatorów (decyzja Doriana). Wyjątek: lokalny ffmpeg tylko do podglądów i kontroli.
2. **Głos = klon Doriana** „Dorian's Telegram", voice_id `ADCIBDDMDpyKxIQX0m8Y`. Dotyczy lektora i Natana. Id głosu bierz z `creative_list_voices` lub od Doriana, nigdy z pamięci innego głosu.
3. **Klucza API nigdy nie proś na czacie.** Brak klucza → `request_credential` (host `api.elevenlabs.io`, nagłówek `xi-api-key`). Klucz musi mieć uprawnienia: Text to Speech, Voices (read), Music, Sound Effects. W skryptach ustaw `ELEVENLABS_API_KEY=proxy-injected`, proxy podstawia prawdziwy klucz.
4. **Twarz Doriana tylko z jego prawdziwych zdjęć.** Nigdy łańcuch AI→AI (obraz AI jako źródło twarzy). Referencja = awatar „Dorian REAL" zbudowany z prawdziwych zdjęć. Ocena podobieństwa 1–5 zawsze względem zdjęć; akceptacja ≥ 4.
5. **Prawo i marka:** zero „James Bond/007", zero cudzych logotypów (zdjęcia Doriana mają czapkę Ferrari – w promptach `no Ferrari logo, no red cap, no other brand logos`), własny motyw muzyczny. Treść AI oznaczamy na YouTube/TikTok/Instagramie.
6. **Nie obiecujemy zysków.** Każdy film z handlem/zyskami ma planszę „Symulacja. Nie porada inwestycyjna." Dane na ekranach terminala: realne nagranie ekranu albo wyraźnie oznaczone przykładowe; funkcje pokazuj tylko takie, które działają na produkcji.
7. **Koszty:** przed każdą generacją sprawdź cenę. Pojedyncza generacja > 120 000 kredytów → zatrzymaj się i zapytaj Doriana. Nie powtarzaj wywołania generacji „na próbę" – każde startuje i kosztuje osobno.

## Pokrewne skille (nie dubluj)

- Scenariusze z Natanem → `natan-scenariusze-wideo`; produkcja Natana/Recast → `natan-recast-produkcja`; persona → `natan-persona`.
- Podcast z liveów → `zlap-trend-podcast`; dystrybucja i sprzedaż → `traders-pro-social-media-sprzedaz`, `traders-pro-zespol-sprzedazy`.
- Ten skill: filmy fabularne/reklamowe/teasery z ujęć AI.

## Przepływ pracy (7 etapów)

### 0. Brief (zapytaj tylko o to, czego brakuje)
Cel (świadomość / zapisy / sprzedaż PRO), format (16:9 master, 9:16 short, 1:1), długość, bohater (Dorian / Natan / bez twarzy), nastrój, **CTA** (domyślnie: komentarz „ZŁAP TREND" → DM → Telegram `https://t.me/Dorianos_official`), co ma być tajemnicą. Zapisz jako `production/BRIEF-<film>.md`.

### 1. Lektor najpierw
Napisz tekst, wygeneruj lektora (Eleven v3 + audio tagi `[whispers] [pause] [confident] [slow]`; zob. `references/api-snippets.md`) i dopiero **z jego długości policz sceny**. Każda linia osobno, 3–5 takeów, wybór ★. v3 dla polskiego z tagami; `eleven_multilingual_v2` tylko jako zapas (czyta tagi na głos). Lektor jest osią czasu całego montażu.

### 2. Eksploracja tanio
Obrazy są dużo tańsze niż wideo – **nigdy nie zaczynaj od wideo**. Do szukania stylu użyj taniego, szybkiego modelu (Nano Banana 2 Light, max 1K), potem przełącz na model finalny (GPT Image 2 / Nano Banana 2 / Pro, 4K, jakość high) i **porównaj te same prompty na 2–3 modelach**. Przy długich promptach wyłącz „prompt rewriting".

### 3. Prompt = styl → obiekt → szczegóły → negatyw
Wzór i gotowe bloki (CHARACTER BLOCK Dorian, STYLE BLOCK ZTT, NEGATIVE) w `references/prompt-templates.md`. Im konkretniejszy prompt, tym bardziej zgodne wyniki między modelami.

### 4. Arkusz postaci (character reference sheet)
Z zatwierdzonego obrazu bohatera zrób węzłem edycji arkusz „ze wszystkich stron": 16:9, **4K, jakość high**. To źródło spójności całego filmu; każdą zmianę (kolor, strój) rób edycją arkusza, nie nowym losowaniem. Dla Doriana arkusz powstaje z awatara „Dorian REAL". Dla powtarzalnych elementów (zegarek na LEWYM nadgarstku, logo DORIANOS, UI terminala `REF_ZTT_UI`, auto) zrób osobne referencje.

### 5. Storyboard ze stopklatek
Dla każdego beatu: prompt + arkusz postaci → obraz 16:9 **4K** (lepsza stopklatka = lepsze wideo). Referencje **taguj** (`@Image 1`, `@Image 2`) gdy jest więcej niż jedna. Poprawki pojedynczych kadrów robi edycja obrazu (Nano Banana 2 / GPT Image 2, nie wersja Light), nie nowe losowanie. Zatwierdź każdy kadr, zanim wydasz kredyt na wideo. W Flows trzymaj układ poziomo: prompt nad kadrem, arkusz z lewej; „Tidy up" porządkuje płótno.

### 6. Wideo z kadrów
- Prompt image-to-video krótki: tylko akcja i ruch kamery, resztę bierze z kadru.
- **Start frame + end frame** = kontrola, gdzie ujęcie się zaczyna i kończy (dopisz skąd wchodzi nowy element: „man walks in from the right").
- Generuj **o 30–50 % dłużej niż potrzeba**; przycinanie jest lepsze niż przedłużanie (extend gubi spójność).
- Test w niższej rozdzielczości, upscale (Topaz „precise") tylko wybranych ujęć. Audio wyłącz, gdy ujęcie ma mieć własną ścieżkę.
- Dobór modelu (z testu 2B na teaserze): **Seedance 2.5** dla ujęć z bohaterem i akcją aktorską (wykonuje opisaną akcję, trzyma postać; ok. 50 tys. kr./8 s 1080p, ~10 min – kolejkuj równolegle); **Veo 3.1** dla ujęć abstrakcyjnych/bez twarzy/gadżetów (ok. 19 tys. kr., ~2 min; przy zmianie stroju robi morf – tnij na dwa ujęcia); **Kling Edit** do poprawek (np. logo na czapce, usunięcie emblematu). Tłum i anatomia: najpierw Veo, dużo prób.
- Limit planu: 15 równoległych żądań na konto; dla jednego agenta max 4.

### 7. Muzyka, SFX, alert marki
- Muzyka: Music v2 (`music_v2_5`), `force_instrumental`, prompt ze strukturą pod timecode scenariusza; własny motyw, żadnych odniesień do melodii z Bonda.
- SFX (SFX v2): scena po scenie; **firmowy dźwięk alertu ZTT** (1 plik, <1 s) powtarzany we wszystkich filmach jako sound branding.
- Studio: lektor na osi pierwszy, ujęcia przycinaj do niego, muzyka pod lektorem ok. 15 % i fade 3 s przy planszy końcowej, SFX ok. 45 %, mastering ok. −14 LUFS (YouTube). Tekst, napisy i logo nakładaj w montażu – modele wideo psują napisy (w kadrze dozwolone tylko krótkie „ZTT").

## Kontrola jakości przed eksportem
Użyj `references/checklist.md`. Skrót: podobieństwo twarzy ≥ 4/5 · czapka bez cudzych logo · zegarek na lewym nadgarstku · brak bełkotu tekstowego · UI terminala zgodny z produktem · alert zawsze słyszalny · plansza „Nie porada inwestycyjna" · oznaczenie AI · karta końcowa z CTA.

## Wersje i publikacja
Master 16:9 → short 9:16 (~30 s, hook w 2 s, safe area: góra ~12 %, dół ~20 %) → feed 1:1 (~15 s) → bumper 6 s. Tytuły, opisy i CTA przygotuj w `production/copy-<film>.md` (wzór: `ztt-film/production/copy-youtube-16x9.md`). Publikację na grupy/Telegram prowadzą skille sprzedażowe.

## Narzędzia – co czym
- **Konektor ElevenLabs** (`creative_generate_image`, `creative_generate_video`, `creative_generate_speech`, `creative_edit_image`, `creative_list_voices`, `creative_create_flow`, `creative_get_flow_run_status`): jedna generacja = jedno wywołanie; potem polluj status co `poll_after_seconds`. Gdy jedna generacja zasila drugą (lektor, lipsync), najpierw `creative_create_flow` i podawaj wszędzie ten sam `flow_id`.
- **API/SDK** (`references/api-snippets.md`): lektor, muzyka, SFX skryptem – szybkie i powtarzalne.
- **UI Studio w przeglądarce**: montaż, eksport (Eksportuj → Historia → Pobierz). Wiele agentów w jednym Chrome: każdy we własnej karcie.

## Manifest (obowiązkowy po każdym etapie)
Zapisuj w `ztt-film/production/manifest-<etap>.md`: nazwa robocza (`VO_03`, `S07A`), gdzie leży w ElevenLabs (folder Zasoby / fragment prompta), wybrany take ★, model i ustawienia, koszt, ocena jakości, uwagi. Dzięki temu kolejna sesja nie dubluje pracy (teaser tracił na tym kredyty i tokeny).

## Lekcje z teasera „Licencja na zysk"
- Bohater „podobny, ale nie Dorian" – przyczyną był łańcuch AI→AI; naprawa = awatar z 4 prawdziwych zdjęć + ocena na pełnym 4K.
- Emblemat na czapce w AI-wideo jest niestabilny: trzymaj go małym, bez zbliżeń; poprawki Kling Edit (1080p, ok. 13,8 tys. kr./8 s).
- Zegarek zawsze na lewym nadgarstku; uważaj na odbicie poziome klipów.
- Zmiana stroju w jednym ujęciu = morf; rozbij na dwa.
- Tekst/ekrany generowane przez model są nieczytelne – nakładaj w montażu.
- Podgląd WebGL w niektórych środowiskach jest czarny – oceniaj kompozycję na eksporcie.
