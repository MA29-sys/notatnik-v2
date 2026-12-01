# Przegląd pierwszej wersji specyfikacji

## Zakres przeglądu

Niezależny czytelnik dostał wyłącznie `konstytucja.md` i pierwszą wersję `spec.md`, bez kodu, planu ani ADR. Poniższe uwagi opisują tę wersję; elementy, które doprecyzowano po przeglądzie, są oznaczone w sekcji „Zmiany po przeglądzie”. Proponowane nazwy plików są ilustracyjne, a nie zalecaną architekturą.

## Pliki, które czytelnik przewidywałby do utworzenia

- `src/models/Note.*` — model notatki: tytuł, treść i czas utworzenia.
- `src/services/NoteStorage.*` — odczyt i zapis danych lokalnych.
- `src/services/NoteRepository.*` — lista notatek, walidacja i kolejność.
- `src/ui/MainWindow.*` — formularz dodawania i lista notatek.
- `src/ui/PolishMessages.*` — komunikaty sukcesu i błędów.
- `src/app.*` — inicjalizacja programu i połączenie warstw.
- `src/config/DataLocation.*` — lokalizacja i nazwa pliku danych.
- `tests/NoteValidation.*` — testy pustych tytułów i treści.
- `tests/NoteStorage.*` — testy trwałości, zapisu, błędów i pierwszego uruchomienia.
- `tests/NetworkIsolation.*` — test braku połączeń sieciowych, jeśli środowisko testowe to umożliwia.
- `testdata/` — wyłącznie izolowane, tymczasowe katalogi i dane testowe.

Czytelnik nie znał języka ani stosu technologicznego, więc rozszerzenia i nazwy plików są jedynie przykładami. Specyfikacja nie powinna narzucać tych plików.

## Szczegóły do planu lub dalszych decyzji

Czytelnik wskazał następujące szczegóły niewynikające z pierwszej wersji specyfikacji. Nie wszystkie są wymaganiami produktu; szczegóły testowania i implementacji można rozstrzygnąć w planie:

- Konkretna lokalizacja i nazwa pliku danych.
- Schemat JSON, kodowanie pliku i sposób obsługi BOM.
- Język, platforma i technologia interfejsu nie wynikają ze specyfikacji i nie powinny być założone przez czytelnika.
- Reprezentacja daty, strefa czasowa, sortowanie i format wyświetlania.
- Zachowanie przy równych znacznikach czasu oraz wybór między czasem utworzenia a czasem udanego zapisu.
- Schemat pustego pliku i głównej struktury JSON, kolejność pól; zgodność z przyszłymi schematami.
- Strategia atomowego zapisu, plik tymczasowy, kopia zapasowa i odzysk po awarii.
- Odczyt i synchronizacja przy równoczesnych zapisach.
- Czy zapis dopisuje rekord, czy zastępuje całą zawartość pliku.
- Dokładne polskie komunikaty oraz zachowanie przy braku katalogu i błędach systemu plików.
- Przycinanie tytułu i treści, zachowanie białych znaków oraz limity długości.
- Biblioteka UI, kontrolki, prezentacja daty i treści oraz odświeżanie listy.
- Możliwość wyboru katalogu danych.
- Sposób niezawodnego wywoływania błędów zapisu w testach.
- Czy test porównuje UI, plik, wynik procesu, czy stan w pamięci.
- Obsługa niepoprawnego JSON-u, nieznanego schematu, nieobsługiwanych rekordów i zachowanie danych przy błędzie.
- Migracja z `notatki.md` z wersji 3.2, kopia danych i zachowanie istniejącego pliku.
- Konfiguracja odseparowana dla testów i produkcji.
- Ograniczenia długości pól i nazwy pliku.
- Sposób weryfikacji braku ruchu sieciowego, z rozróżnieniem ruchu aplikacji i systemu.
- Testy powinny być izolowane od katalogu danych użytkownika.
- Możliwe konsekwencje zależności i architektury dla zasady braku sieci.

## Pytania bez odpowiedzi wskazane w pierwszej wersji

Poniższa lista zachowuje wszystkie pytania recenzenta. To zapis stanu pierwszej wersji, a nie twierdzenie, że każde pytanie musi pozostać otwarte po wprowadzeniu zmian.

