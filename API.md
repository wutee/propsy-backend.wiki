# XSRF

W odpowiedzi na każdy request (nawet taki na który dostaliśmy odpowiedź o niepoprawnym XSRF-TOKEN) do api dostajemy 2 cookies:
- X-XSRF-TOKEN
- JSESSIONID

![cookies](https://i.imgur.com/rZn1FTo.png)

Aby api mogło zweryfikować tożsamość użytkownika należy doklejać obie wartości w nagłówkach.

Bez poprawnego tokena XSRF dostępne są tylko GETy.



# Autoryzacja

Pod adres /api/authenticate należy wysłać POST z parametrami:
- j_username
- j_password

razem z poprawnymi nagłówkami XSRF i JSESSIONID (protokół który ma tutaj sens to najpierw sprawdzenie czy jesteśmy zalogowani za pomocą GETa pod api/authentication i doklejenie nagłówków otrzymanych stamtąd)

![auth](https://i.imgur.com/rHfIA00.png)

W odpowiedzi na poprawną autoryzację api zwraca odpowiedź z pustym body

Aby sprawdzić czy jesteśmy zalogowani należy wysłać GET pod api/authentication, w odpowiedzi dostajemy nazwę zalogowanego konta

![check](https://i.imgur.com/mzMEZx5.png)

Aby się wylogować należy wysłać POST pod api/logout

