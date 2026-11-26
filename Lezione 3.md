## 1. Configurazione elettronica e principi di riempimento

### Atomi polielettronici, carica nucleare efficace e regole di Slater

- **Effetto di schermo negli atomi polielettronici:** Negli atomi con più elettroni, ciascun elettrone risente dell'attrazione del nucleo (carica $+Ze$) e della repulsione interelettronica da parte degli altri elettroni.
    
- **Carica nucleare efficace ($Z_{\text{eff}}$):** Gli elettroni più interni schermano la carica del nucleo per gli elettroni dei gusci più esterni, che percepiscono una carica efficace ridotta:
    

$$Z_{\text{eff}} = Z - S$$

dove $Z$ è il numero atomico e $S$ è la costante di schermo.

  

- **Relazione fondamentale di carica:**
    

$$Z \ge Z_{\text{eff}} \ge 1$$

- **Logica fisica/chimica:** Gli elettroni interni riducono l'attrazione coulombiana esercitata dal nucleo sugli elettroni di valenza, elevandone l'energia rispetto a quella dell'idrogeno monoelettronico.
    
- **Regole empiriche di Slater (1930) per il calcolo di $S$:**
    
    - Si scrive la configurazione elettronica estesa ordinata per gruppi.
        
    - Gli elettroni a destra dell'elettrone considerato contribuiscono con $0$.
        
    - **Per elettroni in orbitali $ns$ o $np$:** altri elettroni dello stesso gruppo $(ns, np)$ contribuiscono con $0,35$; elettroni del guscio $(n-1)$ contribuiscono con $0,85$; elettroni del guscio $(n-2)$ o inferiori contribuiscono con $1,00$.
        
    - **Per elettroni in orbitali $nd$ o $nf$:** altri elettroni del gruppo $(nd, nf)$ contribuiscono con $0,35$; tutti gli elettroni dei gruppi sottostanti contribuiscono con $1,00$.
        

### I principi del riempimento orbitale (Aufbau)

- **Principio dell'Aufbau (costruzione progressiva):** Gli elettroni occupano gli orbitali disponibili in ordine di energia crescente, a partire dall'orbitale $1s$ a minima energia.
    
- **Principio di esclusione di Pauli:** In un atomo non possono esistere due elettroni aventi tutti e quattro i numeri quantici ($n, l, m_l, m_s$) uguali.
    
    - **Capienza massima orbitale:** Ciascun orbitale ($\psi_{n,l,m_l}$) può contenere al massimo $2$ elettroni con spin antiparallelo ($m_s = +\frac{1}{2}$ e $m_s = -\frac{1}{2}$).
        
    - **Logica fisica/chimica:** Lo spin opposto annulla il momento magnetico netto dei due elettroni nello stesso orbitale, minimizzando l'interazione magnetica.
        
- **Regola di Hund (principio della massima molteplicità):** Negli orbitali degeneri (stesso livello di energia, es. i tre orbitali $p$), gli elettroni si dispongono occupando il maggior numero possibile di orbitali con spin paralleli prima di accoppiarsi.
    
    - **Logica fisica/chimica:** Occupare orbitali distinti riduce la repulsione elettrostatica tra cariche omologhe, portando il sistema al minimo contenuto energetico.
        
- **Periodicità e regola dell'ottetto ($ns^2 np^6$):** Completando il riempimento di un periodo si raggiunge la configurazione $ns^2 np^6$ ($8$ elettroni di valenza), propria dei gas nobili, che conferisce massima stabilità chimica al sistema.
    

Plaintext

```
REGOLE DI CONFIGURAZIONE ELETTRONICA
├── Principio dell'Aufbau → Riempimento ad energia crescente (1s, 2s, 2p...)
├── Principio di Pauli → Max 2 e⁻ per orbitale con spin antiparallelo (↑↓)
└── Regola di Hund → Orbitali degeneri occupati prima con spin paralleli (↑ ↑ ↑)
```

> 📝 **ESERCIZI DA FARE QUI:** Determinazione della configurazione elettronica fondamentale per atomi neutri e ioni (es. $\text{Mg}$, $\text{Rb}$, $\text{Cl}$, $\text{Zn}$, $\text{Mg}^{2+}$, $\text{Cl}^-$) mediante l'applicazione delle regole di Aufbau, Pauli e Hund.
> 
>   

- 🔑 **CONCETTO CHIAVE:** La carica nucleare efficace $Z_{\text{eff}} = Z - S$ determina le energie reali degli orbitali negli atomi polielettronici.
    
- ⚠️ **ECCEZIONE / TRAPPOLA D'ESAME:** Non confondere il numero quantico principale $n$ con l'ordine energetico di riempimento: ad esempio l'orbitale $4s$ ha energia inferiore al $3d$ e viene riempito prima.
    
