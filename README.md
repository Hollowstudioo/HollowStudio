# Hollow Studio — sajt (GitHub Pages)

Ovo je kompletan sajt: **Početna · Mange · Sinhronizacije · Titlovi · O nama**.
Ne treba ti ništa da instaliraš. Sve što menjaš su **JSON fajlovi u `data/`** i **slike / video u folderima**.

```
index.html            ← ne diraj
assets/               ← logo.png (zameni ako treba), app.js / app.css (ne diraj)
data/
  site.json           ← vesti, tim, Discord/YouTube/Instagram linkovi, raspored objava
  manga.json          ← sve mange + njihova izdanja
  sinh.json           ← sinhronizacije (dub)
  titl.json           ← titlovi (sub)
mangas/               ← slike stranica mange
dubs/                 ← video fajlovi sinhronizacija
subs/                 ← video + .vtt titlovi
covers/               ← omoti (cover) slike
```

> Sajt odmah radi i sa **demo sadržajem** (generisane stranice). Kad dodaš prave slike/video, oni automatski zamenjuju demo. Demo naslove obriši iz JSON-a kad budeš spreman.

---

## 1. Objavi sajt na GitHub Pages (jednom)

1. Napravi nalog / organizaciju na GitHub-u. Da bi adresa bila baš **`hollow-studio.github.io`**, ime naloga ili organizacije mora biti `hollow-studio` (Settings → ⌄ → *New organization*, besplatno).
2. Napravi novi **public** repozitorijum sa imenom **`hollow-studio.github.io`**. (Ako imaš lični nalog, ime je `TVOJE-IME.github.io`.)
3. Klikni **Add file → Upload files** i prevuci **sav sadržaj ovog foldera** (ne sam folder — fajlove unutra, uključujući `.nojekyll`). Klikni **Commit changes**.
4. Idi na **Settings → Pages**. Pod *Build and deployment* izaberi **Source: Deploy from a branch**, **Branch: `main` / `(root)`**, pa **Save**.
5. Sačekaj 1–2 minuta. Sajt je na `https://hollow-studio.github.io`.

Svaka izmena: izmeni/dodaj fajl na GitHub-u → **Commit** → posle ~1 minut je live (osveži sa Ctrl+F5).

---

## 2. Dodaj NOVU MANGU

**a)** Napravi folder za slike. Pravilo imena:

```
mangas/<id>/<jezik>/<izdanje>/<stranica>.webp
primer:  mangas/suplja-kruna/sr/001/01.webp
         mangas/suplja-kruna/sr/001/02.webp
         mangas/suplja-kruna/hr/001/01.webp      (ako postoji hrvatska verzija)
```
* `<id>` = kratko ime bez razmaka i dijakritike (`suplja-kruna`).
* `<jezik>` = `sr` ili `hr`. `<izdanje>` = 3 cifre (`001`, `002`…). `<stranica>` = 2 cifre (`01`…`24`).
* Format: **WebP** je najbolji (mali fajlovi). Može i `jpg`/`png` — tada u JSON-u dodaš `"ext": "jpg"`.

**b)** (Opciono) cover: stavi `covers/suplja-kruna.jpg` (preporuka 600×800).

**c)** U `data/manga.json` dodaj blok (na **početak** liste, da se prikaže prvi na Početnoj):

```json
{
  "id": "suplja-kruna",
  "title":  { "sr": "Šuplja kruna", "hr": "Šuplja kruna" },
  "author": "Ime Autora",
  "genres": ["Mračna fantazija", "Seinen"],
  "status": "on",
  "langs":  ["sr", "hr"],
  "year": 2026,
  "cover": "covers/suplja-kruna.jpg",
  "desc": { "sr": "Kratak opis (ekavica).", "hr": "Kratak opis (ijekavica)." },
  "chapters": [
    { "n": 1, "title": { "sr": "Prvi mrak", "hr": "Prvi mrak" }, "date": "2026-01-03", "pages": 24 }
  ]
}
```
* `status`: `"on"` (U toku) ili `"done"` (Završeno).
* `pages` = **tačan broj stranica** u tom izdanju.
* Žanrovi mogu biti bilo koji tekst — filter ih sam skuplja.

## 3. Dodaj NOVO IZDANJE postojeće mange

1. Ubaci slike u `mangas/<id>/<jezik>/<novi broj>/` (npr. `002`).
2. U `manga.json`, u `"chapters"` te mange dodaj (ne zaboravi **zarez** između blokova):
```json
{ "n": 2, "title": { "sr": "Grad bez senke", "hr": "Grad bez sjene" }, "date": "2026-01-10", "pages": 22 }
```
* Ako je izdanje samo na jednom jeziku: `"langs": ["sr"]` u tom bloku.

---

## 4. Dodaj SINHRONIZACIJU (dub)

