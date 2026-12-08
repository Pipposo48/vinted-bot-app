# vinted-bot-app

Pagina delle impostazioni del bot, aperta come Mini App da Telegram.

La pagina non contiene dati, chiavi o impostazioni: i valori arrivano compressi nell'indirizzo del pulsante
che il bot manda in chat privata, e le modifiche tornano al bot con `Telegram.WebApp.sendData`.
Il bot controlla ogni modifica prima di salvarla.
