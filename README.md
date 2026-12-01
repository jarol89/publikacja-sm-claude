# publikacja-sm — publikowanie filmów w social mediach z Claude

Skill dla Claude, który publikuje gotowe filmy na **YouTube, Instagramie, Facebooku i wizytówce firmy w Google**. Wrzucasz film do folderu na Dysku Google i piszesz „publikuj na SM”. Claude:

1. bierze najnowszy film z folderu,
2. ogląda go (klatki, mowa, proporcje obrazu) i dobiera formaty, np. pion → rolki i Shorts,
3. robi miniatury z najlepszej klatki z nałożonym tytułem,
4. pisze osobne opisy pod każdą platformę, w stylu portfolio („Zrealizowaliśmy dla…”) albo promocji własnej marki,
5. **pokazuje wszystko do akceptacji**,
6. po Twoim „ok” publikuje przez Metricool i podaje linki do postów.

Bez Twojej akceptacji nic nie zostanie opublikowane.

## Czego potrzebujesz

| Co | Po co |
|---|---|
| Konto [Metricool](https://metricool.com) z podłączonymi profilami (YouTube, Instagram firmowy lub twórcy, fanpage FB, opcjonalnie wizytówka Google) | Przez Metricool idzie publikacja |
| Konektor **Metricool** w Claude | Claude wysyła posty |
| Konektor **Google Drive** w Claude | Claude znajduje film i wgrywa miniatury |
| Folder na Dysku Google, domyślnie „Do publikacji SM”, udostępniony jako **„Każdy, kto ma link”** | Metricool pobiera z niego pliki |

### Ważne o planie darmowym Metricool
- Limit wynosi **20 postów w miesiącu**, a każda sieć to osobny post. Jeden film na 4 platformy zużywa 4 posty.
- Integracja Metricool z Google Drive jest tylko w planach płatnych. Skill obchodzi to, podając bezpośredni publiczny link do pliku. Przy bardzo dużych plikach Google może zamiast filmu pokazać stronę z ostrzeżeniem antywirusowym. Wtedy użyj Dropboxa albo planu płatnego.
- Wszystko, co wrzucisz do folderu, jest dostępne dla każdego, kto ma link. Nie trzymaj tam materiałów, które nie powinny jeszcze wyjść.
- Własne miniatury na YouTube działają tylko na kanale zweryfikowanym numerem telefonu: [youtube.com/verify](https://www.youtube.com/verify).

## Instalacja

### Claude (web, desktop, aplikacja)
1. Pobierz plik [`publikacja-sm.zip`](https://github.com/jarol89/publikacja-sm-claude/releases/latest/download/publikacja-sm.zip) z zakładki **Releases**. Buduje się automatycznie przy każdej zmianie skilla.
2. W Claude wejdź w **Customize → Skills**, kliknij **„+”**, potem **„Upload a skill”** i wybierz plik ZIP.
3. Podłącz konektory **Metricool** i **Google Drive**.

### Claude Code
```
/plugin marketplace add jarol89/publikacja-sm-claude
/plugin install publikacja-sm@publikacja-sm
```

## Konfiguracja (opcjonalnie)

Skill przy pierwszym użyciu sam ustala markę w Metricool i folder na Dysku, a o resztę zapyta. Jeśli nie chcesz odpowiadać za każdym razem, uzupełnij sekcję **Konfiguracja** w `SKILL.md` i wgraj skill ponownie:

```
FOLDER_NA_DYSKU: Do publikacji SM
NAZWA_FIRMY: Twoja Firma
STRONA_WWW: twojafirma.pl
STYL_OPISOW: portfolio        # albo: marka
SIECI: wszystkie podłączone
WIZYTOWKA_GOOGLE: aktualnosc  # albo: galeria, pomijaj
```

## Użycie

1. Wyeksportuj film do folderu „Do publikacji SM” na Dysku.
2. Napisz do Claude: **„publikuj na SM”**. Możesz dodać kontekst, np. „to film dla pizzerii X, pokaż ujęcia z drona”.
3. Sprawdź miniatury i opisy, popraw je, jeśli chcesz, i napisz „ok”.

## Uwagi

Projekt nie jest powiązany z Metricool, Google, Meta ani Anthropic. Publikujesz na własnych kontach i na własną odpowiedzialność.