U `data/sinh.json` (na početak liste):
```json
{
  "id": "suplja-kruna",
  "title": { "sr": "Šuplja kruna", "hr": "Šuplja kruna" },
  "genres": ["Mračna fantazija"],
  "status": "air",
  "langs": ["sr", "hr"],
  "year": 2026,
  "cover": "covers/suplja-kruna.jpg",
  "desc": { "sr": "Opis.", "hr": "Opis." },
  "episodes": [
    { "n": 1, "title": { "sr": "Prvi mrak", "hr": "Prvi mrak" }, "duration": "23:40",
      "video": { "sr": "dubs/suplja-kruna/ep01-sr.mp4", "hr": "dubs/suplja-kruna/ep01-hr.mp4" } }
  ]
}
```
* `status`: `"air"` (Emituje se) ili `"done"` (Završeno).
* Dugme **AUDIO: SR DUB | HR DUB** menja fajl, a vreme gledanja ostaje isto.
* **Preporuka: YouTube umesto fajla** (nema limita, brže). Samo zameni `video` sa:
  `"yt": { "sr": "ID_SRPSKOG_VIDEA", "hr": "ID_HRVATSKOG_VIDEA" }`
  (ID je deo posle `v=` u linku; video neka bude *Unlisted* ili *Public*).

## 5. Dodaj TITLOVE (sub)

U `data/titl.json`, isto kao sinhronizacija, ali jedan video i dva `.vtt` fajla:
```json
{ "n": 1, "title": { "sr": "Prva noć", "hr": "Prva noć" }, "duration": "24:10",
  "video": "subs/dvanaesta-noc/ep01.mp4",
  "subs": { "sr": "subs/dvanaesta-noc/ep01-sr.vtt", "hr": "subs/dvanaesta-noc/ep01-hr.vtt" } }
```
* Titlovi moraju biti **`.vtt`** (UTF-8, prva linija `WEBVTT`). Iz `.srt` ga praviš ovako: promeni zareze u vremenu u tačke (`00:01:02,500` → `00:01:02.500`) i dodaj `WEBVTT` na vrh — ili otvori u **Subtitle Edit** → *Save as → WebVTT*.
* Dugme **TITL: SR SUB | HR SUB** uključuje odgovarajući jezik.
* Ako titlovane epizode držite na YouTube-u kao dva odvojena videa, koristi `"yt": {"sr":"…","hr":"…"}`.

---

## 6. Vesti, tim i linkovi — `data/site.json`

* `"discord"`, `"social": { "youtube", "discord", "instagram" }` → ubaci pune linkove (`https://…`). Dok su prazni, dugmad prikažu poruku.
* `"news"` → 5 kartica na Početnoj. Svaka ima `tag`, `title`, `text`, `date`, a `go` kaže gde vodi:
  `["detail",{"id":"suplja-kruna"}]` (manga) · `["play",{"type":"s","id":"suplja-kruna","ep":1}]` (sinhronizacija; `"t"` = titlovi) · `["about"]` · `["mange"]` · `["modal","apply"]` (prijave).
  Opciono `"image": "covers/vest.jpg"`.
* `"team"` → članovi na „O nama“ (`emblem`: `c` mesec, `s` zvezda, `w` talas, `b` kocka).
* `"schedule"` → tekst „Raspored objava“ na stranici mange.

---

## 7. Ograničenja (važno)

* Upload preko browsera: **max 25 MB po fajlu**. Za veće koristi **GitHub Desktop** (max 100 MB po fajlu).
* Repozitorijum držati ispod ~1 GB. Zato: stranice u **WebP**, a video u **YouTube**.
* Imena fajlova: **mala slova, bez razmaka i dijakritike** (`ep01-sr.mp4`, ne `Epizoda 1 šuplja.mp4`).

## 8. Ako nešto ne radi

| Problem | Rešenje |
|---|---|
| Prazna stranica / „Greška pri učitavanju podataka“ | JSON ima grešku (zarez, navodnik). Nalepi fajl na **jsonlint.com** da vidiš gde. |
| Stranice mange su „demo“ umesto mojih | Putanja ili broj ne odgovara: proveri `mangas/<id>/<jezik>/<001>/<01>.webp` i `"ext"`. |
| Promena se ne vidi | Sačekaj 1–2 min, pa **Ctrl+F5**. |
| Video se ne pušta | Format mora biti **MP4 (H.264 + AAC)**. Ili koristi YouTube (`yt`). |
| Titlovi se ne vide | Fajl mora biti `.vtt` sa `WEBVTT` na vrhu i UTF-8 kodiranjem. |

## 9. Za developere (opciono)

Izvorni kod je u `src/`. `npm install` pa `npm run build` pravi `assets/app.js` i `assets/app.css`. Boje i tipografija su u `tailwind.config.js`.
