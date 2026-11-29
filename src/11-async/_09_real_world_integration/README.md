# Temat 9: Real-World Integration 🌍

Kompleksowy szkic integracji: równoległe pobieranie danych, symulowane opóźnienie,
obsługa błędów i składanie wyników. Kod demonstracyjny nie wywołuje prawdziwego
HTTP API ani bazy danych - pokazuje przepływ, który trzeba uzupełnić o klienta,
timeouty, logowanie i politykę retry.

## Jak zaprojektować integrację produkcyjną?

1. Wstrzyknij `HttpClient`/klienta repozytorium przez DI zamiast tworzyć
   zależności w serwisie.
2. Przekazuj `CancellationToken` od granicy żądania do wszystkich operacji I/O.
3. Rozróżniaj błędy transportowe, statusy HTTP, anulowanie i błędy danych.
4. Ogranicz współbieżność oraz ustaw timeout; `Task.WhenAll` bez limitu może
   wygenerować tysiące żądań naraz.
5. Nie zwracaj tekstu „Failed” po złapaniu każdego wyjątku, jeśli wywołujący
   musi podjąć decyzję o retry lub statusie częściowym. Zwróć typ wyniku albo
   propaguj wyjątek zgodnie z kontraktem.

`Task.WhenAll` dobrze pasuje do niezależnych pobrań, ale nie rozwiązuje
automatycznie retry, deduplikacji, kolejności ani częściowego sukcesu.