- 💡 **REGOLA PRATICA:** Per calcolare la costante di schermo $S$ con le regole di Slater, gli elettroni a destra dell'elettrone bersaglio contano sempre $0$.
    

**Colpo d'occhio finale**

  

- **Carica efficace:** $Z_{\text{eff}} = Z - S$ con $Z \ge Z_{\text{eff}} \ge 1$.
    
- **Principio di Pauli:** Max $2 \ \text{e}^-$ per orbitale con spin opposti ($m_s = \pm \frac{1}{2}$).
    
- **Regola di Hund:** Orbitali degeneri popolati prima singolarmente con spin paralleli.
    
- **Configurazione ottetto:** $ns^2 np^6$ ($8 \ \text{e}^-$ di valenza, massima stabilità).
    

## 2. Introduzione al legame chimico e classificazione generale

### Origine della formazione del legame chimico

- **Tendenza al minimo contenuto energetico:** Gli atomi isolati reagiscono spontaneamente per formare legami chimici se la formazione della molecola o del reticolo comporta una riduzione complessiva dell'energia potenziale del sistema ($\Delta E < 0$).
    

$$\text{Atomi separati (energia alta)} \rightarrow \text{Legame chimico} \rightarrow \text{Composto (energia minima e stabile)}$$

- **Logica fisica/chimica:** La formazione del legame sviluppa energia verso l'ambiente poiché le forze attrattive nucleo-elettrone prevalgono sulle repulsioni elettrone-elettrone e nucleo-nucleo.
    
- **Simbologia di Lewis:** Rappresentazione grafica degli elettroni del guscio di valenza ($ns, np$) tramite punti disposti attorno al simbolo chimico dell'elemento.
    

### Classificazione dei legami chimici

- **Legami forti (intramolecolari / interatomici):** Coinvolgono interazioni dirette tra atomi o ioni per formare reticoli o molecole, con energie di legame comprese tra $200 \ \text{kJ/mol}$ e $1000 \ \text{kJ/mol}$.
    
    - **Legame ionico:** Trasferimento completo di elettroni (reticolo cristallino).
        
    - **Legame covalente:** Condivisione di coppie di elettroni (molecole o solidi covalenti).
        
    - **Legame metallico:** Cationi immersi in un mare di elettroni delocalizzati.
        
- **Legami deboli (intermolecolari):** Interazioni elettrostatiche tra molecole già formate che determinano lo stato di aggregazione della materia.
    
    - **Legame a idrogeno:** Energia compresa tra $10 \ \text{kJ/mol}$ e $40 \ \text{kJ/mol}$.
        
    - **Legami dipolari (Van der Waals):** Energia compresa tra $1 \ \text{kJ/mol}$ e $9 \ \text{kJ/mol}$.
        

Plaintext

```
CLASSIFICAZIONE DEI LEGAMI CHIMICI
├── Legami Forti (200 - 1000 kJ/mol: tra atomi o ioni)
│   ├── Legame Ionico (trasferimento e⁻ → reticolo cristallino)
│   ├── Legame Covalente (condivisione e⁻ → molecola)
│   └── Legame Metallico (reticolo cationi + e⁻ delocalizzati)
└── Legami Deboli (1 - 40 kJ/mol: tra molecole)
    ├── Legame a Idrogeno (10 - 40 kJ/mol)
    └── Legami Dipolari / Van der Waals (1 - 9 kJ/mol)
```

|**Tipo di legame**|**Entità coinvolte**|**Energia tipica (kJ/mol)**|**Struttura risultante**|
|---|---|---|---|
|**Ionico**|Cationi metallici + anioni non-metallici|$300 - 1000 \ \text{kJ/mol}$|Reticolo cristallino ionico (adirezionale)|
|**Covalente**|Non-metalli (condivisione di $\text{e}^-$)|$200 - 1000 \ \text{kJ/mol}$|Molecole isolate o reticoli covalenti|
|**Metallico**|Cationi metallici + elettroni delocalizzati|$200 - 800 \ \text{kJ/mol}$|Cristallo metallico|
|**A idrogeno**|Dipoli fortemente polarizzati ($\text{H-F, H-O, H-N}$)|$10 - 40 \ \text{kJ/mol}$|Aggregati intermolecolari|
|**Dipolare**|Dipoli permanenti o indotti|$1 - 9 \ \text{kJ/mol}$|Interazioni intermolecolari deboli|

- 🔑 **CONCETTO CHIAVE:** Un legame chimico si forma unicamente se il contenuto energetico dei prodotti è inferiore a quello degli atomi separati isolati.
    
- ⚠️ **ECCEZIONE / TRAPPOLA D'ESAME:** I gas nobili (VIII gruppo, $ns^2 np^6$) esistono in natura come atomi monoatomici isolati perché possiedono già l'ottetto e il minimo contenuto energetico.
    
