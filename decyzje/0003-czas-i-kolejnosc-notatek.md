# 0003 — Czas i kolejność notatek

## Kontekst

Decyzja 0001 ustala, że `CreatedAt` jest czasem UTC, a nowy wpis trafia na początek tablicy. Specyfikacja musi jednoznacznie opisać serializację, widok daty i kolejność wpisów o takim samym czasie.

## Decyzja

`CreatedAt` zapisujemy jako UTC w ISO 8601 z końcowym `Z`, w pliku UTF-8. Na liście pokazujemy czas przeliczony na lokalną strefę urządzenia w formacie `dd.MM.yyyy HH:mm`. Notatki sortujemy malejąco po czasie utworzenia; przy równych znacznikach zachowujemy kolejność tablicy JSON, w której później dodany wpis jest pierwszy.

## Odrzucone

- Wyświetlanie zawsze w UTC — jest mniej naturalne dla osobistej aplikacji niż lokalny czas urządzenia.
- Użycie samego czasu do rozstrzygania remisów — dwa wpisy mogą powstać w tej samej rozdzielczości zegara, więc wynik sortowania byłby nieokreślony.

## Skutki

- Plik ma jednoznaczny, przenośny zapis czasu; widok pozostaje dostosowany do strefy użytkownika.
- Przy zmianie strefy wyświetlana godzina może się zmienić, ale czas UTC i kolejność notatek pozostają stabilne.
- Przy równych czasach źródłem kolejności jest pozycja w tablicy, a nie dodatkowe pole techniczne.
