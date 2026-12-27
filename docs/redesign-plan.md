# Redesign: Plan

Vorlage ist das HTML-Mockup mit `DESIGN.md` und `PRODUCT.md`. Es zeigt das Design; Texte sind bis auf die Werkbeschreibungen erfunden.

## Grundsätze

- Next.js bleibt, der Einbau passiert in `frontend-web`.
- Erst genau so umsetzen wie im Mockup, Ergänzungen kommen danach.
- Die neuen Seiten entstehen unter neuen Adressen neben den alten. Umgeschaltet wird erst am Ende.
- Gebaut wird die Werkseite aus `werk-e-mischung.html`. Alles unter `verworfen/` bleibt weg, ebenso die zugehörigen Regeln in `styles.css` (`.mock-switch`, `.surface-story`, `.zoom-button`, `.room-d-title`, `.room-d-details`, `.room-d-bar`).
- Safe Areas (`env(safe-area-inset-*)`) aus dem Mockup übernehmen.

## Etappen

### 0. Aufräumen
- [ ] `feature/newDesign2.0` in `main` mergen
- [ ] Neuen Branch `feature/redesign` von `main` anlegen

### 1. Fundament
- [ ] Eigenes Layout für die neuen Seiten, getrennt vom alten CSS
- [ ] Jost und Josefin Sans selbst gehostet einbinden
- [ ] Farben, Abstände und Grundregeln übernehmen
- [ ] Fertig, wenn: eine leere Testseite Wandweiß und beide Schriften zeigt und nichts von Google lädt

### 2. Rahmen der Seite
- [ ] Header mit Dropdown „Werke“
- [ ] DE / EN sichtbar, noch ohne Funktion
- [ ] Menü am Smartphone
- [ ] Footer
- [ ] Fertig, wenn: Menüs mit Maus, Tastatur und am Handy funktionieren

### 3. Werkdaten und Originale
- [ ] Test-Framework für das Frontend auswählen und einrichten
- [ ] Werkdaten aus dem ImageKit-Cache an einer Stelle aufbereiten: Titel, Maße, Preis, Technik (`technik_art`), Status (`status_art`), sprechende Adresse
- [ ] Unit-Tests dafür
- [ ] Übersicht `/originale`
- [ ] ImageKit-Cache aktualisieren (No. 14 – Canyon und No. 01 – Strand sind verkauft)
- [ ] Fertig, wenn: alle Werke stimmen und verkaufte als „Verkauft“ erscheinen

### 4. Werkseite
- [ ] Dreiteiliger Kopf mit Rahmen, Angaben und Preis
- [ ] Signatur als Platzhalter
- [ ] „Im Raum“
- [ ] Vergrößerung mit Zoom
- [ ] Anfrageformular mit dem vorhandenen Backend verbinden
- [ ] Fertig, wenn: eine Testanfrage ankommt und verkaufte Werke kein Formular zeigen

### 5. Kunstdrucke
- [ ] Übersicht `/kunstdrucke` und Detailseite
- [ ] Vor der Veröffentlichung: echte Formate, Preise und Papiere eintragen

### 6. Journal und Über
- [ ] `/journal` und Beitragsseite mit den echten Beiträgen aus DatoCMS
- [ ] Feld für das Thema in DatoCMS anlegen
- [ ] `/ueber` mit Porträtfoto und echten Texten

### 7. Startseite und Umschalten
- [ ] Neue Startseite
- [ ] Impressum und Datenschutz im neuen Design mit den heutigen Texten
- [ ] Weiterleitungen: `/shop`, `/shop/[id]`, `/blog`, `/blog/[slug]`, `/kuenstler`, `/portfolio`
- [ ] Sitemap, Metadaten und strukturierte Daten anpassen
- [ ] Alte Seiten, Komponenten und Styles entfernen

## Später

- [ ] Portfolio: Was passiert mit den acht Bildern, die nicht im Shop sind?
- [ ] Auftragsarbeiten
- [ ] Englische Fassung und Funktion von DE / EN
- [ ] Texte für Impressum und Datenschutz überarbeiten (Schriften jetzt lokal, Statistik mit Umami erwähnen)
- [ ] Signatur
- [ ] Ansprache „du“ oder „Sie“ einheitlich festlegen
- [ ] `docker-compose-prod.yaml`: Pfad `./backend` prüfen, der Ordner heißt `backend-core`
