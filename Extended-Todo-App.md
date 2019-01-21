# Wymagania funkcjonalne
* Możliwość logowania, rejestracji użytkownika
* Możliwość tworzenia projektów dla zalogowanego użytkownika
* Możliwość tworzenia zadań (nazwa zadania, opis, data wykonania, status - wykonane czy nie) i przypisywania ich do danego projektu (nazwa projektu + opis projektu)
* Edycja/usuwanie zadania
* Edycja/usuwanie projektu
* Wyświetlanie wszystkich zadań z danego projektu
* Wyświetlanie wszystkich projektów
* Edycja profilu użytkownika
* Jedno konto administratora, administrator widzi wszystkich użytkowników oraz może ustawiać im limit projektów
* Logowanie wszystkich akcji działania aplikacji - każda akcja powinna zawierać datę, identyfikator (ID lub login itd.) użytkownika, który wykonał i krótki opis akcji.

# Dodatkowe wymagania funkcjonalne
* Filtrowanie zadań po statusie zadania (wykonane/niewykonane) oraz dacie wykonania
* Sortowanie zadań po nazwie, dacie oraz statusie
* Zresetowanie hasła użytkownika poprzez email
* Możliwość usunięcia konta
* Administrator może usuwać użytkowników

# Inne informacje
* Do logowania akcji warto wykorzystać logger np. [SLF4J](https://www.slf4j.org/)
* Implementacja przechowywania danych w plików będzie trwała zbyt długo, lepiej wykorzystać relacyjną bazę danych np. SQLite,HSQLDB, MySQL, MariaDB itd.