- 💡 **REGOLA PRATICA:** Nei legami chimici sono coinvolti esclusivamente gli elettroni del guscio di valenza più esterno ($ns, np$).
    

**Colpo d'occhio finale**

  

- **Criterio di legame:** $\Delta E < 0$ (sviluppo di energia, stabilità massima).
    
- **Legami forti:** Ionico, covalente, metallico ($200 - 1000 \ \text{kJ/mol}$).
    
- **Legami deboli:** Idrogeno ($10 - 40 \ \text{kJ/mol}$), dipolari ($1 - 9 \ \text{kJ/mol}$).
    
- **Elettroni coinvolti:** Esclusivamente elettroni di valenza.
    

## 3. Il legame ionico ed energia reticolare

### Meccanismo di formazione del legame ionico

- **Trasferimento elettronico:** Avviene tra un elemento metallico a bassa energia di ionizzazione ($\text{IE}$) che cede elettroni e un elemento non-metallico ad alta affinità elettronica ($\text{EA}$) che li acquista:
    

$$\text{Metallo (bassa IE)} \xrightarrow{-\text{e}^-} \text{Catione (es. } \text{Na}^+\text{)} \quad \text{e} \quad \text{Non-metallo (alta EA)} \xrightarrow{+\text{e}^-} \text{Anione (es. } \text{Cl}^-\text{)}$$

- **Logica fisica/chimica:** Il catione cede elettroni assumendo la configurazione del gas nobile che lo precede; l'anione acquista elettroni assumendo quella del gas nobile che lo segue, raggiungendo entrambi l'ottetto stabile.
    
- **Adirezionalità dell'attrazione coulombiana:** Il legame ionico non forma molecole isolate, ma una rete tridimensionale ordinata di anioni e cationi alternati detta reticolo o cristallo ionico.
    

### Energia reticolare ($E_p$)

- **Definizione di energia reticolare:** L'energia rilasciata durante la formazione di una mole di solido cristallino ionico a partire dai suoi ioni gassosi separati a distanza infinita.
    
- **Energia potenziale coulombiana 1D:** Per una catena monodimensionale di ioni alternati a distanza $d$:
    

$$E_p = \frac{z_1 z_2 e^2}{4\pi \varepsilon_0 d} \cdot \left( 1 - \frac{1}{2} + \frac{1}{3} - \frac{1}{4} \dots \right) = -\frac{z^2 e^2}{4\pi \varepsilon_0 d} \ln 2$$

- **Energia reticolare tridimensionale (equazione con costante di Madelung $A$):** Moltiplicando per la coordinazione tridimensionale e per il Numero di Avogadro $N_A$:
    

$$E_p = -A \cdot \frac{N_A z^2 e^2}{4\pi \varepsilon_0 d}$$

dove $A$ è la costante di Madelung (dipendente dalla geometria del reticolo), $z$ è la carica degli ioni e $d = r_{\text{catione}} + r_{\text{anione}}$ è la distanza internucleare.

  

- **Logica fisica/chimica:** L'energia potenziale reticolare $E_p$ è sempre negativa poiché l'attrazione elettrostatica globale tra cariche opposte supera le repulsioni tra ioni omologhi.
    
- **Fattori che determinano l'energia reticolare:**
    
    1. **Carica degli ioni ($z_1, z_2$):** L'energia reticolare aumenta al crescere del prodotto delle cariche ioniche (fattore dominante).
        
    2. **Raggio ionico ($r$):** L'energia reticolare diminuisce all'aumentare della somma dei raggi ionici $d = r_{\text{catione}} + r_{\text{anione}}$.
        
- **Catene causa-effetto:**
    
    - Aumento delle cariche ioniche ($z_1 \cdot z_2$) $\rightarrow$ maggiore forza attrattiva coulombiana $\rightarrow$ aumento dell'energia reticolare.
        
    - Aumento dei raggi ionici ($r$) $\rightarrow$ maggiore distanza tra i centri nucleari $d$ $\rightarrow$ diminuzione dell'energia reticolare.
        

> 📝 **ESERCIZI DA FARE QUI:** Confronto qualitativo dell'energia reticolare e della temperatura di fusione tra composti ionici differenti sulla base delle cariche ioniche e dei raggi (es. confronto tra $\text{MgS}$ e $\text{LiF}$, oppure tra $\text{CaO}$ e $\text{Na}_2\text{S}$).
> 
>   

### Influenza dell'energia reticolare sulle proprietà fisiche

- **Temperatura di fusione ed ebollizione:** Legami ionici più forti (maggiore energia reticolare) richiedono un apporto termico superiore per essere spezzati, determinando temperature di fusione elevate.
    
- **Durezza e volatilità:** Solidi con alta energia reticolare presentano durezza elevata e bassissima volatilità.
    

