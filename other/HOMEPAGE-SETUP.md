# Setup Homepage Editabile

Questo setup ti permette di modificare i testi della homepage direttamente dall'editor Ghost Admin, mantenendo la sezione News automatica sulla destra.

## Cosa serve

1. Il template `page-home.hbs` (già incluso nel tema)
2. File `routes.yaml` configurato
3. Una Page Ghost con slug `home`

## Setup Passo-Passo

### 1. Configura Routes

**File**: `/ghost/content/settings/routes.yaml` (NON nel tema)

```yaml
routes:
  /:
    template: page-home
    data: page.home

collections:
  /articoli/:
    permalink: /articoli/{slug}/
    template: post
```

**Carica in Ghost**:
- Ghost Admin → **Settings** → **Labs** → **Routes**
- Upload il file `routes.yaml`
- Clicca **Save**

### 2. Crea la Page "home"

- Ghost Admin → **Pages** → **New Page**
- **Title**: Scrivi il titolo che vuoi mostrare sulla homepage (es. "La Terna Sinistrorsa")
- **Excerpt**: (Opzionale) Sottotitolo o descrizione breve
- **Content**: (Opzionale) Contenuto extra che apparirà sotto il titolo
- **Settings (⚙️)** → **Page URL**: Imposta slug su `home`
- **Publish**

### 3. Verifica

Visita la homepage del tuo sito. Dovresti vedere:
- **Sinistra**: Titolo e contenuto dalla Page "home"
- **Destra**: Sezione "News" con ultimi 5 articoli (automatica)

## Cosa puoi editare

✅ **Titolo homepage**: Edit Page → cambia Title  
✅ **Sottotitolo**: Edit Page → cambia Excerpt  
✅ **Contenuto extra**: Edit Page → aggiungi testo, immagini, HTML  
✅ **Articoli nella sezione News**: Pubblica/modifica Posts normalmente  
❌ **Layout visivo**: Richiede modifiche al tema

## Rollback

Per tornare alla homepage statica:
1. Ghost Admin → Settings → Labs → Routes
2. Rimuovi/scarica il file routes.yaml
3. Save

La homepage tornerà a usare `index.hbs` con `{{@site.title}}` e `{{@site.description}}` da Settings → General.

## Note

- La Page "home" **non** apparirà nel menu di navigazione automaticamente
- Gli articoli restano accessibili su `/articoli/{slug}/` invece di `/{slug}/`
- Puoi cambiare `/articoli/` in qualsiasi permalink nel routes.yaml
