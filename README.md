# ETICHETTE COLLAUDI

Canale ufficiale di distribuzione per Windows. Il programma funziona anche offline; Internet serve soltanto per gli aggiornamenti. I pacchetti sono autenticati dal programma con la chiave pubblica originale del canale. Il repository di distribuzione non contiene archivi dei clienti né chiavi private.

## Versione stabile: 2.0 – Build 242

[Scarica Etichette_Collaudi_Setup.exe](https://github.com/webinsolito/etichette-collaudi-updates/releases/latest/download/Etichette_Collaudi_Setup.exe) per una nuova installazione. Per una postazione già installata, utilizzare il controllo aggiornamenti interno al programma.

La 242 migra il canale predefinito da Vercel a GitHub Releases. Per i client precedenti il vecchio endpoint serve esclusivamente il pacchetto di migrazione 242; le versioni successive usano direttamente GitHub. Gli archivi e le impostazioni restano locali.

Verifica tecnica: migrazione 238 → 242, avvio e rollback eseguiti su un runner Windows isolato; download pubblici e integrità SHA-256 verificati. La firma del pacchetto di aggiornamento non è una firma Authenticode dell'installer. Nessun nuovo collaudo fisico della stampante è stato eseguito per questa build.

[Release e note di versione](https://github.com/webinsolito/etichette-collaudi-updates/releases/tag/v242)
