# Guida Utente ALanWaker

Benvenuto in ALanWaker! Un'applicazione minimalista Wake-on-LAN con supporto per Comandi Rapidi e controllo vocale Siri.

## 📱 Utilizzo Base

### Aggiungere un Dispositivo

1. Apri l'app ALanWaker
2. Tocca il pulsante "+" nell'angolo in basso a destra
3. Compila le informazioni del dispositivo:
   - **Nome Dispositivo**: Dai al tuo dispositivo un nome memorabile (es. "Il Mio PC")
   - **Indirizzo MAC**: L'indirizzo MAC dell'adattatore di rete (formato: AA:BB:CC:DD:EE:FF)
   - **Indirizzo IP** (facoltativo): L'indirizzo IP della rete locale del dispositivo
   - **Modalità di Invio**:
     - Modalità Broadcast (consigliato): Invia il pacchetto di risveglio all'intera rete locale
     - Modalità Diretta: Invia il pacchetto di risveglio direttamente all'IP specificato
4. Tocca "Salva"

### Risvegliare un Dispositivo

Nella schermata principale, tocca una scheda dispositivo per inviare il segnale di risveglio.

## 🎯 Utilizzo dei Comandi Rapidi

### Configurazione iOS

1. **Aggiungi Dispositivi in ALanWaker**
   - Assicurati di aver aggiunto i dispositivi che vuoi risvegliare

2. **Pressione Prolungata sull'Icona dell'App**
   - Premi a lungo sull'icona ALanWaker nella schermata home
   - Appariranno fino a 4 dispositivi usati frequentemente come azioni rapide
   - Tocca per risvegliare rapidamente il dispositivo corrispondente

3. **Creare Comandi Rapidi Siri**
   
   Metodo 1: Utilizzando l'App Comandi Rapidi
   - Apri l'app integrata "Comandi Rapidi"
   - Tocca "+" in alto a destra per creare un nuovo comando rapido
   - Tocca "Aggiungi Azione"
   - Cerca "ALanWaker" o "Apri App"
   - Seleziona "Apri App" → Scegli ALanWaker
   - Tocca il nome del comando rapido e rinominalo in "Risveglia il Mio PC"
   - Tocca "Fine"

   Metodo 2: Utilizzando i Suggerimenti Siri
   - Apri "Impostazioni" → "Siri e Ricerca"
   - Trova ALanWaker
   - Aggiungi dai "Comandi Rapidi Suggeriti"

4. **Usa il Controllo Vocale Siri**
   - Dì: "Ehi Siri, risveglia il mio PC"
   - Oppure: "Ehi Siri, esegui risveglia il mio PC"

### Configurazione Android

1. **Pressione Prolungata sull'Icona dell'App**
   - Premi a lungo sull'icona ALanWaker nella schermata home
   - Appariranno fino a 4 dispositivi usati frequentemente come azioni rapide
   - Tocca per risvegliare rapidamente il dispositivo corrispondente

2. **Aggiungi Comandi Rapidi alla Schermata Home**
   - Premi a lungo sull'icona dell'app
   - Trascina l'azione rapida sulla schermata home
   - Crea icone di risveglio con un solo tocco sul desktop

3. **Usa Google Assistant**
   - Dì: "OK Google, apri ALanWaker"
   - Poi tocca il dispositivo che vuoi risvegliare

## 💡 Suggerimenti e Trucchi

### Assicurati che il Dispositivo Supporti Wake-on-LAN

Prima dell'uso, assicurati che il dispositivo di destinazione abbia il Wake-on-LAN abilitato:

**PC Windows:**
1. Apri "Gestione Dispositivi"
2. Trova l'adattatore di rete, fai clic destro e seleziona "Proprietà"
3. Vai alla scheda "Risparmio Energia"
4. Seleziona "Consenti al dispositivo di riattivare il computer"
5. Vai alla scheda "Avanzate"
6. Trova "Wake on Magic Packet" o "Wake on LAN" e imposta su "Abilitato"

**Impostazioni BIOS:**
1. Riavvia il computer ed entra nel BIOS (solitamente Canc o F2)
2. Trova le opzioni di gestione dell'alimentazione
3. Abilita "Wake on LAN" o "PME Event Wake Up"
4. Salva ed esci

### Ottenere l'Indirizzo MAC

**Windows:**
```
Apri il Prompt dei Comandi e digita: ipconfig /all
Cerca "Indirizzo Fisico"
```

**macOS:**
```
Apri il Terminale e digita: ifconfig
Cerca l'indirizzo "ether"
```

**Linux:**
```
Apri il Terminale e digita: ip link show
oppure: ifconfig
```

### Requisiti di Rete

- I dispositivi devono essere sulla stessa rete locale
- Il router deve supportare l'inoltro dei pacchetti broadcast
- Per la modalità diretta, devi conoscere l'indirizzo IP del dispositivo
- Alcuni router potrebbero richiedere la configurazione del port forwarding (porta UDP 9)

## ❓ Domande Frequenti

**D: Perché il risveglio fallisce?**
- Controlla se il dispositivo ha il Wake-on-LAN abilitato
- Verifica che l'indirizzo MAC sia inserito correttamente
- Assicurati che il dispositivo e il telefono siano sulla stessa rete locale
- Prova a cambiare modalità di invio (broadcast/diretta)

**D: Non riesco a trovare ALanWaker nei Comandi Rapidi?**
- Assicurati di aver aperto l'app almeno una volta
- Prova a riavviare il telefono
- Controlla se la tua versione iOS supporta i Comandi Rapidi

**D: Siri non riconosce il comando rapido?**
- Assicurati che il nome del comando rapido sia chiaro e facile da capire
- Prova a registrare nuovamente la frase Siri
- Controlla le impostazioni della lingua di Siri

**D: Posso risvegliare i dispositivi da remoto?**
- Questa app supporta solo il risveglio sulla rete locale
- Il risveglio remoto richiede il port forwarding del router e il supporto DNS dinamico

## 📞 Supporto e Feedback

Se riscontri problemi o hai suggerimenti, invia un Issue su GitHub.

---

Buon divertimento! 🚀
