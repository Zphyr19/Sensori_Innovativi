# Sensori Innovativi --- Smart Plow

Studio di fattibilità del sistema estensimetrico distribuito per aratro a N
vomeri: ponte estensimetrico sul montante, front-end ATtiny412/814, nodo di
campo PIC18F26Q84, bus CAN verso la stazione centrale.

## Struttura del progetto

| Cartella | File | Contenuto |
|---|---|---|
| `versione_pesante/` | `relazione_smart_plow_completa.tex` | Versione completa (Parte I e II): architettura, condizionamento, componenti, protocollo e sincronizzazione, firmware, alimentazione, EMC, costi, piano di verifica, sitografia normativa. |
| `versione_programma/` | `relazione_programma.tex` | Relazione sugli estensimetri integrata con gli argomenti del programma del corso: classificazione, inchiostri, substrati, tecniche di stampa, circuito equivalente, caratteristiche metrologiche, smart sensor. |
| `versione_estensimetri/` | `relazione_estensimetri.tex` | Relazione incentrata sulle tecnologie realizzative: estensimetro commerciale a foglio metallico ed estensimetro serigrafato a confronto. Non tratta la trasmissione CAN. |
| `overview_docente/` | `overview_relazione.tex` | Bozza teorica di due pagine per il docente: motivazioni, partitore o ponte, struttura della relazione. |
| `versione_alleggerita/` | `relazione_smart_plow_alleggerita.tex` | Sintesi per la lettura rapida: stesse decisioni e stessi numeri, senza apparato normativo, tabelle di dettaglio del firmware e piano di collaudo esteso. |

## Compilazione

Manuale in VS Code con `pdflatex`, due passate (indice e riferimenti
incrociati). Ogni `.tex` è autonomo: nessun `\input`, nessuna risorsa esterna al
progetto, nessun percorso assoluto.