|**Composto ionico**|**Carica catione / anione**|**Somma raggi ionici (d)**|**Energia reticolare (ΔHret​)**|**Temperatura di fusione**|
|---|---|---|---|---|
|**$\text{LiF}$**|$+1 / -1$|Piccola|$1046 \ \text{kJ/mol}$|Alta|
|**$\text{MgS}$**|$+2 / -2$|Piccola|$3406 \ \text{kJ/mol}$|Molto più alta|
|**$\text{Na}_2\text{S}$**|$+1 / -2$|Intermedia|Intermedia|Minore di $\text{CaO}$|
|**$\text{CaO}$**|$+2 / -2$|Piccola|$3461 \ \text{kJ/mol}$|Maggiore di $\text{Na}_2\text{S}$|

- 🔑 **CONCETTO CHIAVE:** La grandezza della carica ionica $z$ è il primo e più influente fattore che determina l'entità dell'energia reticolare.
    
- ⚠️ **ECCEZIONE / TRAPPOLA D'ESAME:** Nel legame ionico NON esiste la molecola singola; parlare di "molecola di $\text{NaCl}$" è un errore concettualmente grave, trattandosi di un reticolo aperto continuo.
    
- 💡 **REGOLA PRATICA:** Per stabilire quale composto ionico ha il punto di fusione più alto: analizzare prima le cariche degli ioni (cariche $+2/-2 > +1/-1$); a parità di carica, scegliere il composto con gli ioni più piccoli.
    

**Colpo d'occhio finale**

  

- **Natura legame ionico:** Trasferimento elettronico, forza coulombiana adirezionale, reticolo cristallino.
    
- **Formula energia reticolare:** $E_p = -A \frac{N_A z^2 e^2}{4\pi \varepsilon_0 d}$.
    
- **Dipendenza $E_p$:** Direttamente proporzionale alle cariche $z_1 \cdot z_2$, inversamente proporzionale alla distanza $d$.
    
- **Impatto macroscopico:** Alte cariche $\rightarrow$ alta energia reticolare $\rightarrow$ alto punto di fusione e durezza.
    

## 4. Il legame covalente secondo Lewis, ordine ed energia di legame

### Il modello di Lewis per il legame covalente

- **Condivisione di coppie elettroniche:** Si forma tra atomi non-metallici ad alta elettronegatività mediante la compartecipazione di una o più coppie di elettroni di valenza per raggiungere la configurazione del gas nobile ($ns^2 np^6$).
    
- **Direzionalità del legame covalente:** A differenza del legame ionico, il legame covalente è direzionale e porta alla formazione di molecole discrete e isolate.
    
- **Coppie di legame e coppie solitarie (non leganti):**
    
    - **Coppia di legame:** Coppia di elettroni condivisa tra due atomi (rappresentata da un trattino $-$).
        
    - **Coppia solitaria (lone pair):** Coppia di elettroni di valenza appartenente a un singolo atomo non impegnata in legami.
        

Plaintext

```
TIPI DI COPPIE ELETTRONICHE
├── Coppia di Legame (CL) → Elettroni condivisi tra due atomi (A - B)
└── Coppia Solitaria / Lone Pair (CS) → Elettroni non condivisi su un singolo atomo (:A)
```

### Ordine, lunghezza ed energia di legame

- **Ordine di legame:** Numero di coppie di elettroni condivise tra due atomi:
    
    - **Legame singolo:** Condivisione di $1$ sola coppia di elettroni (ordine $= 1$, es. $\text{H}-\text{H}$, $\text{Cl}-\text{Cl}$).
        
    - **Legame doppio:** Condivisione di $2$ coppie di elettroni (ordine $= 2$, es. $\text{O}=\text{O}$, $\text{CO}_2$).
        
    - **Legame triplo:** Condivisione di $3$ coppie di elettroni (ordine $= 3$, es. $\text{N}\equiv\text{N}$, $\text{H}-\text{C}\equiv\text{N}$).
        
- **Distanza (o lunghezza) di legame:** Distanza tra i centri dei nuclei dei due atomi legati corrispondente al minimo dell'energia potenziale.
    
- **Energia di legame (di dissociazione):** Energia necessaria da fornire per rompere una mole di legami portando gli atomi a distanza infinita.
    
- **Catena causa-effetto:** Aumento dell'ordine di legame ($1 \rightarrow 2 \rightarrow 3$) $\rightarrow$ maggiore densità elettronica interatomica $\rightarrow$ accorciamento della distanza ed aumento dell'energia di legame.
    

