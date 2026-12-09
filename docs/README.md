## Installazione Latex

La catena di compilazione viene gestita da MiKTeX che ha un footprint più piccolo e scarica i pacchetti alla bisogna, il "Makefile" da eseguire che contiene tutti i parametri è il file `latexmkrc`, scritto in Perl e reperibile su `/docs/build/`. Occorre:

1. Installazione di [Perl](https://strawberryperl.com/) dell'eseguibile in formato MSI (sotto "Latest release");
2. Download ed installazione di [MiKTeX](https://miktex.org/howto/install-miktex);
3. Riavviare il PC per l'aggiornamento delle variabili d'ambiente

## Installazione Latexmk

Aprire [MiKTeX-Console](https://miktex.org/howto/miktex-console) da Terminale Powershell:

1. Recarsi su Update e fare tutti gli aggiornamenti
2. Recarsi su `Package`
3. Cercare `latexmk` ed installarlo;
4. Cercare `libertinus-fonts` ed installarlo.

## Verifica

Per verificare che sia andato tutto a buon fine, verificare che il comando
```
perl -v
```
Restituisca la versione di Perl installata 5.x.xxx e che alla stessa maniera il comando:
```
latexmk -v
```
Restituisca una versione di latexmk.

## Utilizzo 

Tutti i file si trovano nella cartella `/docs/build/`.

Per la compilazione è sufficiente l'esecuzione dei seguenti comandi:
```
... /PMO-Project> cd ./docs/build/
... /PMO-Project/docs/build> latexmk
```

In caso di successo, il pdf generato verrà copiato nella cartella superiore, allo stesso livello di `/docs`.

## Troubleshooting
In caso di errori in fase di compilazione, verificare il contenuto del file di log situato nella cartella `/docs/build/aux`. Basta aprirlo e cercare una riga che contiene "Error" nel nome per verificare la mancata compilazione.
