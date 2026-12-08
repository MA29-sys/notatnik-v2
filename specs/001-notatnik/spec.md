# 001 — Notatnik: zapis i przegląd notatek

## Cel

Jedna osoba może szybko zapisać krótką notatkę po polsku i wrócić do niej po ponownym uruchomieniu programu. Zapisane dane pozostają pod kontrolą użytkownika, są przechowywane lokalnie i nie są po cichu tracone.

## Dla kogo

Dla jednej osoby korzystającej z jednego komputera, która zapisuje krótkie notatki z tytułem i treścią. Interfejs oraz komunikaty są po polsku; notatki mogą zawierać polskie znaki.

## Co robi

1. Pozwala wpisać tytuł i treść notatki oraz jawnie zażądać zapisu.
2. Odrzuca notatkę, jeśli tytuł albo treść jest pusta lub składa się wyłącznie z białych znaków. Przed zapisem usuwa białe znaki z początku i końca tytułu; treść zapisuje bez zmian.
3. Pokazuje zapisane notatki od najnowszej do najstarszej. Przy jednakowym czasie utworzenia zachowuje kolejność zapisu, z później dodaną notatką przed wcześniejszą.
4. Zachowuje notatki pomiędzy uruchomieniami i pozwala obejrzeć tytuł, datę oraz treść.
5. Zapisuje dane lokalnie w `%LocalAppData%\Notatnik\notatki.json`, jako tablicę obiektów JSON wybraną w decyzji 0001. Każdy rekord zawiera tytuł (`Title`), treść (`Content`) i czas utworzenia (`CreatedAt`) w formacie ISO 8601 UTC.
6. Informuje po polsku o powodzeniu zapisu lub o błędzie.
7. Po udanym zapisie czyści oba pola formularza; po nieudanym zachowuje ich zawartość.
8. Nie nakłada własnego limitu długości tytułu ani treści; ograniczeniem są dostępne zasoby urządzenia i systemu plików.

## Czego nie robi

- Nie synchronizuje danych z internetem ani z innym urządzeniem.
- Nie udostępnia notatek innym użytkownikom.
- Nie wyszukuje, nie filtruje, nie edytuje ani nie usuwa zapisanych notatek.
- Nie importuje ani nie zmienia istniejącego `notatki.md` z wersji 3.2.
- Nie zastępuje istniejących danych pustą listą ani nie pozwala ich nadpisać, gdy plik jest nieczytelny, ma nieznany schemat lub zapis kończy się błędem.

## Kryteria akceptacji

**K1 — Polskie znaki.** Kiedy użytkownik zapisze notatkę z tytułem „Żółć” i treścią „Zażółć gęślą jaźń”, to po zapisie i ponownym uruchomieniu oba pola nadal zawierają te same znaki. **Sprawdzenie:** zapisać wpis, uruchomić program ponownie i porównać tekst na liście z rekordem w `notatki.json`.

**K2 — Aktualna lista i kolejność.** Kiedy użytkownik zapisze pięć notatek, to lista zawiera wszystkie pięć, a ostatnio zapisana jest pierwsza; przy identycznym `CreatedAt` zachowuje kolejność rekordów w pliku. **Sprawdzenie:** porównać listę z pięcioma rekordami w `notatki.json`; dodatkowo wczytać dwa rekordy z tym samym czasem i sprawdzić, że ich kolejność na liście odpowiada kolejności w pliku.

**K3 — Bezpieczny zapis.** Kiedy zapis nie powiedzie się, to program pokazuje komunikat o błędzie, nie pokazuje sukcesu i zachowuje wcześniejsze wpisy oraz zawartość formularza. **Sprawdzenie:** w izolowanym profilu testowym przygotować istniejący wpis, wymusić błąd operacji zapisu w teście, a następnie porównać listę i bajty pliku przed i po nieudanej próbie. Test nie może używać ani zmieniać danych z profilu użytkownika.

**K4 — Walidacja pól.** Kiedy tytuł albo treść jest pusta lub zawiera wyłącznie białe znaki, to program nie zapisuje wpisu i informuje użytkownika po polsku, co trzeba uzupełnić. Kiedy poprawny tytuł ma białe znaki na początku lub końcu, to zapisany tytuł jest przycięty; białe znaki w treści pozostają bez zmian. **Sprawdzenie:** osobno wypróbować puste i białe znaki w obu polach, a następnie zapisać tytuł i treść z białymi znakami na brzegach; potwierdzić brak zmiany danych po odrzuceniu oraz opisane wartości po zapisie.

**K5 — Trwałość po restarcie.** Kiedy użytkownik zapisze notatkę, zamknie program i uruchomi go ponownie, to ta notatka nadal znajduje się na liście z niezmienionym tytułem i treścią. **Sprawdzenie:** porównać liczbę i zawartość wpisów listy z `notatki.json` przed zamknięciem i po ponownym uruchomieniu.

**K6 — Pierwsze uruchomienie.** Kiedy `notatki.json` jeszcze nie istnieje, to program uruchamia się bez błędu z pustą listą, a po pierwszym poprawnym zapisie tworzy plik zawierający tę notatkę. **Sprawdzenie:** uruchomić program przy braku `notatki.json`, sprawdzić pustą listę, zapisać wpis i otworzyć utworzony plik.

**K7 — Dane lokalne.** Kiedy użytkownik zapisuje lub przegląda notatki, to proces aplikacji nie otwiera połączeń sieciowych ani nie wysyła danych do usługi zewnętrznej. **Sprawdzenie:** przejrzeć zależności oraz wykonać przechwycenie ruchu przypisane do procesu aplikacji podczas zapisu i odczytu; ruch innych procesów systemu nie jest wynikiem tego testu.

**K8 — Uszkodzony lub nieznany format.** Kiedy `notatki.json` zawiera niepoprawny JSON albo nieznany schemat, to program pokazuje zrozumiały komunikat po polsku, nie przedstawia danych jako pustej listy i blokuje zapis do czasu naprawy pliku poza aplikacją. **Sprawdzenie:** w izolowanym profilu testowym podstawić plik z błędnym JSON-em, a potem plik z nieznanym schematem; w obu przypadkach porównać bajty pliku przed i po uruchomieniu oraz potwierdzić komunikat i brak możliwości zapisu.

**K9 — Brak migracji z wersji 3.2.** Kiedy w katalogu danych istnieje `notatki.md`, to program go nie importuje ani nie zmienia; dane JSON pozostają niezależne. **Sprawdzenie:** przed uruchomieniem zapisać sumę kontrolną `notatki.md`, uruchomić program i zapisać notatkę, a następnie potwierdzić niezmienioną sumę oraz brak zaimportowanych wpisów.

**K10 — Czas utworzenia.** Kiedy program zapisuje notatkę, to `CreatedAt` w JSON-ie jest czasem UTC w formacie ISO 8601 zakończonym `Z`, a data na liście jest pokazana w lokalnej strefie czasowej jako `dd.MM.yyyy HH:mm`. **Sprawdzenie:** porównać wartość z pliku z czasem UTC oraz widok listy z jego konwersją do lokalnej strefy.

**K11 — Duplikaty.** Kiedy użytkownik zapisze dwie notatki o identycznym tytule i treści, to obie pozostają osobnymi wpisami. **Sprawdzenie:** porównać liczbę elementów listy i rekordów w pliku po obu zapisach.

## Do ustalenia

Brak. Otwarte kwestie z przeglądu rozstrzygnięto w tej specyfikacji i decyzjach 0002–0004; szczegóły implementacji oraz plan testów powstaną na etapie planowania.