|**Tipo di legame (C−C)**|**Ordine di legame**|**Energia di legame (kJ/mol)**|**Lunghezza di legame (A˚) / (pm)**|
|---|---|---|---|
|**Singolo ($\text{C}-\text{C}$)**|$1$|$347 \ \text{kJ/mol}$|$1,54 \ \text{\AA}$ ($154 \ \text{pm}$)|
|**Doppio ($\text{C}=\text{C}$)**|$2$|$598 \ \text{kJ/mol}$|$1,34 \ \text{\AA}$ ($134 \ \text{pm}$)|
|**Triplo ($\text{C}\equiv\text{C}$)**|$3$|$812 \ \text{kJ/mol}$|$1,20 \ \text{\AA}$ ($120 \ \text{pm}$)|

### Il legame covalente dativo (o datore-accettore)

- **Definizione di legame dativo:** Particolare legame covalente in cui la coppia di elettroni condivisa viene fornita interamente da un solo atomo (atomo datore) ad un altro atomo che dispone di un orbitale vuoto nel guscio esterno (atomo accettore).
    
- **Condizioni d'esistenza:**
    
    1. L'atomo datore deve possedere almeno una coppia solitaria di non legame.
        
    2. L'atomo accettore deve possedere un orbitale vuoto di valenza ed essere tendenzialmente più elettronegativo.
        
- **Rappresentazione simbolica:** Si indica con una freccia ($\rightarrow$) orientata dal datore all'accettore, ma una volta formato è del tutto indistinguibile da un normale legame covalente.
    
    - **Esempi di specie con legame dativo:** Ione ammonio ($\text{NH}_4^+$), acido cloroso ($\text{HClO}_2$), biossido di zolfo ($\text{SO}_2$), triossido di zolfo ($\text{SO}_3$).
        
    - **Logica fisica/chimica:** Il dispendio energetico necessario all'accettore per promuovere elettroni e rendere disponibile un orbitale vuoto è ampiamente compensato dall'energia stabilizzante rilasciata durante la formazione del legame.
        

> 📝 **ESERCIZI DA FARE QUI:** Scrittura delle strutture di Lewis per molecole neutre e ioni poliatomici semplici (es. $\text{H}_2\text{O}$, $\text{NH}_3$, $\text{CO}_2$, $\text{NH}_4^+$, $\text{HClO}_2$), evidenziando coppie di legame, coppie solitarie e presenza di legami dativi.
> 
>   

- 🔑 **CONCETTO CHIAVE:** All'aumentare dell'ordine di legame, la lunghezza del legame diminuisce e la sua energia aumenta in proporzione.
    
- ⚠️ **ECCEZIONE / TRAPPOLA D'ESAME:** La teoria di Lewis definisce il numero e la natura dei legami ma non fornisce alcuna informazione sulla geometria tridimensionale della molecola.
    
- 💡 **REGOLA PRATICA:** I legami dativi si formano comunemente quando ossiacidi o ossidi di non-metalli aggiungono atomi di ossigeno mantenendo l'ottetto dell'atomo centrale.
    

**Colpo d'occhio finale**

  

- **Legame covalente:** Condivisione $\text{e}^-$, direzionale, formazione di molecole.
    
- **Correlazione legami:** Ordine $3 > 2 > 1 \implies \text{Energia } 3 > 2 > 1 \implies \text{Distanza } 3 < 2 < 1$.
    
- **Legame datore-accettore:** Datore (coppia solitaria) $\rightarrow$ Accettore (orbitale vuoto).
    
- **Limite di Lewis:** Valido per la connettività, cieco per la geometria spaziale.
    

## 5. Eccezioni alla regola dell'ottetto, risonanza e carica formale

### Le tre classi di eccezione alla regola dell'ottetto

1. **Specie con elettroni spaiati (radicali):**
    
    - Molecole contenenti un numero dispari complessivo di elettroni di valenza che non possono soddisfare l'ottetto per tutti gli atomi.
        
    - **Proprietà dei radicali:** Presentano un elettrone spaiato, sono fortemente paramagnetici ed estremamente reattivi (es. monossido di azoto $\text{NO}$, biossido di azoto $\text{NO}_2$).
        
    - **Equilibrio termico $\text{NO}_2 \rightleftharpoons \text{N}_2\text{O}_4$:** Il biossido di azoto $\text{NO}_2$ (paramagnetico, colore bruno) dimerizza a bassa temperatura formando il tetraossido di azoto $\text{N}_2\text{O}_4$ (diamagnetico, incolore).
        
    - **Anomalia della molecola di ossigeno ($\text{O}_2$):** Descritto da Lewis come $\text{O}=\text{O}$, sperimentalmente presenta comportamento biradicalico con $2$ elettroni spaiati (spiegabile unicamente mediante la Teoria degli Orbitali Molecolari).
        
