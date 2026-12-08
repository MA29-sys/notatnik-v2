# 0004 — Reguły wprowadzania notatek

## Kontekst

Specyfikacja musi określić zachowanie białych znaków, limitów, duplikatów i formularza po zapisie, tak aby plan nie musiał zgadywać intencji użytkownika.

## Decyzja

Tytuł przy zapisie jest przycinany z białych znaków na początku i końcu; treść jest zachowywana dokładnie. Tytuł i treść zawierające wyłącznie białe znaki są odrzucane. Nie ma sztucznego limitu długości poza ograniczeniami urządzenia. Duplikaty są dozwolone i każdy poprawny zapis tworzy osobny wpis. Formularz czyści się dopiero po potwierdzonym zapisie; po błędzie zachowuje wpisany tekst.

## Odrzucone

- Przycinanie również treści — zmieniałoby tekst wpisany przez użytkownika.
- Odrzucanie duplikatów — mogłoby blokować zamierzone powtórzenie tej samej notatki.
- Limit długości ustalony bez potrzeby produktu — arbitralnie ograniczałby użycie.
- Czyszczenie formularza przed potwierdzeniem zapisu — mogłoby utracić tekst przy błędzie.

## Skutki

- Weryfikacja pustych pól jest przewidywalna, a wpisana treść pozostaje niezmieniona.
- Błędy zapisu nie usuwają danych z formularza.
- Wielkość pliku zależy od użytkownika i dostępnego miejsca na urządzeniu.
