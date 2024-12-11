Questa pagina wiki spiega come usare la radio Quansheng UV-K5, quando programmata con il firmware RescueOps secondo le istruzioni su [questa pagina](Programming-the-radio).

## Panoramica

> Nota: ● pressione lunga del pulsante, ○ pressione breve del pulsante

![K5_desc](https://github.com/user-attachments/assets/9df00eb7-8da4-4d9d-a50f-4b773738ebe9)

| Azione | Come fare |
| :--- | :--- |
| Carica la batteria | Inserisci la radio nella base da tavolo o collegala a un caricabatterie USB-C da 5 Volt.|
| Cambia canale | ○ Premi i pulsanti `^` e `v` o imposta il numero del canale con i ○ pulsanti della tastiera.|
| Blocca la tastiera | ● premi a lungo il pulsante `F # 🗝` della tastiera. |
| Torcia | ○ premi brevemente il pulsante laterale `F1` per passare da uno stato all'altro della torcia luminosa. |
| Aumenta la potenza TX | ● premi a lungo il pulsante laterale `F1` per aumentare *temporaneamente* la potenza di trasmissione radio al massimo di 5 W. Dopo aver cambiato canale, l'impostazione viene ripristinata al valore predefinito. |
| Imposta TX diretta | Se viene selezionato un canale ripetuto, viene visualizzato un simbolo `-` o `+` sotto il nome del canale. Se devi bypassare il ripetitore e avere una comunicazione diretta, ● premi a lungo il pulsante laterale `F2` per impostare *temporaneamente* una comunicazione diretta senza ripetitore sul canale selezionato. Viene visualizzato un simbolo `D` sotto il nome del canale. Dopo aver cambiato canale, l'impostazione viene ripristinata al valore predefinito. |
| Imposta RX singola o doppia | ● premi a lungo il pulsante `M` per impostare la radio in modalità di ricezione *singola* o *doppia*. |
| Scambia canale TX | ● premi a lungo il pulsante `2 A/B` della tastiera per scambiare il canale di trasmissione. |

## Modalità RX singola

Nella modalità ricezione singola, la radio riceve le comunicazioni solo dal canale mostrato sullo schermo.

Se ○ premi il pulsante `PTT`, la radio trasmette su quello stesso canale.

![K5_single_RX_desc](https://github.com/user-attachments/assets/ca3fc7e5-847f-492f-8883-c242449117ac)

## Modalità RX doppia

Nella modalità ricezione doppia, sullo schermo sono mostrati due canali. La radio riceve le comunicazioni da entrambi i canali.

Se ○ premi il pulsante `PTT`, la radio trasmette solo sul canale selezionato, che mostra il simbolo `►`. Puoi selezionare l'altro canale ● premendo a lungo il pulsante `2 A/B` della tastiera.

![K5_dual_RX_desc](https://github.com/user-attachments/assets/5065ce57-b3d0-4b51-9edf-3640febc57cc)

## Risparmio energetico

Dopo 30 minuti di inattività, la radio entra in modalità risparmio energetico. Lo schermo lampeggia per 10 secondi, quindi si spegne. Durante la modalità risparmio energetico, il led rosso lampeggia e la radio ascolta le comunicazioni in arrivo ogni 2 secondi.

Quando si preme un pulsante qualsiasi o si riceve una comunicazione, la radio esce dalla modalità risparmio energetico.