# ⚙️ Configuration Server (GitOps Hub)

Il **Config Server** è il cuore centralizzato della gestione delle configurazioni dell'intero ecosistema. Sviluppato con **Spring Cloud Config Server** e protetto da **Spring Security**, implementa un approccio **GitOps** in cui i file di proprietà applicativa sono isolati dal codice sorgente e gestiti in modo sicuro.

---

## 🚀 Architettura GitOps & Competenze Dimostrate

* **Decoupling Totale (Separazione dei Segreti):** Seguendo i principi della *Twelve-Factor App*, nessun microservizio contiene password, chiavi segrete o stringhe di connessione nei propri archivi locali o nel codice sorgente.
* **Integrazione con Repository Git Privato:** Il server è configurato per connettersi dinamicamente tramite HTTPS a un repository **Bitbucket privato** (`microservices-config`) contenente esclusivamente i file `.properties` di ciascun servizio.
* **Sicurezza a Due Livelli (Zero-Trust):**
  1. **Inbound (Verso i microservizi):** Il Config Server espone i dati tramite endpoint protetti da autenticazione Basic (Spring Security). I microservizi devono autenticarsi per leggere le proprie configurazioni.
  2. **Outbound (Verso Bitbucket):** Il server si autentica su Bitbucket utilizzando una **App Password** restrittiva con permessi di sola lettura, iniettata tramite variabili d'ambiente.
* **Caching Intelligente:** Al boot, il server clona il repository privato in una directory temporanea locale. Se Bitbucket dovesse essere momentaneamente irraggiungibile, il server continua a servire l'ultima configurazione valida nota, garantendo l'alta affidabilità.

---

## 🛡️ Gestione Sicura delle Credenziali (Environment Variables)

Per evitare il *Credential Leakage*, il file `application.properties` locale del Config Server non contiene password in chiaro. Utilizza il meccanismo di iniezione delle variabili d'ambiente di Spring: