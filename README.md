# Handwerk Office – Produkt- & Bausteinübersicht (intern)

> **Interne Referenzdatei**  
> Zweck: Einheitliche Grundlage für Angebot, Betrieb, Skalierung und Teamaufbau  
> Zielgruppe: Kleine & mittlere Handwerksbetriebe (1–20 MA)

---

## 1. Ziel des Produkts

Wir verkaufen **kein Kubernetes** und **keine Software**, sondern:

> **Ein digitales Büro, das zuverlässig läuft – auch bei Ausfall, Viren oder Personalwechsel.**

Kernversprechen:
- Alles im Browser nutzbar
- Von überall erreichbar
- Daten gehen nicht verloren
- Ein Ansprechpartner
- Planbare Kosten

---

## 2. Produktpakete (Kundensicht)

### BASIC – „Büro läuft"
- Zentrale Dateiablage
- Aufträge mit Fotos
- Arbeiten im Browser
- Sicherer Zugriff von außen
- Datensicherung
- Betreuung & Updates

### PRO – „Büro & Aufträge"
- Alles aus BASIC
- Auftrags-/Ticketsystem mit Status
- Klare Abläufe & Übersicht
- Schnellere Hilfe im Problemfall

### PREMIUM – „Sorgenfrei"
- Alles aus PRO
- Regelmäßige System-Checks
- Wiederherstellungstests
- Erweiterte Sicherheitsfunktionen
- Begleitung bei neuen Abläufen

---

## 3. Bausteine mit Produkt-Zuordnung (intern)

### 3.1 Zentrale Dateiablage
**Kundennutzen:** Alle Unterlagen an einem Ort, von überall erreichbar

- **Produkt:** Nextcloud
- **Namespace:** tenant-<kunde>
- **Technik:**
  - Eigene Datenbank
  - Eigene PVCs / Buckets
- **Features:**
  - Files
  - Versionierung
  - Papierkorb
  - Sharing

---

### 3.2 Aufträge mit Fotos
**Kundennutzen:** Saubere Auftragsübersicht, Fotos direkt am Auftrag

- **Produkt:** Zammad (Ticketsystem)
- **Namespace:** tenant-<kunde>
- **Mapping:**
  - Ticket = Auftrag
  - Anhänge = Baustellenfotos
  - Status: neu → geplant → erledigt

---

### 3.3 Arbeiten im Browser
**Kundennutzen:** Weniger Virenrisiko, keine lokalen Office-Dateien

- **Produkt:** OnlyOffice **oder** Collabora
- **Integration:** Nextcloud
- **Technik:** Stateless Service

---

### 3.4 Sicherer Zugriff von außen (SSO + 2FA)
**Kundennutzen:** Einfacher Login, deutlich höhere Sicherheit

- **Produkt:** Authentik (alternativ Keycloak)
- **Technik:**
  - OIDC / ForwardAuth
  - Zwang zu 2FA
- **2FA-Methoden:**
  - TOTP
  - Optional WebAuthn/FIDO2

---

### 3.5 Datensicherung
**Kundennutzen:** Daten sind auch bei Defekt oder Ransomware wiederherstellbar

- **Produkte:** Restic / Kopia / Velero
- **Konzept:**
  - Pro Tenant getrennt
  - Offsite-Backup
  - Getrennte Credentials
- **Premium:** Restore-Tests in Test-Namespace

---

### 3.6 Betreuung & Wartung
**Kundennutzen:** Keine IT-Arbeit im Alltag

- **Technik:**
  - GitOps (Argo CD oder Flux)
  - Geplante Update-Zyklen
- **Support:** Intern ticketbasiert

---

### 3.7 Klare Abläufe & Dokumentation (PRO+)
**Kundennutzen:** Einheitliche Arbeitsweise, schnelle Einarbeitung

- **Produkt:** Wiki.js **oder** BookStack
- **Inhalt:**
  - Interne Anleitungen
  - Ablaufbeschreibungen

---

### 3.8 Monitoring & System-Checks (PREMIUM)
**Kundennutzen:** Probleme werden früh erkannt

- **Produkte:** Prometheus, Alertmanager, Grafana
- **Checks:**
  - App-Health
  - Storage
  - Login-Anomalien

---

### 3.9 E-Mail im Browser (optional)
**Kundennutzen:** E-Mails überall im Browser

- **Webmail:** Roundcube **oder** SOGo
- **Backend:** IMAP/SMTP
- **SSO:** Zugriff über Authentik
- **Architektur:**
  - Mailserver zentral im Datacenter
  - Edge später nur als SMTP-Relay

---

### 3.10 Dokumentenarchiv (optional)
**Kundennutzen:** Belege schnell finden, weniger Papier

- **Produkt:** Paperless-ngx
- **Features:**
  - OCR
  - Volltextsuche
  - Tags
- **Integration:** Upload aus Nextcloud

---

## 4. Kubernetes-Betrieb (intern)

### Plattform-Namespaces
- platform-ingress
- platform-cert-manager
- platform-auth
- platform-observability
- platform-backup
- platform-gitops

### Tenant-Namespaces
- tenant-<kunde>
  - nextcloud
  - office
  - tickets
  - wiki (optional)
  - mail-ui (optional)

### Pflichtmechaniken
- NetworkPolicy: default deny
- ResourceQuotas pro Tenant
- Separate Datenbanken & Storages

---

## 5. Leitlinien (intern)

- Kunde sieht **Funktionen**, nicht Produkte
- Kubernetes bleibt unsichtbar
- Alles ist mandantenfähig
- Alles ist später edge-offgrid-fähig
- Sicherheit & Wiederherstellbarkeit sind das Hauptverkaufsargument

---

## 6. Nächste Ausbaustufen (Roadmap)

- Edge-Server beim Kunden (k3s)
- Offline-Betrieb für Files/Tickets
- Spätere Synchronisierung mit Datacenter
- Upgrade von Namespace → vCluster bei Bedarf

---

**Diese Datei ist die Grundlage für:**
- Angebote
- Preisliste
- Onboarding neuer Mitarbeiter
- Technische Entscheidungen
- Skalierung des Geschäftsmodells
