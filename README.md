# Caldaia animata per Home Assistant 🔥

Card con una caldaia animata: la fiamma si muove quando il riscaldamento è acceso, si riduce a una fiammella blu quando è in pausa, il termosifone si scalda e manda onde di calore. Mostra temperatura attuale, obiettivo, temperatura esterna e ha i pulsanti −0,5° / +0,5° / Spegni.

Quando tocchi +0,5° o −0,5° il nuovo obiettivo compare **subito** con la scritta "Invio…", anche se il termostato ci mette un po' a confermare (succede con quelli che passano dal cloud, come Netatmo).

## Cosa serve
- [button-card](https://github.com/custom-cards/button-card) installata da HACS
- Un termostato in Home Assistant (entità `climate.*`)
- Facoltativo: un sensore di temperatura esterna

## Installazione (4 passaggi, in quest'ordine)

### 1. Crea l'helper
**Impostazioni → Dispositivi e servizi → Aiutanti → + Crea aiutante → Numero**
- Nome: `Caldaia obiettivo`
- Minimo `5`, Massimo `30`, Passo `0.5`, Unità `°C`

Controlla che l'ID sia `input_number.caldaia_obiettivo`. Se Home Assistant aggiunge `_2` o simili, usa quell'ID al passaggio 4.

### 2. Crea lo script "regola temperatura"
**Impostazioni → Automazioni e scenari → Script → + Crea script → ⋮ → Modifica in YAML**
Cancella tutto quello che c'è nell'editor, incolla **tutto** il file `caldaia-animata-script-regola-temperatura.yaml` e salva.
L'editor deve finire con `mode: queued`. L'ID deve essere `script.caldaia_regola_temperatura`.

### 3. Crea lo script "accendi spegni"
Come sopra, con il file `caldaia-animata-script-accendi-spegni.yaml`. ID: `script.caldaia_accendi_spegni`.
Se il tuo termostato non usa la modalità `heat` (per esempio usa `auto`), cambia quella parola nello script.

### 4. Aggiungi la card
**Modifica dashboard → Aggiungi card → Manuale**, incolla tutto `caldaia-animata.yaml`.

## Entità da sostituire
Usa **Trova e sostituisci** in tutti e tre i file (card e due script):

| Nel file | Cosa mettere |
|---|---|
| `climate.termostato` | il tuo termostato |
| `sensor.temperatura_esterna` | il tuo sensore di temperatura esterna |
| `input_number.caldaia_obiettivo` | solo se il tuo helper ha un ID diverso |

## Come si usa
- **Tocco sulla card**: apre i controlli del termostato
- **−0,5° / +0,5°**: cambia l'obiettivo (puoi toccare più volte di fila)
- **Spegni / Accendi**: spegne o riaccende il riscaldamento
- **Pressione lunga su un pulsante**: apre i controlli del termostato

## Problemi comuni
- **"Termostato non trovato"**: l'ID `climate.termostato` non è stato sostituito con il tuo.
- **Toccando +0,5° non succede niente**: apri lo script → ⋮ → Tracce. Se manca il passaggio `input_number.set_value`, lo script è stato incollato a metà: rincollalo per intero.
- **Il valore nuovo arriva dopo un minuto**: è il tempo del cloud del termostato; la card mostra comunque subito "Invio…".
