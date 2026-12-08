# 0002 — Ochrona i migracja danych

## Kontekst

Notatnik 3.2 zapisuje dane w Markdown, a notatnik-v2 używa JSON zgodnie z decyzją 0001. Użytkownik musi zachować kontrolę nad starymi danymi i nie może stracić ich po błędzie odczytu ani zapisu.

## Decyzja

Notatnik-v2 nie importuje ani nie modyfikuje `notatki.md` z wersji 3.2. Gdy `notatki.json` jest niepoprawny lub ma nieznany schemat, aplikacja pokazuje błąd po polsku, nie udaje pustej listy i blokuje zapis do czasu naprawienia pliku poza aplikacją. Nieudany zapis nie może zmienić wcześniejszego pliku ani listy. Test awarii wykonuje się wyłącznie na izolowanych danych tymczasowych, z wymuszeniem błędu zapisu i porównaniem pliku przed i po.

## Odrzucone

- Automatyczna migracja Markdown — format i znaczenie wpisów nie są tu wystarczająco określone; stary plik pozostaje dostępny w oryginalnej postaci.
- Automatyczne zastąpienie nieczytelnego pliku pustą listą — mogłoby bezpowrotnie ukryć lub nadpisać dane.
- Cicha pominięta naprawa albo częściowy import — użytkownik nie wiedziałby, które wpisy zostały utracone.

## Skutki

- Stary plik pozostaje nietknięty, a nowa aplikacja używa wyłącznie `notatki.json`.
- Błąd formatu wymaga ręcznej naprawy lub przywrócenia kopii; aplikacja nie próbuje zgadywać treści.
- Test nieudanej operacji wymaga izolowanego profilu i kontrolowanego błędu, aby nigdy nie narażać danych użytkownika.
