# Installazione di TWiLight Menu++

1. Scarica l'ultimo [`TWiLightMenu-DSi.7z`](https://github.com/DS-Homebrew/TWiLightMenu/releases/latest/download/TWiLightMenu-DSi.7z)
   - Se non si scarica, vedi la [pagina di rilascio](https://github.com/DS-Homebrew/TWiLightMenu/releases/latest) e scorri verso il basso su `Assets` per scaricare il file
2. Estrai `TWiLightMenu-DSi.7z`
   - Se stai usando Windows, clicca col tasto destro del mouse su `TWiLightMenu-DSi.7z`, poi `Mostra più opzioni` (se stai usando Windows 11), passa sopra `7-zip`, poi clicca `Apri archivio`
3. Se Unlaunch non è installato, elimina `boot.nds` dalla root della scheda SD
4. Da `TWiLightMenu-DSi`, copia i seguenti file/cartelle nella root della scheda SD:
   - `_nds`
   - `BOOT.NDS`
   - `roms`
   - Se hiyaCFW è installato, copia anche la cartella `title` nella root della tua SD

::: warning

Se ricevi un errore che dice **"Nome di file non valido o troppo lungo. Specificare un altro nome di file"**, significa che stai usando l'estrattore integrato di Windows e non uno compatibile come [7-zip](https://7-zip.org/) come specificato nella sezione [Per iniziare](get-started.html).

:::

::: tip

Se desideri giocare ai titoli rilasciati prima del DS(i) e del GBA, e/o usare funzioni aggiuntive (come gli add-on), vedi [Installare gli add-on](https://wiki.ds-homebrew.com/twilightmenu/installing-addons?tab=manual).

:::

### Dopo l'installazione

Esegui l'[exploit che hai usato](launching-the-exploit.html) per avviare dumpTool, poi TWiLight Menu++ verrà avviato. Ti chiederà di selezionare la lingua e la regione. Non devono per forza combaciare con quelle della console, quindi inseriscile come desideri.

::: tip

Prosegui con l'[Installazione di Unlaunch](installing-unlaunch.html) (facoltativa)

:::
