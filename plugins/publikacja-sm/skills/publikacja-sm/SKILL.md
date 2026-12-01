---
name: publikacja-sm
description: Publikuje gotowe filmy na YouTube, Instagramie, Facebooku i wizytówce Google przez Metricool, z opisami pisanymi pod każdą platformę i miniaturami z tytułem. Użyj, gdy użytkownik pisze „publikuj na SM”, „wrzuć na socjale” lub „opublikuj film”.
---

# Publikacja filmów na SM (YouTube, Instagram, Facebook, wizytówka Google)

Użytkownik pisze „publikuj na SM”. Ty bierzesz gotowy film z folderu na Dysku Google, robisz miniatury, piszesz opisy pod każdą platformę i po jego akceptacji publikujesz przez Metricool. Rozmawiaj w języku użytkownika.

## Wymagania

- Konektor **Metricool Social Media Management** z podłączoną marką i profilami.
- Konektor **Google Drive**.
- Na Dysku folder na gotowe filmy, udostępniony jako „Każdy, kto ma link”. Domyślnie nazywa się „Do publikacji SM”.

Jeśli brakuje któregoś konektora, powiedz, którego, i zatrzymaj się.

## Konfiguracja

Użytkownik może wpisać tu swoje dane i wgrać skill ponownie. Puste pola ustalasz sam przy każdym użyciu, jak opisano w kroku 0.

```
FOLDER_NA_DYSKU: Do publikacji SM
NAZWA_FIRMY:
STRONA_WWW:
STYL_OPISOW: portfolio   # portfolio = „Zrealizowaliśmy dla…”; marka = promocja własnej firmy
SIECI: wszystkie podłączone   # albo np. youtube, instagram, facebook, gmb
WIZYTOWKA_GOOGLE: aktualnosc   # aktualnosc | galeria | pomijaj
```

## Kroki

### 0. Ustal konfigurację
- Wywołaj `getBrandSettings`. Jeśli jest jedna marka, użyj jej `id` jako `blogId` i jej strefy czasowej. Jeśli jest kilka, zapytaj, której użyć. Z `networksData` odczytaj, które sieci są podłączone.
- Znajdź folder na Dysku: `title = '<FOLDER_NA_DYSKU>' and mimeType = 'application/vnd.google-apps.folder'`. Jeśli go nie ma, poproś użytkownika, żeby go założył i udostępnił przez link.
- Jeśli `NAZWA_FIRMY`, `STRONA_WWW` albo `STYL_OPISOW` są puste, a nie znasz ich z rozmowy ani z pamięci, zapytaj raz, w jednej wiadomości.
- Jeśli masz dostęp do pamięci, zapisz ustalone wartości, żeby nie pytać ponownie.

### 1. Znajdź film
Szukaj w folderze: `parentId = '<ID_FOLDERU>' and mimeType contains 'video/'`, sortuj po `modifiedTime desc`. Domyślnie bierz najnowszy plik. Jeśli jest kilka nowych i nie wiadomo, o który chodzi, zapytaj, podając nazwy.

### 2. Ustal temat i klienta
- Ustal, czego dotyczy film i, w stylu portfolio, dla kogo powstał. Korzystaj z rozmowy, nazwy pliku i pamięci.
- Jeśli nic nie wiesz o kliencie, zapytaj, czym się zajmuje. Możesz przejrzeć jego stronę, żeby dobrze nazwać ofertę.

### 3. Zrozum film
- Jeśli film był montowany w tej rozmowie w Premiere Pro, użyj projektu: napisy, markery, struktura sekwencji.
- W przeciwnym razie pobierz plik. Użyj `ffprobe` do odczytania długości i proporcji, a `ffmpeg` do wyciągnięcia 8–12 klatek, które obejrzysz. Jeśli ktoś mówi, spisz mowę (np. whisper) i weź z niej konkrety.
- Proporcje decydują o formatach:
  - **9:16** → Instagram REEL, Facebook REEL, YouTube `short`.
  - **16:9** → YouTube `video`, Facebook POST z wideo, Instagram REEL.

### 4. Zrób miniatury (grafika z tytułem na klatce)
- Wybierz najlepszą klatkę: ostrą, bez rozmycia ruchu, z wyraźnym głównym motywem. Zapamiętaj jej czas w milisekundach jako zapas.
- Nałóż krótki tytuł: 2–5 słów, duża i gruba czcionka, z cieniem lub obrysem, czytelny na telefonie. Zrób to w Pythonie (Pillow) albo w Photoshopie, jeśli jest podłączony.
- Formaty:
  - **YouTube (film poziomy):** 1280×720 JPG, poniżej 2 MB.
  - **Rolki i Shorts (pion):** 1080×1920 JPG. Tekst trzymaj w środkowej części kadru, bo siatka profilu na Instagramie przycina górę i dół.
