# heinrich.space – Persönliches Dashboard

Dein persönliches Projekt- & Task-Dashboard als Progressive Web App.

## Features
- 📋 Projekte mit Notizen, Status und eingebetteten Tasks
- ✅ Quick Tasks für schnelle Einträge
- 🤖 KI-Assistent mit Daily Hint + Chat
- 🔄 Geräteübergreifender Sync via GitHub Gist
- 📱 Installierbar als PWA auf iPhone, Mac, Android

---

## Setup: Hosting auf GitHub Pages (kostenlos)

### Schritt 1 – Repository anlegen
1. Geh auf [github.com/new](https://github.com/new)
2. Name: `heinrich-space` (oder was du willst)
3. **Public** lassen (für GitHub Pages kostenlos)
4. Repository anlegen

### Schritt 2 – Dateien hochladen
Entweder per Drag & Drop auf github.com oder per Terminal:
```bash
cd /pfad/zu/diesem/ordner
git init
git add .
git commit -m "initial"
git remote add origin https://github.com/DEIN-USERNAME/heinrich-space.git
git push -u origin main
```

### Schritt 3 – GitHub Pages aktivieren
1. Repository → **Settings** → **Pages**
2. Source: **GitHub Actions**
3. Speichern

Nach ~1 Minute läuft deine App auf:
`https://DEIN-USERNAME.github.io/heinrich-space`

---

## Setup: Geräteübergreifender Sync (GitHub Gist)

### GitHub Token erstellen
1. Geh zu [github.com/settings/tokens](https://github.com/settings/tokens)
2. „Generate new token (classic)"
3. Name: `heinrich-space-sync`
4. Scopes: nur **gist** anklicken
5. Token kopieren (nur einmal sichtbar!)

### In der App konfigurieren
1. App öffnen → **Einstellungen** (Zahnrad oben rechts)
2. GitHub Token einfügen
3. „Neues Gist anlegen" klicken → Gist ID wird automatisch eingetragen
4. Speichern & Sync

Jetzt sync deine Daten automatisch zwischen allen Geräten!

---

## PWA installieren

**iPhone (Safari):**
1. App-URL in Safari öffnen
2. Teilen-Button → „Zum Home-Bildschirm"

**Mac (Chrome):**
1. App-URL öffnen
2. Adressleiste → Install-Icon rechts

**Android (Chrome):**
1. App-URL öffnen
2. Menü → „App installieren"

---

## KI Assistent

**Option A – Standard (läuft über Claude.ai):**
Einfach benutzen, kein Setup nötig.

**Option B – Eigener API Key (für standalone außerhalb von Claude):**
1. [console.anthropic.com](https://console.anthropic.com) → API Keys
2. Key in Einstellungen einfügen

---

## Datei-Struktur
```
├── index.html       ← Die komplette App
├── manifest.json    ← PWA-Manifest
├── sw.js            ← Service Worker (Offline-Support)
└── .github/
    └── workflows/
        └── deploy.yml  ← Auto-Deploy zu GitHub Pages
```
