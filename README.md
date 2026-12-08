# Notatnik-v2 — zadania 4.2 i 4.3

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

## Zadanie 4.3 — specyfikacja notatnika

Specyfikacja jest w [`specs/001-notatnik/spec.md`](specs/001-notatnik/spec.md). Zawiera sześć wymaganych części, a kryteria podają sytuację, oczekiwany wynik i sposób sprawdzenia. Używa formatu danych z decyzji 0001 (JSON). W pierwszej wersji kwestie migracji `notatki.md` i zachowania wobec uszkodzonego formatu zostały jawnie pozostawione do ustalenia. Spec i README przygotował asystent; nie są przedstawiane jako tekst napisany samodzielnie przez ucznia.

### Pięć zdań jako sprawdzalne kryteria

1. **Polskie znaki:** Kiedy zapiszę tytuł „Żółć” i treść „Zażółć gęślą jaźń”, to po ponownym uruchomieniu znaki nadal będą poprawne. **Sprawdzenie:** porównać tekst na liście z plikiem danych.
2. **Aktualna lista:** Kiedy zapiszę pięć notatek, to lista zawiera wszystkie pięć, najnowszą na górze. **Sprawdzenie:** porównać liczbę i kolejność z rekordami w pliku.
3. **Bezpieczny zapis:** Kiedy zapis się nie powiedzie, to program pokaże błąd, nie potwierdzi sukcesu i zachowa poprzednie notatki. **Sprawdzenie:** wywołać błąd zapisu po zapisaniu istniejącej notatki i porównać listę oraz plik przed i po.
4. **Pusta notatka:** Kiedy tytuł albo treść jest pusta lub zawiera tylko białe znaki, to wpis nie zostanie zapisany. **Sprawdzenie:** wypróbować oba puste pola osobno i potwierdzić brak zmiany listy oraz pliku. Zdecydowano jawnie, że brak któregokolwiek pola oznacza pustą notatkę.
5. **Po ponownym uruchomieniu:** Kiedy zapiszę notatkę i uruchomię program ponownie, to wpis nadal jest na liście z tym samym tytułem i treścią. **Sprawdzenie:** porównać listę oraz plik danych przed zamknięciem i po ponownym uruchomieniu.

### Rozsortowanie promptu z pokazu

Klasyfikacja opiera się na promptcie `Fiszki` z lekcji [Budowa aplikacji z agentem](https://ttcmd.vercel.app/moduly/02-warsztat/na-zywo-agent-buduje-aplikacje); opisuje rodzaj treści, nie twierdzi, że w pokazie faktycznie zapisano te informacje w osobnych plikach.

| Część promptu | Docelowy plik | Co do niego należy |
|---|---|---|
| Nazwa „Fiszki”, aplikacja do nauki słownictwa; tworzenie i kasowanie zestawów; dodawanie, edycja i usuwanie kart; przebieg powtórki i ocena odpowiedzi; interwały; zachowanie danych między uruchomieniami; liczba zestawów startowych | `spec.md` | Cel, zakres i zachowania produktu. |
| C#/.NET 8, WPF, Windows; nazwa projektu i katalog roboczy; zakaz dodatkowych pakietów bez uzasadnienia | `plan.md` | Ograniczenia technologiczne i wykonawcze (wymóg pakietu jest warunkowy). |
| „Nie zadawaj pytań”; przy niedookreśleniu zapisuj wybór i odrzuconą alternatywę w `DECISIONS.md`; koniec pracy po poprawnym `dotnet build` i uruchomieniu `dotnet run` | `tasks.md` | Sposób postępowania, ślad decyzji i sprawdzalna bramka końca. |
| Brak zdań o niezmiennych zasadach prywatności, bezpieczeństwa czy granic produktu | `konstytucja.md` | Prompt nie dostarczał treści konstytucji; nie wolno dopisywać jej wstecz jako cytatu. |

Prompt nie miał wcale konstytucji, więc format danych, algorytm powtórek, struktura i wygląd zostały pozostawione jako decyzje agentów — kursowy opis mówi, że uzasadnienia trafiły do trzech plików `DECISIONS.md`, ale ich kopie nie są dostępne w tym repozytorium i nie przypisuję im niezweryfikowanych szczegółów.

### Przegląd specyfikacji

Pierwsza wersja specyfikacji jest w commicie `678f020`. Świeży czytelnik otrzymał wyłącznie konstytucję i specyfikację; kompletny raport z przewidywanymi plikami, szczegółami do planu i pytaniami jest w [`specs/001-notatnik/review.md`](specs/001-notatnik/review.md). Po recenzji doprecyzowano format i lokalizację danych jako kontrakt dla użytkownika; dalsze otwarte decyzje zamknięto przed planowaniem, zgodnie z lekcją 4e.

### Domknięcie specyfikacji przed planem

Otwarte kwestie z sekcji „Do ustalenia” rozstrzygnięto w [`decyzje/0002-ochrona-i-migracja-danych.md`](decyzje/0002-ochrona-i-migracja-danych.md), [`decyzje/0003-czas-i-kolejnosc-notatek.md`](decyzje/0003-czas-i-kolejnosc-notatek.md) i [`decyzje/0004-reguly-wprowadzania-notatek.md`](decyzje/0004-reguly-wprowadzania-notatek.md). Sekcja „Do ustalenia” jest teraz pusta: specyfikacja określa migrację, obsługę błędnych danych, czas, białe znaki, limity, duplikaty oraz zachowanie formularza i testów. Repozytorium jest gotowe do utworzenia planu w świeżej sesji; planu ani kodu jeszcze nie dodano. Zgłoszenie zadania 4.3 formularzem dla nauczyciela zostało wysłane.

## Zadanie 4.4

Nie znaleziono zadania 4.4 na sprawdzonym indeksie kursu. Nie dopisano treści na podstawie przypuszczeń i nie wysłano formularza.
