# Notatnik-v2 — zadanie 4.2

To repozytorium zaczęło się od konstytucji i pierwszego zapisu decyzji, bez projektu aplikacji i bez kodu. Pierwszy commit zawierał wyłącznie `konstytucja.md` i `decyzje/0001-format-pliku-notatek.md`. Dokumenty przygotował asystent na prośbę użytkownika o samodzielne opracowanie treści; historyczne fakty o notatniku z Budowy 2 sprawdzono w historii repozytorium 3.2, a uzasadnienie alternatyw w ADR jest jawnie oznaczoną rekonstrukcją.

## Rozsortowanie dwunastu zdań

Przyporządkowanie wskazuje, gdzie zdanie powinno być zapisane, nie potwierdza automatycznie, że jest prawdziwe dla istniejącej aplikacji.

| # | Zdanie | Miejsce | Uzasadnienie / zastrzeżenie |
|---|---|---|---|
| 1 | Metoda nie może być dłuższa niż dwadzieścia linii. | Reguły projektu (`AGENTS.md`) | Ogranicza sposób pisania kodu, niezależnie od funkcji. |
| 2 | Program nie wymaga połączenia z internetem. | Konstytucja **albo** specyfikacja | Dwuznaczne: konstytucja, jeśli to niezmienny zakaz sieci dla całego produktu; specyfikacja, jeśli dotyczy tylko zakresu konkretnej wersji. W konstytucji tego repo wybrano mocniejszy wariant lokalny. |
| 3 | Kiedy tytuł notatki jest pusty, przycisk zapisu jest nieaktywny. | Specyfikacja | Opisuje sprawdzalne zachowanie interfejsu. |
| 4 | Wybraliśmy Markdown zamiast JSON, bo plik ma być czytelny w edytorze. | Zapis decyzji (ADR) | Zdanie zawiera wybór i powód. Nie jest jednak prawdziwym opisem pierwszego notatnika z Budowy 2: historia pokazuje JSON. |
| 5 | Program jest dla jednej osoby na jednym komputerze. | Specyfikacja **albo** konstytucja | Dwuznaczne: specyfikacja, gdy definiuje odbiorcę tej wersji; konstytucja, gdy ma ograniczać wszystkie przyszłe funkcje. W tej konstytucji potraktowano jednoosobowy charakter jako stałą granicę projektu. |
| 6 | Komunikaty o błędach są po polsku. | Specyfikacja | To widoczne zachowanie produktu; gdyby chodziło o regułę języka wszystkich interfejsów, można by ją umieścić w `AGENTS.md`. |
| 7 | Notatki sortujemy od najnowszej. | Specyfikacja | Określa kolejność prezentacji danych. |
| 8 | Nie zmieniaj plików, o które nie było prośby. | Reguły projektu (`AGENTS.md`) | Reguła pracy agenta, nie wymóg zachowania aplikacji. |
| 9 | Dane nigdy nie opuszczają komputera użytkownika. | Konstytucja | Niezmienny wymóg prywatności i granica architektury. |
| 10 | Wszystkie pliki w UTF-8. | Reguły projektu (`AGENTS.md`) | Określa konwencję plików projektu. |
| 11 | Program uruchamia się w mniej niż dwie sekundy. | Specyfikacja | Mierzalne kryterium jakości dla produktu. |
| 12 | Zrezygnowaliśmy z wyszukiwania w tej wersji, bo wydłużyłoby tydzień o drugi. | Zapis decyzji (ADR) | Utrwala zakres, powód rezygnacji i koszt odrzuconej możliwości. |

W repozytorium 4.2 pozostawiono wymagane dwa pliki konstytucji i decyzji oraz ten README; `AGENTS.md` jest tu nazwą kategorii reguł w ćwiczeniu, a nie dodanym plikiem.

## Weryfikacja dokumentów

1 grudnia 2026 r. sprawdzono strukturę plików i historię poleceniami PowerShell/Git: konstytucja ma 6 punktów, ADR zawiera cztery wymagane sekcje, tabela README ma 12 sklasyfikowanych zdań, oba niejednoznaczne zdania mają objaśnione warunki, a odnośnik Spec Kit ma datę sprawdzenia. Zweryfikowano też, że pierwszy commit `315c924` zawiera dokładnie dwa wymagane pliki, a aktualny commit zawiera tylko dokumentację i żadnego kodu. Wszystkie asercje przeszły; nie jest to dowód samodzielnego napisania dokumentów przez ucznia.

## Zasada z szablonu Spec Kit

Szablon konstytucji [GitHub Spec Kit](https://raw.githubusercontent.com/github/spec-kit/main/templates/constitution-template.md), sprawdzony **1 grudnia 2026 r.**, podaje przykład: „Every library exposes functionality via CLI”. Wymóg CLI byłby bez sensu dla tego notatnika jako aplikacji desktopowej z interfejsem graficznym: wymuszałby drugi, niepotrzebny sposób obsługi zamiast rozwiązywać potrzebę użytkownika.
