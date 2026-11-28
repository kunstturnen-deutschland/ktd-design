# Live-Eingang Kunstturnen Deutschland

`ktd.json` steuert auf der KTD-Startseite das gelbe Laufband (Eilmeldung) und die Fotos vom Wettkampftag,
ohne Bau bei Vercel und ohne Sanity. Die Startseite liest die Datei beim Aufruf und danach jede Minute
(Komponente `KtdLiveEingang.astro` im Repo gymnastics-worldwide). Ein Push auf `main` ist nach etwa einer Minute sichtbar.

- `eil.an`: `true` zeigt das Band, `false` blendet es aus. `eil.text`: Laufzeile ohne „EILMELDUNG:“ (steht fest davor).
  `eil.link`: Pfad der eigenen Seite (`/wettkampf/…`) oder volle https-Adresse, leer = ohne Verweis. `eil.bis`: Ablaufzeit (ISO), leer = bis zum Ausschalten.
- `titel`: Überschrift über den Fotos, leer = keine.
- `fotos`: neueste zuerst, höchstens zwölf. Je Foto `src` (`fotos/datei.jpg`, nur Kleinbuchstaben, Ziffern, Bindestrich), `w`, `h`,
  `alt` (Bildbeschreibung), `text` (Bildunterschrift, darf fehlen, wenn das Bild für sich spricht) und `credit` (Nachweis, heute immer Lisa Grekan). Ohne Nachweis zeigt die Seite ein Foto nicht.
- Fotos vor dem Ablegen von Aufnahmedaten (Ort, Gerät) befreien und auf höchstens 2000 Pixel Kantenlänge rechnen.
- Nur Fotos mit gesicherten Rechten. Nach dem Wettkampf wandern sie nach Sanity, hier werden sie dann gelöscht.
- Vor dem Push `python3 -m json.tool live/ktd.json` laufen lassen: Eine kaputte Datei lässt die Seite beim letzten Stand stehen.