- Wgraj miniatury do folderu przez `create_file` z `disableConversionToGoogleType: true`.
- Miniaturę podajesz w `videoThumbnailUrl` tylko przy: Instagram REEL, Facebook POST/REEL, YouTube video/short. Nigdy przy wizytówce Google, bo wtedy Metricool odrzuca całe zgłoszenie.
- Na YouTube własna miniatura pokaże się tylko na kanale zweryfikowanym numerem telefonu.

### 5. Napisz opisy
- **Styl portfolio:** „Zrealizowaliśmy dla…”. Co powstało, dla kogo, czym zajmuje się klient, jak było kręcone.
- **Styl marka:** opisy promujące własną ofertę firmy.
- W obu stylach trzymaj się konkretów. Sprzęt i technikę wymieniaj tylko wtedy, gdy wynikają z filmu albo od użytkownika. Bez pustych przymiotników („niesamowity”, „wyjątkowy”).
- **Myślniki:** w tytułach, opisach, tagach i tekście na miniaturach nigdy nie używaj długich myślników (— ani –). Zamiast nich zawsze wstawiaj krótki znak `-`. Przed pokazaniem tekstów użytkownikowi sprawdź, czy nie zostały żadne długie myślniki.

Opisy pod platformy:
- **YouTube:** tytuł do około 70 znaków. Opis w 2–3 akapitach pod wyszukiwarkę, z linkiem do `STRONA_WWW`. Od 5 do 10 tagów. `madeForKids: false`, chyba że użytkownik powie inaczej.
- **Instagram:** mocne pierwsze zdanie, potem 2–4 zdania. Na końcu 5–10 trafnych hashtagów. Hashtagów lokalnych używaj tylko wtedy, gdy znasz lokalizację.
- **Facebook:** 2–4 zdania, bardziej informacyjnie, z linkiem do strony.
- **Wizytówka Google:**
  - `aktualnosc` (`gmbData.type: "publication"`): 2–4 zdania, maksymalnie 1500 znaków. Dodaj link do filmu na YouTube, jeśli już jest dostępny, a jeśli nie, do strony. Spróbuj dołączyć poziomą miniaturę w `media`. Jeśli Metricool ją odrzuci, opublikuj sam tekst.
  - `galeria` (`gmbData.type: "photo"`): sam film, bez tekstu.

### 6. Akceptacja, zawsze przed publikacją
Pokaż użytkownikowi w jednej wiadomości:
- miniatury, wysłane jako pliki,
- który plik wideo,
- na które platformy i w jakim formacie,
- termin publikacji (domyślnie „za kilka minut”),
- tytuł i opisy dla każdej platformy,
- ustawienie prywatności na YouTube (domyślnie publiczny),
- w stylu portfolio: pytanie, czy oznaczyć klienta na Instagramie jako współtwórcę (pole `collaborators`),
- ile postów zużyje publikacja. Na planie Free Metricool limit to 20 postów w miesiącu, a każda sieć to osobny post.

Nie publikuj bez wyraźnego „ok”. Jeśli użytkownik poprawi tekst albo miniaturę, wstaw jego wersję.

### 7. Publikacja
- Wideo i miniatury podawaj jako bezpośredni link z Dysku: `https://drive.google.com/uc?export=download&id=<ID_PLIKU>`. Na planie Free Metricool nie ma integracji z Dyskiem, więc działa tylko publiczny link.
- Dla każdej sieci wywołaj osobno `createScheduledPost`, bo każda ma inny tekst. Data nie może być w przeszłości. Podawaj ją w strefie czasowej marki.
- Kolejność: najpierw YouTube, Instagram i Facebook. Wizytówkę Google publikuj na końcu, żeby wstawić do niej link do filmu na YouTube.
- Jeśli Metricool odrzuci wideo, nie próbuj w kółko. Przy dużych plikach Google zamiast filmu pokazuje stronę z ostrzeżeniem antywirusowym. Powiedz o tym i zaproponuj Dropbox, który Metricool pobiera sam, albo płatny plan Metricool z integracją Dysku.
- Jeśli Metricool odrzuci miniaturę, powiedz o tym i użyj `videoCoverMilliseconds` z czasem wybranej klatki.

### 8. Potwierdzenie
Sprawdź wpisy przez `getScheduledPosts`. Podaj użytkownikowi linki `plannerUrl` i, jeśli to możliwe, liczbę postów, które zostały z limitu w tym miesiącu.

### 9. Pamięć o klientach
Jeśli użytkownik powiedział coś nowego o kliencie (branża, oferta, profile do oznaczania) i masz dostęp do pamięci, zapisz to, żeby przy następnym filmie nie pytać ponownie.
