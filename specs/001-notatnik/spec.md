# 001 — Notatnik: zapis i przegląd notatek

## Cel

Jedna osoba może szybko zapisać krótką notatkę po polsku i wrócić do niej po ponownym uruchomieniu programu. Zapisane dane pozostają pod kontrolą użytkownika, są przechowywane lokalnie i nie są po cichu tracone.

## Dla kogo

Dla jednej osoby korzystającej z jednego komputera, która zapisuje krótkie notatki z tytułem i treścią. Interfejs oraz komunikaty są po polsku; notatki mogą zawierać polskie znaki.

## Co robi

1. Pozwala wpisać tytuł i treść notatki oraz jawnie zażądać zapisu.
2. Odrzuca notatkę, jeśli tytuł albo treść jest pusta lub składa się wyłącznie z białych znaków.
3. Pokazuje zapisane notatki w kolejności od najnowszej do najstarszej; po udanym zapisie najnowszy wpis od razu pojawia się na liście.
4. Zachowuje notatki pomiędzy uruchomieniami i pozwala obejrzeć tytuł, datę oraz treść.
5. Zapisuje dane lokalnie w `%LocalAppData%\Notatnik\notatki.json`, jako tablicę obiektów JSON wybraną w decyzji 0001. Każdy rekord zawiera tytuł (`Title`), treść (`Content`) i czas utworzenia (`CreatedAt`) ustawiony w UTC.
6. Informuje po polsku o powodzeniu zapisu lub o błędzie.

## Czego nie robi

- Nie synchronizuje danych z internetem ani z innym urządzeniem.
- Nie udostępnia notatek innym użytkownikom.
- Nie wyszukuje, nie filtruje, nie edytuje ani nie usuwa zapisanych notatek.
- Nie zastępuje istniejących danych pustą listą, gdy plik jest nieczytelny lub zapis kończy się błędem.

## Kryteria akceptacji

**K1 — Polskie znaki.** Kiedy użytkownik zapisze notatkę z tytułem „Żółć” i treścią „Zażółć gęślą jaźń”, to po zapisie i ponownym uruchomieniu oba pola nadal zawierają te same znaki. **Sprawdzenie:** zapisać wpis, uruchomić program ponownie i porównać tekst na liście z rekordem w `notatki.json`.

**K2 — Aktualna lista.** Kiedy użytkownik zapisze pięć notatek, to lista zawiera wszystkie pięć, a ostatnio zapisana jest pierwsza. **Sprawdzenie:** porównać listę z pięcioma rekordami w `notatki.json` oraz sprawdzić kolejność tytułów.

**K3 — Bezpieczny zapis.** Kiedy zapis nie powiedzie się, to program pokazuje komunikat o błędzie, nie pokazuje sukcesu i nie usuwa wcześniej zapisanych wpisów z listy ani z `notatki.json`. **Sprawdzenie:** zapisać istniejący wpis, następnie wywołać błąd zapisu w środowisku testowym i porównać listę oraz plik przed i po nieudanej próbie.

**K4 — Pusta notatka.** Kiedy tytuł albo treść jest pusta lub zawiera wyłącznie białe znaki, to program nie zapisuje wpisu i informuje użytkownika po polsku, co trzeba uzupełnić. **Sprawdzenie:** osobno spróbować zapisać wpis z pustym tytułem, pustą treścią i białymi znakami; potwierdzić, że `notatki.json` i lista nie zmieniły się.

**K5 — Trwałość po restarcie.** Kiedy użytkownik zapisze notatkę, zamknie program i uruchomi go ponownie, to ta notatka nadal znajduje się na liście z niezmienionym tytułem i treścią. **Sprawdzenie:** porównać liczbę i zawartość wpisów listy z `notatki.json` przed zamknięciem i po ponownym uruchomieniu.

**K6 — Pierwsze uruchomienie.** Kiedy `notatki.json` jeszcze nie istnieje, to program uruchamia się bez błędu z pustą listą, a po pierwszym poprawnym zapisie tworzy plik zawierający tę notatkę. **Sprawdzenie:** uruchomić program przy braku `notatki.json`, sprawdzić pustą listę, zapisać wpis i otworzyć utworzony plik.

**K7 — Dane lokalne.** Kiedy użytkownik zapisuje lub przegląda notatki, to program nie wysyła ich do sieci ani usługi zewnętrznej. **Sprawdzenie:** przejrzeć zależności i ruch sieciowy podczas zapisu oraz odczytu; potwierdzić brak połączeń przenoszących treść notatek.

## Do ustalenia

- [DO USTALENIA] Czy istniejące `notatki.md` z późniejszej wersji notatnika 3.2 należy migrować do formatu JSON opisanego w decyzji 0001, czy pozostawić jako niezależne dane?
- [DO USTALENIA] Jak program ma postąpić z istniejącym plikiem danych, który jest niepoprawnym JSON-em lub ma nieznany schemat: zablokować zapis, zaoferować kopię/naprawę, czy umożliwić jawne rozpoczęcie od pustej listy?
- [DO USTALENIA] Czy datę z `CreatedAt` wyświetlać w czasie lokalnym czy UTC i w jakim formacie?
- [DO USTALENIA] Jak serializować znacznik `CreatedAt` w JSON-ie?
- [DO USTALENIA] Czy zachować białe znaki na początku i końcu tytułu oraz treści?
- [DO USTALENIA] Czy i jaki limit długości ma obowiązywać dla tytułu i treści?
- [DO USTALENIA] Czy notatki z identycznym czasem utworzenia mają zachować kolejność zapisu?
- [DO USTALENIA] Czy po udanym zapisie formularz ma być czyszczony?
- [DO USTALENIA] Czy duplikaty tytułów i treści są zawsze dozwolone?
- [DO USTALENIA] Jak w testach niezawodnie wywołać błąd zapisu bez naruszania danych użytkownika?
- [DO USTALENIA] Jak udokumentować test braku połączeń przenoszących treść, aby odróżnić ruch aplikacji od ruchu systemu operacyjnego?
