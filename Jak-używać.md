Wymagane:

## NodeJS v16

W folderze, gdzie znajduje się plik app.js uruchamiamy w wierszu poleceń `npm i`

Aby uruchomić:

`npm run test`

Uruchomi domyślnie pod portem 8080

[http://localhost:8080/](http://localhost:8080/)

Pod stroną główną mamy prosty formularz, który możemy zmodyfikować za pomocą pliku public/index.html

Wysyłając pod adres /cut zapytanie typu POST, w body musimy umieścić informacje w formacie JSON w następujący sposób:

`{"url": "https://www.wp.pl"}`

Jako odpowiedź dostaniemy:

`{
    "code": "c7b347",
    "url": "http://localhost/c7b347"
}`
