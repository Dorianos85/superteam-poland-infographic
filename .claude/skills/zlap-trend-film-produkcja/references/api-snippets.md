# ElevenLabs API — sprawdzone wywołania (używane przy teaserze ZTT)

Wszędzie nagłówek `xi-api-key: proxy-injected` (proxy podstawia prawdziwy klucz; nigdy nie wklejaj klucza na czat).
Klucz musi mieć uprawnienia: `text_to_speech`, `voices_read`, Music, Sound Effects. Błąd `missing_permissions` = włącz uprawnienia
w elevenlabs.io → API keys (wartość klucza się nie zmienia). Błąd `api_key_id_used_as_api_key` = wklejono ID klucza zamiast `sk_…`.

## Znajdź klon Doriana
```bash
curl -sS "https://api.elevenlabs.io/v2/voices?voice_type=personal&page_size=30" -H "xi-api-key: proxy-injected"
# oczekiwane: ADCIBDDMDpyKxIQX0m8Y | Dorian's Telegram | cloned | pl
```

## Lektor (Eleven v3 + audio tagi)
```bash
curl -sS -o VO_01.mp3 -X POST \
  "https://api.elevenlabs.io/v1/text-to-speech/ADCIBDDMDpyKxIQX0m8Y?output_format=mp3_44100_128" \
  -H "xi-api-key: proxy-injected" -H "Content-Type: application/json" \
  -d '{"text":"[whispers] Są miejsca... do których nie dociera nic.","model_id":"eleven_v3","voice_settings":{"stability":0.5,"similarity_boost":0.8}}'
```
Każda linia osobno; nazewnictwo `VO_03_wykres_t2.mp3`. Sprawdzaj `file VO_*.mp3` (błąd zwraca JSON zamiast audio).

## Muzyka (instrumental)
```bash
curl -sS -o music.mp3 -X POST "https://api.elevenlabs.io/v1/music?output_format=mp3_44100_128" \
  -H "xi-api-key: proxy-injected" -H "Content-Type: application/json" \
  -d '{"model_id":"music_v2_5","music_length_ms":76000,"force_instrumental":true,"prompt":"<opis ze strukturą pod timecode>"}'
```
Długość 3–600 s. Uruchamiaj w tle (trwa dłużej).

## Dźwięk alertu / SFX
```bash
curl -sS -o alert_ztt.mp3 -X POST "https://api.elevenlabs.io/v1/sound-generation?output_format=mp3_44100_128" \
  -H "xi-api-key: proxy-injected" -H "Content-Type: application/json" \
  -d '{"text":"sleek metallic click like a weapon being cocked plus a single digital market-ticker chime, under one second","duration_seconds":0.9,"prompt_influence":0.5}'
```

## Podgląd montażu lokalnie (ffmpeg)
Ujęcia → `concat`; lektor z `adelay` na timecode; muzyka z `sidechaincompress` pod lektorem; `loudnorm=I=-14:TP=-1.0`.
To tylko szkic/podgląd – master składamy w Studio ElevenLabs.
