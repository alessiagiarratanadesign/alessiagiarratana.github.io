# Sito di Alessia Giarratana · Guida

Questa cartella contiene tutto il sito:

| File | Cosa è |
|---|---|
| `index.html` | Il sito intero: struttura, stile, testi, progetti e dati |
| `img/` | Le foto dei progetti e il ritratto (32 immagini) |
| `.nojekyll` | File tecnico vuoto per GitHub Pages: non toccarlo |
| `README.md` | Questa guida |

Il sito non ha bisogno di server né di database: basta caricarlo così com'è.

---

## 1. Mettere il sito online con GitHub Pages (gratis)

**Una volta sola, da computer (consigliato) o da browser del telefono.**

1. Crea un account su **github.com** (gratuito). Scegli bene il nome utente: comparirà nell'indirizzo provvisorio del sito. Esempio: `alessiagiarratana`.
2. In alto a destra: **+ → New repository**.
   - **Repository name**: `alessiagiarratana.github.io` (sostituisci con *il tuo nome utente* seguito da `.github.io`). Così il sito sarà su `https://alessiagiarratana.github.io`.
   - Lascialo **Public** (GitHub Pages gratuito richiede un repository pubblico).
   - Premi **Create repository**.
3. Nella pagina del repository premi **uploading an existing file** (oppure **Add file → Upload files**).
4. Scompatta lo zip sul computer e **trascina dentro tutto il contenuto della cartella**: `index.html`, la cartella `img`, `.nojekyll` e `README.md`.
   - Se `.nojekyll` non si vede (è un file "nascosto"), non è grave: il sito funziona lo stesso.
5. In fondo premi **Commit changes**.
6. Vai su **Settings → Pages** (menu a sinistra).
   - **Source**: *Deploy from a branch*.
   - **Branch**: `main` e cartella `/ (root)` → **Save**.
7. Dopo uno o due minuti, nella stessa pagina compare il link: **Your site is live at https://alessiagiarratana.github.io**.

---

## 2. Modificare il sito senza toccare il codice

Le modifiche si fanno **sul sito online**, con la modalità Modifica integrata.

1. Apri il sito (anche dal telefono).
2. Menu **⋮** in alto a sinistra → **Modifica il sito** (oppure il link "Modifica il sito" in fondo alla pagina).
3. Ora puoi:
   - **cliccare su qualsiasi testo con il bordo tratteggiato** e riscriverlo;
   - **aggiungere un progetto**: pannello → *Progetti* → *Aggiungi progetto*. Compili titolo, ambito, descrizione, dettagli, stile e carichi le foto dalla galleria (la prima foto è la copertina);
   - **modificare o eliminare un progetto**: apri il progetto, sotto la descrizione trovi *Modifica progetto*, *Sposta prima*, *Elimina*;
   - cambiare **colori** (3), **font del nome**, **angoli**, **colonne**;
   - modificare **ambiti**, **formazione, esperienze, software, lingue**, **contatti** e **dati aziendali** (banda in fondo).
4. Il pannello si chiude con **×** e si riapre con il pulsante **Pannello** in basso a destra. **Fine modifica** esce dalla modalità.

> ⚠️ Finché non pubblichi, le modifiche restano **solo nel browser che stai usando** (non le vedono gli altri, né lo stesso sito aperto su un altro dispositivo). Non cancellare i dati del browser prima di aver pubblicato.

---

## 3. Pubblicare le modifiche

1. Nel pannello di modifica, sezione **Pubblica le modifiche** → **Scarica sito aggiornato**. Scarica un nuovo `index.html` con dentro tutte le modifiche (anche le foto nuove).
2. Vai sul repository GitHub → **Add file → Upload files**.
3. Carica il nuovo `index.html` (sostituisce il vecchio) → **Commit changes**.
4. Dopo circa un minuto il sito online è aggiornato.

**Dal telefono funziona uguale:** il file scaricato finisce nella cartella *Download* (Android) o in *File → Download* (iPhone); poi apri github.com dal browser del telefono, entra nel repository e usa *Add file → Upload files*. (Se il menu non compare, attiva "Versione desktop" del browser.)

**Backup:** *Copia dati di backup* copia tutti i contenuti come testo; incollalo in una nota o in un file `.json`. Con *Importa un backup* li ripristini.

**Consigli sulle foto:** il sito riduce automaticamente le foto caricate, ma ognuna aumenta il peso di `index.html`. Meglio 4–8 foto per progetto. Se il pannello segnala "spazio esaurito", pubblica subito e poi continua.

---

## 4. Avere un dominio tuo (es. alessiagiarratana.it)

### Comprare il dominio
Su un registrar a scelta: **Aruba**, **Register.it**, **OVH**, **Namecheap**, **Cloudflare**… Un `.it` o `.com` costa circa 10–20 € l'anno. Per i `.it` serve il codice fiscale.

### Collegarlo a GitHub Pages
1. Nel repository: **Settings → Pages → Custom domain** → scrivi `alessiagiarratana.it` → **Save**. (GitHub crea da solo un file `CNAME` nel repository: non cancellarlo.)
2. Nel pannello del registrar, sezione **DNS** (o "Gestione DNS"), crea questi record:

| Tipo | Nome / Host | Valore |
|---|---|---|
| A | `@` (dominio principale) | `185.199.108.153` |
| A | `@` | `185.199.109.153` |
| A | `@` | `185.199.110.153` |
| A | `@` | `185.199.111.153` |
| CNAME | `www` | `alessiagiarratana.github.io` |

   Cancella eventuali altri record A o "redirect/parcheggio" già presenti per `@` e `www`.
3. Aspetta la propagazione (da pochi minuti a 24 ore). Torna su **Settings → Pages**: quando il controllo DNS è verde, spunta **Enforce HTTPS**.
4. (Consigliato) In **Settings del tuo profilo GitHub → Pages → Add a domain** verifica il dominio, così nessun altro può usarlo su GitHub.

Gli indirizzi IP sopra sono quelli indicati da GitHub nella sua documentazione ("Managing a custom domain for your GitHub Pages site"): se GitHub li cambiasse, vale quanto scritto lì.

### Email con il dominio (facoltativo)
Per avere `ciao@alessiagiarratana.it` serve un servizio email: molti registrar lo includono (es. Aruba), oppure Google Workspace / Zoho Mail. Si aggiungono i record **MX** indicati dal servizio, senza toccare quelli del sito. Poi aggiorna l'email nel pannello *Contatti*.

---

## 5. Prima di pubblicare: cose da completare

- **Dati aziendali** (pannello → *Dati aziendali*): se hai la Partita IVA va indicata sul sito; aggiungi anche PEC e dominio quando li hai.
- **Privacy e cookie policy**: il sito non usa cookie né raccoglie dati (il modulo apre solo l'app di posta di chi scrive), ma carica i font da Google Fonts. Una privacy policy breve è comunque consigliata: puoi crearla con servizi come Iubenda e incollare il link nel pannello.
- **Link Behance**: nel portfolio PDF era tagliato; controlla che sia corretto.
- **Immagini dei moodboard**: contengono foto di riferimento probabilmente non tue; verifica di poterle pubblicare o sostituiscile.
- **Bio**: il secondo paragrafo è una proposta da rivedere.
