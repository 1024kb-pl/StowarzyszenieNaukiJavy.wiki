# Wymagania funkcjonalne
* Możliwość logowania akcji z czterema poziomami: INFO, WARNING, ERROR, DEBUG
* Wszystkie logowane akcje powinny się wyświetlać na ekranie konsoli
* Wszystkie akcje powinny być zapisywane w pliku tekstowym
* Zależnie od poziomu logowania każdy prefix logów powinien być wyświetlany innym kolorem.
* Podczas inicjalizacji debuggera powinniśmy móc wybrać format prefixa logów:

**`%n - nazwa loggera`**
**`%d - data akcji`**
**`%l - poziom logowania`**

Przykładowy format prefixu może wyglądać tak:

`%d --- %l --- %n`

Wtedy przykładowy log powinien wyglądać tak:

`2019-21-01 08:00:00 --- INFO --- MineLogger Wiadomość logowania

Jak widać format został wstawiony przed logowaną wiadomość.

* Podczas inicjalizacji należy podczas nazwę loggera

# Dodatkowe wymagania funkcjonalne
* Tagowanie logów - w każdej wiadomości możemy użyć tagu poprzez nawiasy kwadratowe np.:
`[CREATE_USER] Creating user: maniaq`
Po tych tagach później można filtrować logi.
* Filtrowanie po poziomie logowania
* Histogram logów dla wszystkich tagów i poziomów logowania
* Rysowanie histogramów w konsoli i generowanie do plików graficznych o dowolnym formacie

# Inne informacje
* Plik PPM jest bardzo prosty, może się przydać do rysowania histogramów
* Wzorzec projektowy Fabryka przyda się podczas inicjalizacji loggera