2. **Ottetti incompleti (elettron-poveri):**
    
    - Tipico dei composti del Berillio ($\text{Be}: 1s^2 2s^2$) e del Boro ($\text{B}: 1s^2 2s^2 2p^1$).
        
    - **Esempi:** Cloruro di berillio $\text{BeCl}_2$ ($4$ elettroni attorno a $\text{Be}$); trifluoruro di boro $\text{BF}_3$ ($6$ elettroni attorno a $\text{B}$).
        
3. **Ottetti espansi (ipervalenza):**
    
    - Riguarda gli elementi non-metallici appartenenti al terzo periodo o superiori ($n \ge 3$, es. $\text{P}, \text{S}, \text{Cl}, \text{As}, \text{Se}$).
        
    - **Meccanismo di espansione:** Avendo $n \ge 3$, questi elementi possono accedere agli orbitali $d$ vuoti energeticamente vicini, accomodando attorno all'atomo centrale $10$ o $12$ elettroni.
        
    - **Esempi:** Pentacloruro di fosforo $\text{PCl}_5$ ($10 \ \text{e}^-$ attorno a $\text{P}$); esafluoruro di zolfo $\text{SF}_6$ ($12 \ \text{e}^-$ attorno a $\text{S}$).
        

Plaintext

```
ECCEZIONI ALLA REGOLA DELL'OTTETTO
├── Radicali (e⁻ dispari/spaiati → paramagnetici, es. NO, NO₂, O₂ biradicale)
├── Ottetti Incompleti (elementi gruppo 2 e 13 → BeCl₂ con 4 e⁻, BF₃ con 6 e⁻)
└── Ottetti Espansi (n ≥ 3 → accesso agli orbitali d vuoti, es. PCl₅ con 10 e⁻, SF₆ con 12 e⁻)
```

### La risonanza (ibrido di risonanza)

- **Definizione di risonanza:** Si verifica quando la struttura di una molecola o ione poliatomico non può essere rappresentata accuratamente da una singola struttura di Lewis, ma da due o più strutture risonanti (o limite) equivalenti collegate da una doppia freccia ($\leftrightarrow$).
    
- **Natura reale della molecola:** La specie reale non oscilla tra le strutture limite, ma è un singolo ibrido di risonanza intermedio continuo.
    
    - **Esempi di risonanza:** Ione nitrato ($\text{NO}_3^-$ con $3$ legami equivalenti di lunghezza $124 \ \text{pm}$ e ordine di legame $1,33$); ione acetato ($\text{CH}_3\text{COO}^-$); benzene ($\text{C}_6\text{H}_6$ con anello ad elettroni delocalizzati); biossido di zolfo ($\text{SO}_2$).
        

### La carica formale ($CF$)

- **Definizione di carica formale:** Carica ipotetica assegnata a ciascun atomo in una struttura di Lewis assumendo che tutti i legami siano perfettamente covalenti e gli elettroni condivisi equamente:
    

$$CF = V - \left( S + \frac{1}{2} L \right)$$

dove $V$ è il numero di elettroni di valenza dell'atomo libero, $S$ è il numero di elettroni solitari non leganti e $L$ è il numero di elettroni di legame ($\frac{1}{2} L$ equivale al numero di legami attorno all'atomo).

  

- **Criteri per la struttura di Lewis più stabile:**
    
    1. La struttura con cariche formali più vicine a zero è la più stabile.
        
    2. Le eventuali cariche formali negative devono risiedere sugli atomi più elettronegativi.
        
    3. Evitare strutture con cariche formali dello stesso segno su atomi adiacenti.
        

> 📝 **ESERCIZI DA FARE QUI:** Calcolo delle cariche formali per gli atomi in strutture di Lewis alternative (es. $\text{SO}_2$, $\text{SO}_3$, $\text{H}_2\text{SO}_4$, $\text{H}_3\text{PO}_4$, $\text{PF}_5$, $\text{SOCl}_2$, $\text{NI}_3$) e selezione della struttura limite dominante e più stabile.
> 
>   

- 🔑 **CONCETTO CHIAVE:** Gli ottetti espansi sono possibili unicamente per gli elementi dal terzo periodo in poi ($n \ge 3$) grazie alla presenza degli orbitali $d$ accessibili.
    
- ⚠️ **ECCEZIONE / TRAPPOLA D'ESAME:** Gli elementi del secondo periodo ($\text{C}, \text{N}, \text{O}, \text{F}$) NON possono MAI espandere l'ottetto poiché non dispongono di orbitali $d$ nel loro guscio di valenza ($n=2$).
    
- 💡 **REGOLA PRATICA:** La somma delle cariche formali di tutti gli atomi in una molecola neutra deve valere $0$; in uno ione poliatomico deve eguagliare la carica netta dello ione.
    

**Colpo d'occhio finale**

  

- **Eccezioni ottetto:** Radicali ($\text{e}^-$ spaiati), incompleti ($\text{Be}, \text{B}$), espansi ($n \ge 3$ con orbitali $d$).
    
