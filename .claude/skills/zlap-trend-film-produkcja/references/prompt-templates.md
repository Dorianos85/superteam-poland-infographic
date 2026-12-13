# Szablony promptów — filmy złaptrend.com

## Wzór promptu (kolejność ma znaczenie)
1. **Styl** sceny (np. „cinematic spy-thriller, 35mm, anamorphic flares").
2. **Obiekt główny** + dokładny opis (kto, w co ubrany, co robi).
3. **Przedmioty i otoczenie**, każdy z krótkim opisem.
4. **Negatyw** (czego nie chcemy: tekst, logotypy).
5. **Kontekst i detale** nadające unikalność (światło, pora dnia, ruch kamery).

Wideo (image-to-video): tylko akcja + kamera, np. `slow push-in, he raises his left wrist, the watch glows green`. Dla end frame dopisz, skąd wchodzi nowy element.

## STYLE BLOCK ZTT `{STYLE}`
```
cinematic spy-thriller look, 35mm film grain, anamorphic lens flares, deep blacks with gold and emerald
green accents and neon cyan city light, high contrast low-key lighting, luxurious and mysterious mood
```

## CHARACTER BLOCK — Dorian `{DORIAN}`
```
the man from the reference images (keep his exact face: light blue-grey eyes slightly wide-set, short
dark brown wavy hair, wide oval face with full cheeks, straight fairly wide nose, narrow lips with a
slightly asymmetric half-smile, light stubble, light skin), around 40 years old, matte black baseball
cap with a small embroidered glowing green-cyan DORIANOS emblem on the front, impeccably tailored black
tuxedo with black bow tie, crisp white shirt, luxury steel chronograph watch on his LEFT wrist, calm
confident posture
```
Twarz ukryta: dopisz `face mostly hidden — seen from behind, in silhouette, or framed below the eyes`.
Pełne odsłonięcie (tylko finał): `face fully revealed, composed slight knowing smile`.
NIE: kanciasta „modelowa" szczęka, wyostrzone kości policzkowe, odmłodzony wygląd.

## Kolory marki (grafika i UI)
Zieleń `#00FF88`, cyjan `#00D4FF`, złoto akcentowe, tło głęboka czerń. Napisy: wąski, elegancki sans, złoto na czerni.

## NEGATIVE BLOCK `{NEG}`
```
no readable text or captions, no brand logos, no Ferrari logo, no red cap, no headphones, no microphone,
no extra fingers, no distorted hands, no watermark
```

## UI terminala w kadrze
`sleek trading terminal UI with glowing green candlestick chart and alert notification, small "ZTT" letters only`.
Dłuższe napisy i liczby dodaj w montażu z nagrania ekranu.

## Przykład kompletnego promptu stopklatki (4K, 16:9)
```
{STYLE}. {DORIAN}, face mostly hidden, stands on a yacht deck at golden hour, palm trees on the horizon,
a smartphone on the table lights up with a sleek trading terminal UI, glowing green candlestick chart,
small "ZTT" letters. {NEG}.
```

## Przykład image-to-video (Seedance, start+end frame, 7 s)
```
Slow push-in. He glances at the glowing phone for one second, smiles slightly, turns back to the woman at
the railing. Calm, no sudden movements. Warm gold sunset light.
```
