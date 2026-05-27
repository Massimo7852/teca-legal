# teca-legal

Pagine legali di Teca (Privacy Policy + Support) ospitate su GitHub Pages.

## URL pubblici (dopo setup)

- Privacy IT: `https://massimo7852.github.io/teca-legal/privacy/`
- Privacy EN: `https://massimo7852.github.io/teca-legal/en/privacy/`
- Support IT: `https://massimo7852.github.io/teca-legal/support/`
- Support EN: `https://massimo7852.github.io/teca-legal/en/support/`
- Index: `https://massimo7852.github.io/teca-legal/`

## Setup GitHub Pages (una volta sola)

1. Crea un nuovo repository pubblico su https://github.com/new
   - Owner: `Massimo7852`
   - Repository name: `teca-legal`
   - Visibility: **Public**
   - Spunta "Add a README file" (no)
   - Click **Create repository**

2. Carica i file da questa cartella via Git (terminal) o trascinandoli nel browser:

   **Via terminal:**
   ```bash
   cd ~/Desktop/Teca/AppStoreContent/legal/teca-legal
   git init
   git add .
   git commit -m "Initial: privacy + support IT/EN"
   git branch -M main
   git remote add origin https://github.com/Massimo7852/teca-legal.git
   git push -u origin main
   ```

   **Oppure via web:**
   - Sulla pagina del repo appena creato → "uploading an existing file"
   - Trascina TUTTI i file di questa cartella (index.md, privacy.md, support.md, _config.yml, e la cartella en/)
   - Commit changes

3. Attiva GitHub Pages:
   - Repository → **Settings** (tab in alto)
   - Sidebar sinistra → **Pages**
   - Source: **Deploy from a branch**
   - Branch: **main** / folder: **/ (root)**
   - Click **Save**

4. Aspetta 1-2 minuti. Ricarica la pagina Settings → Pages.
   In alto vedrai: **"Your site is live at https://massimo7852.github.io/teca-legal/"**

5. Verifica che gli URL funzionino aprendoli nel browser.

## Aggiungere altre lingue (es, fr, de, pt-BR, zh-Hans)

Le pagine IT ed EN sono pronte e sufficienti per la submission Apple. Se vuoi aggiungerne altre:

1. Copia la cartella `en/` e rinominala con il codice lingua (es. `es/`, `fr/`, ecc.)
2. Traduci i contenuti dei file
3. Aggiorna `permalink` in `privacy.md` e `support.md` (es. `/es/privacy/`)
4. Aggiungi un link nel `index.md` principale
5. Commit + push → GitHub Pages si aggiorna in 1-2 minuti

## Aggiornamenti

Per aggiornare in futuro:
```bash
cd ~/Desktop/Teca/AppStoreContent/legal/teca-legal
# modifica i file .md
git add .
git commit -m "Update privacy policy"
git push
```
Le pagine si aggiornano automaticamente in 1-2 minuti.

## Struttura

```
teca-legal/
├── _config.yml          ← config Jekyll (tema cayman)
├── index.md             ← pagina principale con lista lingue
├── privacy.md           ← Privacy Policy IT (default)
├── support.md           ← Support IT
├── en/
│   ├── privacy.md       ← Privacy Policy EN
│   └── support.md       ← Support EN
└── README.md            ← questo file
```
