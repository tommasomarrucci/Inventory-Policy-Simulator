# Note per l'orale

## Miglioramenti possibili del modello

Domanda tipica: "cosa cambieresti?". Tutti i numeri vengono dalla demo `storage.toml` (seed 2026, 60 giorni).

### 1. Dare lo spazio prima ai prodotti che vendono di più

La regola `unit_margin_descending` mette davanti i prodotti con margine unitario alto, ma
lenti: P008 (Desk organiser, margine €6, vende 0,59/giorno) e P006 (Water bottle, €5, 1,63/giorno).
La matita P003 (margine €0,40, 9,5/giorno) finisce ultima. Risultato:

- order up to + margine: 171 unità perse, di cui 115 di P003;
- order up to + ID: 15 unità perse.

Abbiamo provato due regole nuove in [`3_Estensione_Storage.ipynb`](../Notebooks/3_Estensione_Storage.ipynb) (sezione 7), sulla media di
100 seed (0-99):

| regola | fixed quantity | order up to |
|---|---|---|
| per ID (consegnata) | €2.708,35 | €2.706,31 |
| per margine (consegnata) | €2.676,93 | €2.638,56 |
| margine × domanda | €2.693,33 | €2.682,99 |
| **domanda decrescente** | **€2.709,20** | **€2.710,74** |

- *Margine × domanda* sembrava l'idea giusta ma **perde contro la regola per ID**: mette
  ancora la matita P003 quasi in fondo.
- *Domanda decrescente* (prima chi vende di più) è la migliore, di poco: batte la regola per
  ID in 59 e 71 seed su 100.
- **Perché la regola per ID funziona:** per caso i codici P001-P003 sono proprio i prodotti
  più venduti, quindi la fila per ID è quasi la fila per domanda.
- **Il motivo economico:** un prodotto lento ha molti giorni di scorta e può aspettare il
  turno senza esaurirsi; un prodotto veloce che salta un riordino finisce subito. Conta
  l'urgenza (giorni di copertura), non il margine del singolo pezzo.

### 2. Soglie e target diversi per prodotto

Oggi soglia 20 e target 60 valgono per tutti e 8 i prodotti:

- P002 (Pen) vende 15,4/giorno: 20 unità coprono poco più di un giorno;
- P008 vende 0,59/giorno: 60 unità coprono circa 100 giorni di vendite.

Senza limite di spazio, con order up to, P008 tiene in media 42,5 unità e paga €50,98 di
giacenza in 60 giorni, il valore più alto di tutti. Soglie calcolate dalla domanda (per
esempio soglia = qualche giorno di domanda media, target = una o due settimane) ridurrebbero
la giacenza dei prodotti lenti e le vendite perse di quelli veloci.

## Perché con il limite di 300 il risultato è più alto

Il limite non migliora il negozio "in sé": corregge una politica tarata male (punto 2),
tagliando ordini che avrebbero riempito il magazzino di prodotti lenti.

| order up to | margine lordo | giacenza | ordini | risultato operativo |
|---|---|---|---|---|
| senza limite | €3.157,60 | €354,34 | €57,00 | €2.746,26 |
| limite 300, priorità ID | €3.150,10 | €304,10 | €71,00 | €2.775,00 |
| differenza | −€7,50 | −€50,24 | +€14,00 | **+€28,74** |

Con una politica ben tarata un magazzino più grande non potrebbe mai peggiorare il risultato,
perché si potrebbe sempre usarlo come se fosse da 300. Inoltre la differenza è piccola e
calcolata su un solo seed.
