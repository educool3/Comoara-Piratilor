# Comoara Piratilor

Ediția educool3 are 35 de conturi noi: 30 de elevi (`user01`–`user30`) și 5 cadre didactice (`cd01`–`cd05`). Parolele se distribuie separat. Progresul se păstrează separat pentru fiecare cont.


## Administrare educool3

Panoul este la `./admin/`. Contul `admin` poate adăuga și șterge conturi, reseta progresul și genera parole de 8 caractere. Schimbările actualizează `accounts.json` prin API-ul GitHub. Cheia dedicată este criptată în `admin/key.json`, cu parola administratorului. Datele de acces în clar se păstrează separat de repository.
