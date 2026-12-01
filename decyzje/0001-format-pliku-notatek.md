# 0001 — Format pliku notatek

## Kontekst

W pierwszej wersji notatnika z Budowy 2 każda notatka miała tytuł, treść i czas utworzenia. Historia kodu pokazuje zapis tablicy obiektów JSON do pliku `notatki.json` w katalogu `%LocalAppData%\Notatnik`. Nowy projekt powinien udokumentować tę rzeczywistą implementację, a nie przypisywać jej późniejszą zmianę formatu.

## Decyzja

Wersja z Budowy 2 zapisywała notatki jako tablicę JSON z polami `Title`, `Content` i `CreatedAt`; znacznik czasu był ustawiany w UTC, a nowy wpis trafiał na początek listy. Ten ADR odtwarza wybór widoczny w kodzie historii. Nie ma zachowanego dowodu, że format lub ścieżkę świadomie wybrał użytkownik.

## Odrzucone

- **Markdown** — czytelniejszy ręcznie, ale wymaga uzgodnienia składni i reguł parsowania treści; nie był formatem pierwszej wersji z Budowy 2.
- **Baza danych** — daje zapytania i transakcje, ale dla osobistej listy notatek dodaje zależność oraz obsługę schematu, których ówczesny kod nie potrzebował.

To uzasadnienie alternatyw jest rekonstrukcją autora tego ADR, a nie zapisem rozważań udokumentowanych w pierwotnej rozmowie.

## Skutki

- Pola i daty mają jawne granice, więc można je ponownie wczytać i sortować bez zgadywania separatorów.
- Plik pozostaje lokalny w katalogu danych aplikacji, ale użytkownik musi wiedzieć, gdzie go znaleźć, by zrobić kopię.
- JSON jest mniej wygodny do ręcznego czytania i edycji niż prosty tekst.
- Pierwsza wersja nadpisywała plik bez pliku tymczasowego, więc awaria podczas zapisu mogła narazić poprzednią zawartość.
- Późniejsza wersja projektu 3.2 przeszła na Markdown bez migracji `notatki.json`; istniejące pliki JSON nie były importowane.