1. Jaki dokładnie schemat i format JSON wynika z decyzji 0001?
2. Gdzie ma znajdować się plik danych i jak ma się nazywać?
3. Czy użytkownik może zmienić katalog danych?
4. Czy `notatki.md` z wersji 3.2 należy zmigrować do JSON?
5. Co zrobić z niepoprawnym JSON-em: zablokować zapis, zaoferować kopię, naprawić go czy pozwolić jawnie zacząć od pustej listy?
6. Co zrobić z poprawnym JSON-em o nieznanym schemacie lub nieobsługiwanych rekordach?
7. Czy pusta lista po błędnym odczycie jest dozwolona, czy trzeba ją jawnie zgłosić i chronić dane przed zastąpieniem?
8. Czy białe znaki oznaczają tylko spację i tabulator, czy wszystkie znaki Unicode White_Space?
9. Czy tytuł i treść należy przycinać przed porównaniem i zapisem?
10. Czy zachować białe znaki na początku i końcu treści?
11. Czy obowiązuje limit długości lub rozmiaru notatki?
12. Jaki jest dokładny format czasu utworzenia?
13. Jakiej strefy czasowej używać i jak przeliczać czas?
14. Jak wyświetlać datę na liście?
15. Czy sortowanie opiera się na czasie utworzenia, czy wyłącznie na kolejności zapisu?
16. Co zrobić, gdy dwa rekordy mają identyczny czas?
17. Czy istniejące rekordy są chronione przed podmianą po nieudanym zapisie?
18. Czy błąd zapisu może doprowadzić do częściowego dopisania rekordów?
19. Jak program komunikuje błędy odczytu, zapisu i brak katalogu?
20. Czy komunikaty błędów mają dokładną treść i czy informują o ryzyku utraty danych?
21. Czy po udanym zapisie formularz powinien zostać wyczyszczony?
22. Czy kolejne zapisy zachowują poprzednie wpisy i czy przycisk zapisu jest domyślną akcją?
23. Czy lista ma być pełna i posortowana zaraz po uruchomieniu?
24. Czy po błędzie zapisu UI może pokazać jednocześnie błąd i potwierdzenie sukcesu?
25. Jak potwierdzić, że zapis nastąpił zarówno w pamięci, jak i na dysku?
26. Czy pierwsze uruchomienie tworzy pusty plik, czy plik powstaje dopiero po poprawnym zapisie?
27. Jak testy kontrolują ścieżkę danych i błędy bez zapisu do katalogu użytkownika?
28. Jak sprawdzić brak ruchu sieciowego, gdy standardowe biblioteki mogą inicjować inne usługi?
29. Czy istnieje wymagane minimalne środowisko lub ramy testowe, których nie określają K1–K7?
30. Czy duplikaty tytułów lub identycznej treści są dozwolone i mają tworzyć osobne wpisy?
31. Jak zachować dane, jeśli plik jest nieczytelny, a jednocześnie przeprowadzić próbę zapisu?
32. Czy lista pokazuje pełną treść każdego wpisu od razu, czy użytkownik wybiera wpis do podglądu?
33. Jak ma być przedstawiana data: jako kolumna, pozycja na liście czy szczegóły?
34. Jeśli `notatki.md` nie jest migrowany, czy stary plik pozostaje nietknięty i nieużywany?

## Zmiany po przeglądzie

- Specyfikacja zawiera teraz jawne położenie pliku, format tablicy JSON, nazwy pól i UTC. Są to fakty z ADR 0001, istotne dla danych użytkownika, a nie architektura kodu.
- Kryteria odwołują się bezpośrednio do `notatki.json`, żeby dało się sprawdzić oczekiwany rezultat.
- Pytania nadal nierozstrzygnięte dotyczące migracji, błędnych danych, serializacji i prezentacji daty, białych znaków, limitów, remisów czasu, zachowania formularza, duplikatów, testów błędów i weryfikacji braku sieci pozostają w sekcji „Do ustalenia” specyfikacji.
- Nazwy i podział plików kodu, biblioteki UI, strategia atomowego zapisu, mechanizmy synchronizacji i szczegóły izolacji testów są materiałem do planu, nie do specyfikacji.
- Nie wprowadzono decyzji na podstawie brakujących plików ani nie dopisano implementacji. Formularza do nauczyciela nie wysłano.
