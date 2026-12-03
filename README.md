# Logopedia

Prototyp aplikacji webowej z ćwiczeniami logopedycznymi dla dzieci w wieku 6–8 lat (język polski).

## Uruchomienie lokalne

Potrzebny jest lokalny serwer HTTP:

```bash
python3 -m http.server 8000
```

Następnie otwórz http://localhost:8000

## Struktura

- `index.html` – cała aplikacja (HTML, CSS, JavaScript)
- `audio/` – nagrania lektora
- `ex/`, `st/`, `ui/` – ilustracje ćwiczeń, naklejki, elementy interfejsu
- `packs/` – obrazki do słów i zdań, spakowane w plikach JSON
