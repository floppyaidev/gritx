# GritX – webbversion (iPhone + Android)

Samma spel som APK:n, fast i webbläsaren. iPhone-spelare (Safari) och Android-spelare (appen eller Chrome) kan köra i samma flerspelarrum.

## Lägg upp gratis på GitHub Pages (ca 5 min, görs en gång)

1. Skapa ett gratis konto på https://github.com (om du inte har ett).
2. Klicka **+** uppe till höger → **New repository**.
   - Repository name: `gritx`
   - Välj **Public** → **Create repository**.
3. På nästa sida: klicka länken **uploading an existing file**.
4. Dra in ALLT innehåll i den här mappen (index.html, manifest.webmanifest, sw.js, .nojekyll och mappen icons) → **Commit changes**.
   - Tips: `.nojekyll` är en dold fil. Syns den inte går det bra utan den.
5. Gå till **Settings** → **Pages** (i menyn till vänster).
   - Source: **Deploy from a branch**, Branch: **main**, mapp **/ (root)** → **Save**.
6. Vänta 1–2 minuter. Adressen blir:
   **https://DITT-ANVÄNDARNAMN.github.io/gritx/**

Dela länken med kompisarna.

## På iPhone
1. Öppna länken i **Safari**.
2. Tryck **Dela** ⬆️ → **Lägg till på hemskärmen**. Nu startar spelet i helskärm med egen ikon.
3. Vill du styra genom att luta telefonen: välj "Luta" och godkänn rörelsesensorn när Safari frågar.

## På Android
Använd APK:n, eller öppna länken i Chrome → menyn ⋮ → **Installera app**.

## Uppdatera senare
Ladda upp nya filer i samma repository (ersätt de gamla). Alla spelare bör köra samma version –
annars säger spelet "Olika spelversioner" när man försöker gå med i ett rum.

## Bra att veta
- Flerspelare kräver internet för att koppla ihop telefonerna (Wi-Fi eller mobildata).
- Ligan sparas på den telefon som skapade den (ligaägaren / värden).