- **Risonanza:** Ibrido reale intermedio tra strutture limite ($\leftrightarrow$).
    
- **Carica formale:** $CF = V - S - \text{legami}$; la struttura più stabile minimizza le cariche formali.
    

## 6. Elettronegatività e polarità del legame

### L'elettronegatività ($\chi$)

- **Definizione di elettronegatività:** Proprietà periodica che misura la relativa tendenza di un atomo in una molecola ad attrarre verso di sé gli elettroni di legame condivisi.
    
- **Andamento nella Tavola Periodica:**
    
    - **Lungo un periodo (da sinistra a destra):** Aumenta.
        
    - **Lungo un gruppo (dall'alto verso il basso):** Diminuisce.
        
- **Catena causa-effetto:** Aumento di $Z_{\text{eff}}$ e riduzione del raggio $\rightarrow$ maggiore attrazione sugli elettroni di legame $\rightarrow$ aumento di $\chi$.
    
- **L'elemento più elettronegativo:** Fluoro ($\text{F}$, $\chi = 4,0$); gli elementi meno elettronegativi sono i metalli alcalini (es. Cesio $\text{Cs}$, Francio $\text{Fr}$).
    

Plaintext

```
ANDAMENTO DELL'ELETTRONEGATIVITÀ (χ)
├── Lungo il Periodo (da SX a DX) → AUMENTA (Aumento Z_eff)
└── Lungo il Gruppo (dall'ALTO al BASSO) → DIMINUISCE (Aumento raggio atomico)
```

### Scala di polarità dei legami

- **Differenza di elettronegatività ($\Delta \chi = \vert{}\chi_A - \chi_B\vert{}$):** Determina il carattere percentuale ionico o covalente del legame chimico:
    
    - **Legame covalente puro (o apolare):** $\Delta \chi = 0$ (es. $\text{H}_2, \text{O}_2, \text{Cl}_2$). Gli elettroni sono condivisi in modo perfettamente simmetrico.
        
    - **Legame covalente polare:** $0 < \Delta \chi < 1,9$. Gli elettroni sono spostati verso l'atomo più elettronegativo, creando una parziale carica negativa ($\delta^-$) su di esso e una parziale carica positiva ($\delta^+$) sull'altro.
        
    - **Legame ionico:** $\Delta \chi \ge 1,9$. Il trasferimento elettronico è pressoché totale.
        

|**Differenza di elettronegatività (Δχ)**|**Tipologia di legame**|**Distribuzione della carica**|**Esempi caratteristici**|
|---|---|---|---|
|$\Delta \chi = 0$|**Covalente puro / apolare**|Perfettamente simmetrica|$\text{H}_2$, $\text{Cl}_2$, $\text{N}_2$|
|$0 < \Delta \chi < 0,4$|**Covalente poco polare**|Quasi simmetrica|$\text{C}-\text{H}$|
|$0,4 \le \Delta \chi < 1,9$|**Covalente polare**|Asimmetrica ($\delta^+ - \delta^-$)|$\text{H}-\text{Cl}$, $\text{H}_2\text{O}$|
|$\Delta \chi \ge 1,9$|**Ionico**|Trasferimento elettronico|$\text{NaCl}$, $\text{LiF}$|

> 📝 **ESERCIZI DA FARE QUI:** Calcolo della differenza di elettronegatività $\Delta \chi$ e classificazione del tipo di legame (covalente puro, covalente polare, ionico) per diverse coppie di atomi (es. $\text{H}-\text{F}$, $\text{H}-\text{Cl}$, $\text{H}-\text{Br}$, $\text{H}-\text{I}$).
> 
>   

- 🔑 **CONCETTO CHIAVE:** L'elettronegatività non è una proprietà dell'atomo isolato, ma misura la sua capacità attrattiva all'interno di un legame chimico.
    
- ⚠️ **ECCEZIONE / TRAPPOLA D'ESAME:** La soglia $\Delta \chi = 1,9$ è convenzionale: il passaggio tra legame covalente polare e ionico è una transizione continua senza netto gradino.
    
- 💡 **REGOLA PRATICA:** Il legame tra Carbonio e Idrogeno ($\text{C}-\text{H}$) ha $\Delta \chi \approx 0,4$ ed è considerato convenzionalmente apolare.
    

**Colpo d'occhio finale**

  

- **Elettronegatività:** Tendenza ad attrarre gli elettroni di legame; massimo in $\text{F}$ ($4,0$).
    
- **Legame covalente puro:** $\Delta \chi = 0$ (condivisione simmetrica).
    
- **Legame covalente polare:** $0 < \Delta \chi < 1,9$ (presenza di cariche parziali $\delta^+, \delta^-$).
    
- **Legame ionico:** $\Delta \chi \ge 1,9$ (prevalenza di attrazione coulombiana).
    
- **Variazione periodica:** Aumenta verso destra lungo i periodi, diminuisce verso il basso lungo i gruppi.
    

## 7. Teorie quantistiche del legame: Valence Bond (VB) e Orbitali Molecolari (MO)

### Teoria del legame di valenza (Valence Bond, VB)

- **Sovrapposizione di orbitali atomici:** Il legame covalente si forma quando due orbitali atomici parzialmente riempiti si sovrappongono nello spazio, accoppiando i due elettroni con spin antiparallelo.
    
- **Tipi di sovrapposizione:**
    
    - **Legame $\sigma$ (sigma):** Sovrapposizione frontale lungo l'asse internucleare, a simmetria cilindrica (legame più forte).
        
    - **Legame $\pi$ (pi greco):** Sovrapposizione laterale tra due orbitali $p$ paralleli sopra e sotto il piano nodale (legame più debole).
        

### Teoria degli orbitali molecolari (Molecular Orbital, MO)

- **Combinazione lineare di orbitali atomici (LCAO):** Gli orbitali atomici di partenza si combinano matematicamente per formare orbitali molecolari estesi all'intera molecola.
    
    - **Orbitale molecolare legante ($\sigma, \pi$):** Energia inferiore rispetto agli orbitali atomici originari; aumenta la densità elettronica nella regione internucleare.
        
    - **Orbitale molecolare antilegante ($\sigma^*, \pi^*$):** Energia superiore rispetto agli orbitali atomici originari; presenta un piano nodale tra i nuclei destabilizzando la molecola.
        
- **I concetti di HOMO e LUMO:**
    
    - **HOMO (Highest Occupied Molecular Orbital):** Orbitale molecolare ad energia più alta occupato da elettroni.
        
    - **LUMO (Lowest Unoccupied Molecular Orbital):** Orbitale molecolare ad energia più bassa non occupato.
        

Plaintext

```
TEORIA DEGLI ORBITALI MOLECOLARI (LCAO)
2 Orbitali Atomici (OA)
├── 1 Orbitale Molecolare Legante (σ / π) → Energia MINORE rispetto agli OA (stabile)
└── 1 Orbitale Molecolare Antilegante (σ* / π*) → Energia MAGGIORE rispetto agli OA (destabilizzante)
```

|**Criterio di confronto**|**Teoria di Lewis**|**Teoria Valence Bond (VB)**|**Teoria Orbitali Molecolari (MO)**|
|---|---|---|---|
|**Natura dell'elettrone**|Particella puntiforme (punti)|Nube di carica localizzata tra $2$ atomi|Onda delocalizzata su tutta la molecola|
|**Spiegazione dei legami**|Regola dell'ottetto ed elettroni condivisi|Sovrapposizione di orbitali atomici ($\sigma, \pi$)|Riempimento di orbitali leganti e antileganti|
|**Limitazione principale**|Non spiega geometria e paramagnetismo di $\text{O}_2$|Tratta con difficoltà gli elettroni delocalizzati|Calcolo matematico complesso|

> 📝 **ESERCIZI DA FARE QUI:** Scrittura dei diagrammi dei livelli energetici e delle configurazioni elettroniche degli orbitali molecolari per molecole e ioni biatomici omonucleari del primo e secondo periodo (es. $\text{H}_2$, $\text{H}_2^+$, $\text{He}_2^+$, $\text{Li}_2$).
> 
>   

- 🔑 **CONCETTO CHIAVE:** La combinazione di $N$ orbitali atomici genera sempre esattamente $N$ orbitali molecolari ($N/2$ leganti e $N/2$ antileganti).
    
- ⚠️ **ECCEZIONE / TRAPPOLA D'ESAME:** L'esistenza della molecola di $\text{He}_2$ è impossibile perché i $2$ elettroni nell'orbitale legante $\sigma_{1s}$ sono completamente annullati dai $2$ elettroni nell'antilegante $\sigma^*_{1s}$.
    
- 💡 **REGOLA PRATICA:** Un legame molecolare è stabile solo se il numero di elettroni negli orbitali leganti è superiore a quello negli orbitali antileganti.
    

**Colpo d'occhio finale**

- **Legame $\sigma$ e $\pi$ (VB):** Sovrapposizione frontale ($\sigma$, forte) vs. laterale ($\pi$, debole).
    
- **Orbitali molecolari (MO):** Formazione di orbitali leganti (energia minore) e antileganti (energia maggiore).
    
- **Definizioni orbitali:** HOMO (orbitale pieno ad alta energia), LUMO (primo orbitale vuoto).
    
- **Stabilità molecolare:** Esiste se $N_{\text{leganti}} > N_{\text{antileganti}}$.
    
- **Spiegazione paramagnetismo:** La teoria MO giustifica le proprietà magnetiche reali di $\text{O}_2$.