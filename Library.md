# Wymagania funkcjonalne
* Jako niezalogowany użytkownik chcę przeglądać wszystkie niewypożyczone książki w bibliotece
* Jako administrator chcę dodawać autorów
* Jako administrator chcę dodawać książki przypisane do danego autora
* Jako administrator chcę usuwać autorów i książki
* Rejestracja + logowanie użytkownika
* Jako zalogowany użytkownik mogę wypożyczyć maksymalnie 5 książek na okres 2 tygodni
* Administrator ma być tylko jeden, niekoniecznie zapisany w kodzie tylko w bazie danych (bez różniczy czy stosujecie pliki, SQL, NOSQL) 

# Dodatkowe wymagania funkcjonalne
* Jako użytkownik chciałbym zresetować hasło przez emaila lub pytanie pomocnicze,
* Jako administrator chcę mieć możliwość wysłania emaila do danego użytkownika (na email zadeklarowany podczas rejestracji)

# Inne informacje
* Do logowania akcji warto wykorzystać logger np. [SLF4J](https://www.slf4j.org/)
* Implementacja przechowywania danych w plików będzie trwała zbyt długo, lepiej wykorzystać relacyjną bazę danych np. SQLite,HSQLDB, MySQL, MariaDB itd.
* Warto na początku się zastanowić jak podzielić projekt - moim zdaniem najłatwiej będzie go podzielić na paczki: admin oraz user, gdzie w paczce admin będzie cała logika związana z operacjami możliwymi do wykonania przez administratora, paczka user będzie działać podobnie.

