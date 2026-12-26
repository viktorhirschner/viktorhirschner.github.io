# Návod: blog zadarmo na vlastnej doméne

Platíte len za doménu. Hosting (GitHub Pages) aj HTTPS certifikát sú zadarmo.
Nič neinštalujete do počítača – všetko sa robí v prehliadači.

---

## 1. Doplňte svoje údaje

Pred zverejnením (alebo hneď po ňom priamo na GitHube) prepíšte všetko, čo je v **[hranatých zátvorkách]**:

| Súbor | Čo zmeniť |
|---|---|
| `_config.yml` | `title`, `description`, `author`, `url` (vaša doména) |
| `index.html` | meno, úvodný text, e-mail |
| `o-mne.md` | text o vás a kontakt |
| `_posts/2026-12-12-prvy-clanok.md` | ukážkový článok – prepíšte alebo zmažte |

---

## 2. Zverejnenie na GitHub Pages (jednorazovo, cca 15 minút)

1. Založte si bezplatný účet na **github.com**.
2. Vpravo hore **+ → New repository**. Názov napr. `blog`, nechajte **Public**, kliknite **Create repository**.
3. Na stránke nového repozitára kliknite na **uploading an existing file**.
4. Rozbaľte `blog.zip` a do okna **pretiahnite celý obsah priečinka** (súbory aj priečinky `_layouts`, `_includes`, `_posts`, `assets`). Dole kliknite **Commit changes**.
5. Choďte do **Settings → Pages**. V časti *Build and deployment* zvoľte *Source: Deploy from a branch*, vetva **main**, priečinok **/ (root)** → **Save**.
6. O 1–2 minúty bude web dostupný na adrese `https://VAS-UCET.github.io/blog/`.
   (Na tejto dočasnej adrese môže chýbať vzhľad – to je v poriadku, opraví sa po pripojení domény.)

---

## 3. Pripojenie vašej domény

### a) Na GitHube
**Settings → Pages → Custom domain** – napíšte `www.vasa-domena.sk` → **Save**.

### b) U registrátora domény (WebSupport, Forpsi, Active24, …)
V správe DNS záznamov pridajte:

| Typ | Názov / Host | Hodnota |
|---|---|---|
| CNAME | `www` | `VAS-UCET.github.io` |
| A | `@` (prázdne) | `185.199.108.153` |
| A | `@` (prázdne) | `185.199.109.153` |
| A | `@` (prázdne) | `185.199.110.153` |
| A | `@` (prázdne) | `185.199.111.153` |

Ak tam už sú staré **A** záznamy pre `@` alebo záznam pre `www` (napr. parkovacia stránka registrátora), zmažte ich.

### c) HTTPS
Keď sa DNS prejaví (zvyčajne do hodiny, výnimočne do 24 hodín), v **Settings → Pages** zaškrtnite **Enforce HTTPS**. Hotovo – web beží na `https://www.vasa-domena.sk` a adresa bez `www` naň automaticky presmeruje.

---

## 4. Ako pridať nový článok

1. Na GitHube otvorte priečinok **`_posts`** → **Add file → Create new file**.
2. Názov súboru musí mať tvar **`RRRR-MM-DD-nazov-clanku.md`**, napr.
   `2027-01-15-co-som-sa-naucil.md`
   (bez diakritiky a medzier – z tejto časti vznikne adresa článku: `vasa-domena.sk/co-som-sa-naucil/`).
3. Do súboru vložte túto hlavičku a pod ňu text:

   ```
   ---
   title: "Čo som sa naučil"
   description: "Jedna veta do zoznamu článkov."
   ---

   Prvý odsek článku…

   ## Medzinadpis

   Ďalší text…
   ```

4. Kliknite **Commit changes**. O minútu je článok na webe a sám sa zaradí na hlavnú stránku podľa dátumu.

**Úprava článku:** otvorte súbor na GitHube, kliknite na ikonu ceruzky, upravte, **Commit changes**.
**Zmazanie:** otvorte súbor → **⋯ → Delete file**.

### Ťahák formátovania
| Napíšete | Výsledok |
|---|---|
| prázdny riadok | nový odsek |
| `## Nadpis` | medzinadpis |
| `**text**` | **tučné** |
| `*text*` | *kurzíva* |
| `[text](https://adresa.sk)` | odkaz |
| `> text` | citát |
| `- položka` | zoznam |
| `---` | oddeľovač (· · ·) |

**Obrázok:** nahrajte ho do priečinka `assets` (Add file → Upload files) a v článku napíšte
`![popis obrázka](/assets/nazov-obrazka.jpg)`.

---

## Čo web obsahuje

- **Hlavná stránka** – úvod a zoznam článkov
- **/clanky/** – všetky články podľa rokov
- **/o-mne/** – stránka o vás
- **RSS** (`/feed.xml`) – čitatelia môžu odoberať nové články
- automaticky **tmavý režim** podľa nastavenia zariadenia, funguje na mobile
- farby a písmo sa dajú zmeniť na začiatku súboru `assets/style.css`
