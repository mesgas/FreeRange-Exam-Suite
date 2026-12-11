# 📘 FreeRange Exam Suite: guida ai file d'esame

🇬🇧 [Read this guide in English](EXAM_JSON_GUIDE.md)

Questa guida spiega come **creare** un file d'esame e come **usarlo** in FreeRange Exam Simulator.
Descrive il formato JSON di FreeRange accettato dalle versioni **3.6 e successive**. Le funzioni indicate con **(v4.0+)** richiedono la versione 4.0.

**Indice**

1. [Per iniziare subito](#1-per-iniziare-subito)
2. [Quattro modi per creare un esame](#2-quattro-modi-per-creare-un-esame)
3. [Struttura del file JSON](#3-struttura-del-file-json)
4. [Tipi di domanda](#4-tipi-di-domanda)
5. [Immagini (exhibit)](#5-immagini-exhibit)
6. [Come vengono valutate le risposte](#6-come-vengono-valutate-le-risposte)
7. [Usare l'esame nel Simulator](#7-usare-lesame-nel-simulator)
8. [Altri formati supportati](#8-altri-formati-supportati)
9. [Risoluzione dei problemi](#9-risoluzione-dei-problemi)

---

## 1. Per iniziare subito

1. Installa **FreeRange Exam Suite** dal [Microsoft Store](https://apps.microsoft.com/detail/9NSKJD6DV0KL?mode=full).
2. Apri **FreeRange Exam Builder**, clicca **Nuovo**, aggiungi le domande (vedi la [sezione 2.1](#21-con-freerange-exam-builder-consigliato)) e **Salva** l'esame.
3. Apri **FreeRange Exam Simulator** e trascina il file nella pagina di configurazione (oppure clicca **Sfoglia...**).
4. Scegli **Modalità Esame** o **Modalità Studio** e clicca **INIZIA ESAME**.

Per vedere come si scrive in JSON ogni tipo di domanda, leggi la [sezione 4](#4-tipi-di-domanda) o il file d'esempio [`examples/Exam_Template_All_Types.json`](../examples/Exam_Template_All_Types.json).

---

## 2. Quattro modi per creare un esame

### 2.1 Con FreeRange Exam Builder (consigliato)

Il Builder scrive per te un file valido: non devi mai toccare il JSON.

1. Clicca **Nuovo** e compila **Titolo Esame**, **Codice Esame**, **Tempo (min)** e **Passmark** in *Proprietà Esame*.
2. Clicca **Aggiungi**, poi scegli il tipo di domanda con i pulsanti del tipo nell'editor: Risposta Singola, Risposta Multipla, Riempi Spazi, Drag & Drop o Simulazione CLI.
3. Scrivi il testo, le opzioni e le risposte corrette. Se vuoi, aggiungi un **Argomento**, una **Spiegazione** e un'immagine (**Carica Immagine**).
4. **(v4.0+)** Clicca **Anteprima** per vedere la domanda esattamente come la vedrà il candidato.
5. **(v4.0+)** Clicca **Controllo qualità** per trovare risposte mancanti, spazi senza risposta, ID duplicati e altri errori.
6. Clicca **Salva**: il file viene salvato in formato `.json` di FreeRange.

### 2.2 Da Excel (v4.0+)

1. Nel Builder apri il menu **Excel** e scegli **Crea modello Excel...**
2. Compila il foglio **Questions**, una riga per domanda. Il foglio **Help** riporta le stesse regole che trovi qui sotto.
3. Scegli **Excel → Importa da Excel...** (oppure **Apri** direttamente il file `.xlsx`), controlla le domande e **Salva** in JSON.

| Colonna | Contenuto |
|---|---|
| `ID` | Numero della domanda |
| `Type` | `SC` risposta singola, `MC` risposta multipla, `TF` vero/falso, `FITB` riempi spazi, `DND` drag & drop, `CLI`, `ESSAY` |
| `Topic` | Argomento o area dell'esame |
| `Question` | Testo della domanda (usa `___` per ogni spazio da riempire) |
| `A` … `J` | Opzioni di risposta (SC, MC) o elementi trascinabili (DND) |
| `Answer` | Vedi la tabella successiva |
| `Explanation` | Spiegazione mostrata in Modalità Studio e nella revisione |
| `CLI Env` | Ambiente CLI, ad esempio `cisco_router` |
| `Image` | Percorso di un'immagine PNG/JPG, completo o relativo al file Excel (facoltativo) |

| Tipo | Come scrivere `Answer` |
|---|---|
| `SC` | Una lettera: `B` |
| `MC` | Lettere separate da virgola: `A,C` |
| `TF` | `A` (vero) o `B` (falso) |
| `FITB` | Una risposta per spazio, separate da `;`. Alternative con `\|`, ad esempio `443 ; DHCP\|Dynamic Host Configuration Protocol` |
| `DND` | Una riga per destinazione: `Etichetta => Risposta` |
| `CLI` | Un comando per riga |
| `ESSAY` | Parole chiave separate da virgola |

Il foglio **Exam** contiene titolo, codice, tempo, passmark e formato.

> `TF` ed `ESSAY` si salvano solo nel formato Moodle XML (vedi la [sezione 8](#8-altri-formati-supportati)).

### 2.3 Con il generatore di domande AI (v4.0+)

Il Builder può scrivere le domande per te a partire dal tuo materiale di studio, usando **Claude** di Anthropic.

1. Clicca **Genera con AI** nella lista delle domande.
2. Inserisci la tua **chiave API Anthropic**. Puoi scegliere di ricordarla su questo computer, cifrata con la protezione dati di Windows.
3. Carica un file **PDF / TXT** o incolla i tuoi appunti. Poi scegli numero di domande, lingua, difficoltà e tipi di domanda.
4. Clicca **Genera domande**, controlla il risultato e spunta le domande da aggiungere all'esame.

> È l'unica funzione che si collega a Internet. Il materiale viene inviato ad Anthropic solo quando clicchi **Genera**. L'API è un servizio di terze parti a pagamento, fatturato da Anthropic.

### 2.4 A mano, o con un assistente AI

Va bene qualsiasi editor di testo (Blocco note, VS Code...). Segui la struttura della [sezione 3](#3-struttura-del-file-json) e:

- salva il file con codifica **UTF-8** ed estensione `.json`;
- controlla che il JSON sia valido (niente virgole finali, virgolette nel testo scritte come `\"`);
- apri il file nel Builder ed esegui **Controllo qualità**.

Il [README](../README.md#-ai-json-generator-prompt) contiene un prompt pronto per convertire i tuoi appunti in questo formato con un qualsiasi assistente AI.

---

## 3. Struttura del file JSON

Un file d'esame ha due parti: `Properties` (impostazioni dell'esame) e `Questions` (l'elenco delle domande).

```json
{
  "Properties": {
    "Title": "Il mio esame di prova",
    "ExamCode": "NET-100",
    "TimeLimit": 60,
    "Passmark": 700,
    "Format": "FreeRange (JSON)"
  },
  "Questions": [
    { "Id": 1, "Topic": "Reti", "Text": "...", "...": "..." }
  ]
}
```

### 3.1 Properties

| Campo | Tipo | Predefinito | Descrizione |
|---|---|---|---|
| `Title` | testo | `FreeRange Exam` | Nome dell'esame mostrato nel Simulator |
| `ExamCode` | testo | `N/A` | Codice dell'esame, ad esempio `200-301` |
| `TimeLimit` | numero intero | `120` | Durata in **minuti** |
| `Passmark` | numero intero | `800` | Punteggio minimo per superare l'esame, su **1000** |
| `Format` | testo | `FreeRange (JSON)` | Usato dal Builder; lascialo così |

Tempo e passmark si possono cambiare anche nel Simulator prima di iniziare.

### 3.2 Campi di ogni domanda

| Campo | Obbligatorio | Descrizione |
|---|---|---|
| `Id` | sì | Numero univoco della domanda |
| `Text` | sì | Testo della domanda |
| `Topic` | consigliato | Argomento o area: serve per il filtro per argomento e le statistiche. Predefinito: `General` |
| `Explanation` | consigliato | Perché la risposta è corretta. Compare in Modalità Studio e nella revisione |
| `ImageBytes` | no | Immagine allegata (exhibit), vedi la [sezione 5](#5-immagini-exhibit) |
| tipo | – | `IsMultipleChoice`, `IsFillInTheBlank`, `IsDragAndDrop` o `IsCli` impostato a `true`. **Al massimo uno.** Senza nessuno, la domanda è a risposta singola |

> **File più vecchi con `Sections`.** I file che raggruppano le domande in `"Sections": [ { "Title": "...", "Questions": [...] } ]` sono ancora accettati: tutte le sezioni vengono unite in un unico elenco. Per i file nuovi usa il semplice elenco `Questions`.

I nomi dei campi JSON restano in inglese anche se l'esame è in italiano; testi, opzioni e spiegazioni possono essere in qualsiasi lingua.

---

## 4. Tipi di domanda

### 4.1 Risposta singola

Una sola risposta corretta. `Answer` contiene la lettera dell'opzione giusta.

```json
{
  "Id": 1,
  "Topic": "Reti",
  "Text": "Quale dispositivo inoltra i pacchetti tra reti diverse?",
  "Options": [
    { "Alphabet": "A", "Text": "Switch" },
    { "Alphabet": "B", "Text": "Router" },
    { "Alphabet": "C", "Text": "Hub" },
    { "Alphabet": "D", "Text": "Access point" }
  ],
  "Answer": "B",
  "Explanation": "I router inoltrano i pacchetti tra reti diverse usando gli indirizzi IP."
}
```

- Le lettere partono da `A` e seguono l'ordine delle opzioni (fino a `J`).
- **Vero/Falso:** scrivilo come risposta singola con due opzioni, `Vero` e `Falso`.

### 4.2 Risposta multipla

Due o più risposte corrette. Imposta `"IsMultipleChoice": true` ed elenca le lettere in `Answers`.

```json
{
  "Id": 2,
  "Topic": "Sicurezza",
  "Text": "Quali DUE protocolli cifrano il traffico? (Scegline due)",
  "IsMultipleChoice": true,
  "Options": [
    { "Alphabet": "A", "Text": "HTTPS" },
    { "Alphabet": "B", "Text": "Telnet" },
    { "Alphabet": "C", "Text": "SSH" },
    { "Alphabet": "D", "Text": "FTP" }
  ],
  "Answers": ["A", "C"],
  "Explanation": "HTTPS e SSH cifrano la sessione; Telnet e FTP no."
}
```

> ⚠️ Scrivi le lettere come elenco `["A", "C"]` oppure separate da virgola `"A,C"`. **Non attaccarle** (`"AC"`): la risposta verrebbe valutata come sbagliata.

Il candidato deve selezionare **esattamente** le opzioni corrette: non ci sono punteggi parziali.

### 4.3 Riempi gli spazi

Metti tre trattini bassi `___` nel testo per ogni spazio. `Answers` contiene una risposta per spazio, **nello stesso ordine**.

```json
{
  "Id": 3,
  "Topic": "Servizi",
  "Text": "HTTPS usa per impostazione predefinita la porta TCP ___ e DNS la porta ___.",
  "IsFillInTheBlank": true,
  "Answers": ["443", "53"]
}
```

- **Alternative:** separa le risposte accettate con `|`, ad esempio `"DHCP|Dynamic Host Configuration Protocol"`.
- Maiuscole e minuscole sono ignorate, e gli spazi all'inizio e alla fine vengono tolti.
- Virgola e punto sono equivalenti (`3,5` = `3.5`).
- Il numero di `___` deve essere uguale al numero di risposte.
- Il Simulator legge anche il vecchio nome `Blanks`, ma il Builder riconosce solo `Answers`: nei file nuovi usa `Answers`.

### 4.4 Drag & drop (abbinamento e ordinamento)

Imposta `"IsDragAndDrop": true`.

- `Draggables`: tutti gli elementi che il candidato può trascinare, compresi eventuali **distrattori** (elementi che non appartengono a nessuna destinazione).
- `Targets`: le zone di destinazione, ognuna con un'etichetta `Label` e la risposta corretta `Answer`.

```json
{
  "Id": 4,
  "Topic": "Servizi",
  "Text": "Abbina ogni protocollo alla sua porta predefinita. Non tutti i protocolli vengono usati.",
  "IsDragAndDrop": true,
  "Draggables": ["SSH", "DNS", "HTTPS", "SMTP"],
  "Targets": [
    { "Label": "TCP 22", "Answer": "SSH" },
    { "Label": "UDP/TCP 53", "Answer": "DNS" },
    { "Label": "TCP 443", "Answer": "HTTPS" }
  ]
}
```

- Ogni `Answer` deve essere **identica** a uno dei `Draggables`, comprese maiuscole, minuscole e spazi.
- **Domande di ordinamento:** usa come destinazioni etichette del tipo `Passo 1`, `Passo 2`...
- Lo stesso elemento può essere la risposta di più destinazioni.
- Il candidato può trascinare gli elementi con il mouse, oppure cliccare un elemento e poi la destinazione.

### 4.5 Simulazione CLI

Il candidato digita i comandi in un terminale simulato. Imposta `"IsCli": true`, scegli l'ambiente in `CliEnv` ed elenca i comandi richiesti in `Answers`.

```json
{
  "Id": 5,
  "Topic": "Configurazione dispositivi",
  "Text": "Imposta il nome R1, assegna 192.168.1.1/24 a GigabitEthernet0/0 e attiva l'interfaccia.",
  "IsCli": true,
  "CliEnv": "cisco_router",
  "Answers": [
    "enable",
    "configure terminal",
    "hostname R1",
    "interface GigabitEthernet0/0",
    "ip address 192.168.1.1 255.255.255.0",
    "no shutdown"
  ]
}
```

- Ambienti disponibili: `cisco_router` e `cisco_switch`.
- Scrivi i comandi **per esteso**: le abbreviazioni digitate dal candidato (`conf t`, `int g0/0`, `no shut`) vengono espanse automaticamente.
- I comandi vanno digitati in questo ordine. Altri comandi in mezzo (come i comandi `show`) sono permessi.
- Nel confronto spazi e maiuscole/minuscole sono ignorati.

---

## 5. Immagini (exhibit)

Qualsiasi domanda può mostrare un'immagine (uno schema, una topologia, uno screenshot). Aggiungila nel campo `ImageBytes` come stringa **Base64** di un file PNG o JPG:

```json
"ImageBytes": "iVBORw0KGgoAAAANSUhEUgAA..."
```

- Il modo più semplice è il Builder: clicca **Carica Immagine** nella domanda e l'immagine viene convertita per te.
- È accettato anche il prefisso `data:image/png;base64,`.
- Il Simulator legge anche i vecchi nomi `ExhibitBase64` e `Image`, ma il Builder riconosce solo `ImageBytes`: nei file nuovi usa `ImageBytes`.
- Per convertire un'immagine a mano con PowerShell:

```powershell
[Convert]::ToBase64String([IO.File]::ReadAllBytes("C:\percorso\schema.png")) | Set-Clipboard
```

Nel Simulator il candidato apre l'immagine con il pulsante **Mostra Immagine**, in una finestra ridimensionabile.

---

## 6. Come vengono valutate le risposte

- **Punteggio = risposte corrette ÷ numero di domande × 1000**, arrotondato per difetto. Esempio: 19 corrette su 22 = 863.
- L'esame è **superato** se il punteggio raggiunge il passmark.
- Tutte le domande valgono uguale. Una domanda è corretta solo se lo è **interamente**: tutte le opzioni di una risposta multipla, tutti gli spazi, tutte le destinazioni del drag & drop, tutti i comandi CLI. Non ci sono punteggi parziali.

---

## 7. Usare l'esame nel Simulator

### 7.1 Aprire il file

Trascina il file nella pagina di configurazione o clicca **Sfoglia...**. Il Simulator apre file FreeRange JSON, Moodle XML e Aiken TXT.

### 7.2 Impostazioni

| Impostazione | Descrizione |
|---|---|
| **Passmark / Tempo** | Arrivano dal file, ma puoi cambiarli |
| **Modalità Esame** | Timer attivo, il risultato compare solo alla fine |
| **Modalità Studio** | Verifichi ogni risposta subito e leggi la spiegazione |
| **Tutte / Casuali N. / Intervallo (Da-A)** | Tutte le domande, N domande a caso, oppure un intervallo (ad esempio dalla 1 alla 50) |
| **Smart (ripasso mirato)** (v4.0+) | Le domande che sbagli tornano più spesso (ripetizione spaziata) |
| **Mescola Domande / Mescola Opzioni** | Cambia l'ordine di domande e risposte |
| **Argomenti** | Ti eserciti solo sugli argomenti selezionati |

**(v4.0+)** Il riquadro **I tuoi progressi** mostra il grafico dei punteggi di quell'esame, la padronanza e gli argomenti da rinforzare. **Allena questi argomenti** avvia una sessione solo su quegli argomenti.

### 7.3 Durante l'esame

- Spostati con **Precedente / Successivo** o apri la **Griglia**. Usa **Contrassegna** per tornare più tardi su una domanda.
- **Pausa** ferma il timer. **Salva ed Esci** salva la sessione, così puoi riprenderla in seguito.
- **(v4.0+)**:
  - zoom del testo con **A− / A+** o Ctrl + rotellina;
  - **clic destro** su un'opzione per barrarla;
  - **calcolatrice subnet** e **blocco note**;
  - avviso quando mancano pochi minuti.

### 7.4 Risultati

La pagina dei risultati mostra:

- punteggio ed esito;
- analisi per argomento;
- revisione di tutte le risposte, con le spiegazioni.

**(v4.0+)** In più trovi:

- **analisi dei tempi**, con le domande più lente;
- **Ripassa gli errori**, che ripropone solo le domande sbagliate o senza risposta;
- il **Report PDF**;
- lo storico di tutti i tentativi.

---

## 8. Altri formati supportati

| Formato | Estensione | Tipi di domanda |
|---|---|---|
| **FreeRange (JSON)** | `.json` | Risposta singola, risposta multipla, riempi spazi, drag & drop, CLI |
| **Moodle (XML)** | `.xml` | Risposta singola, risposta multipla, vero/falso, riempi spazi, drag & drop, saggio |
| **Aiken (TXT)** | `.txt` | Solo risposta singola |

Nel Builder puoi cambiare il **Formato File** di un esame: il Builder ti avvisa se alcune domande non si possono salvare nel nuovo formato. Le domande a risposta aperta (saggio) vengono valutate con parole chiave: la risposta deve contenerne almeno un terzo.

---

## 9. Risoluzione dei problemi

| Problema | Soluzione |
|---|---|
| "Nessuna domanda trovata" all'apertura del file | Il file deve contenere l'elenco `Questions` (oppure `Sections` con `Questions`). Controlla come è scritto, comprese le maiuscole |
| Il file non si apre proprio | Il JSON non è valido: cerca virgole finali, virgolette mancanti o `"` non preceduti da `\` dentro il testo. Salva il file in UTF-8 |
| Una risposta multipla giusta risulta sbagliata | Scrivi `"Answers": ["A", "C"]` o `"A,C"`, mai `"AC"` |
| Una domanda a spazi risulta sempre sbagliata | Il numero di `___` nel testo deve essere uguale al numero di risposte |
| Un drag & drop risulta sempre sbagliato | Ogni `Answer` delle destinazioni deve essere identica a uno dei `Draggables` |
| Una domanda CLI risulta sempre sbagliata | Scrivi i comandi richiesti per esteso (`configure terminal`, non `conf t`) e nell'ordine giusto |
| L'immagine non compare | La stringa Base64 deve contenere un file PNG o JPG completo |
| Il Builder non mostra le risposte o l'immagine di una domanda che nel Simulator funziona | Il file usa i vecchi nomi `Blanks` o `ExhibitBase64`: rinominali in `Answers` e `ImageBytes` |
| Statistiche o revisione mostrano la domanda sbagliata | Ogni domanda deve avere un `Id` diverso |

💡 Prima di pubblicare un esame, aprilo nel Builder ed esegui **Controllo qualità (v4.0+)**: trova automaticamente la maggior parte di questi problemi.
