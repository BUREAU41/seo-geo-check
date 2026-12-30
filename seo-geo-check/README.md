# SEO Check & GEO Check

SEO Check für die eigene Website, direkt in Claude. Sie nennen die Adresse, Claude sagt Ihnen, was auf der Startseite fehlt und was Sie zuerst ändern sollten. Gemacht für Inhaberinnen und Inhaber kleiner Betriebe. Ein Konto brauchen Sie nicht.

*English summary below.*

## Was geprüft wird

| Prüfung | Antwort auf die Frage | Werkzeug |
|---|---|---|
| SEO Check | Was fehlt Google und Besuchern auf meiner Startseite? | `check_website_seo` |
| Google Ranking Check | Auf welchem Platz stehe ich für eine Suche in Deutschland? | `check_google_position` |
| KI-Sichtbarkeit (GEO Check) | Dürfen KI-Assistenten meine Website lesen, und steht dort lesbar, was ich anbiete? | `check_ai_visibility` |
| Barrierefreiheit (BFSG Check) | Welche Hürden hat meine Startseite für Menschen mit Behinderung? | `check_website_accessibility` |
| Einordnung zum Gesetz (BFSG) | Gilt das Barrierefreiheitsstärkungsgesetz wahrscheinlich für mich? | `check_bfsg_applies` |

GEO steht für die Sichtbarkeit in KI-Assistenten wie Claude oder ChatGPT, BFSG für das Barrierefreiheitsstärkungsgesetz.

Der Skill `seo-check` macht die ersten vier Prüfungen in einem Durchgang und ordnet das Ergebnis nach Wichtigkeit.

## Beispiele

- „Prüf meine Website www.muster-bedachungen.de komplett. Kunden suchen nach Dachdecker in Solingen.“
- „Auf welchem Platz steht meine Website bei Google für Friseur Wuppertal?“
- „Kann ChatGPT meine Website lesen?“
- „Gilt das BFSG für meinen Onlineshop? Wir sind sechs Leute.“

## Was das Plugin nicht kann

- Es prüft nur die Startseite. Dazu liest es zwei Dateien, die Ihre Website für Suchmaschinen bereithält (robots.txt und Sitemap). Inhalte, die erst beim Öffnen im Browser nachgeladen werden, sieht es nicht.
- Es misst nur Google in Deutschland am Computer, die ersten 30 Treffer, ohne Anzeigen und Google-Karte. Neue Messungen sind am Tag begrenzt, und alle Nutzer von Claude teilen sich diese Menge. Ein Ergebnis kann bis zu drei Tage alt sein. Der Zeitpunkt steht dabei.
- Es fragt keinen KI-Dienst, ob er Sie nennt.
- Es findet nur einen Teil der Hürden, ist keine Bescheinigung und keine Rechtsberatung.
- Es ändert nichts an Ihrer Website.

## Hinweis auf eigene Werbung

Jede Prüfung hängt an ihr Ergebnis einen Link zu unserem eigenen Angebot auf der Website von Bergisch Digital an.

## Welche Daten übertragen werden

Das Plugin führt auf Ihrem Rechner nichts aus. Es verbindet Claude mit vier Servern von Bergisch Digital unter `bergisch-digital-agentur.de`, die nur lesen. Übertragen werden die Adresse der Website und je nach Prüfung das Angebot und der Ort oder Ihre Angaben zum Betrieb: Größe, Umsatz, ob Verbraucher online bestellen oder buchen können und was Sie verkaufen. Nach Name, E-Mail-Adresse oder Gesprächsverlauf fragt das Plugin nicht. Wie bei jeder Verbindung kommt eine IP-Adresse an, in der Regel die von Anthropic, in Claude Code die Ihres Anschlusses.

Die Server rufen die öffentliche Startseite, robots.txt und Sitemap ab und merken sich das Ergebnis höchstens 24 Stunden. Beim Google Ranking Check gehen Suchbegriff und Ort an den Messdienst DataForSEO, das Ergebnis bleibt drei Tage gespeichert. Damit niemand die Server überlastet, zählen sie Aufrufe. Dafür speichern sie zum Beispiel die IP-Adresse nur als verschlüsselte Zeichenfolge (Prüfsumme). Diese Zeichenfolgen werden spätestens am übernächsten Tag gelöscht. Außerdem zählen sie je Tag, wie oft jedes Werkzeug benutzt wurde, ohne Bezug zu einer Person oder Website. Mehr dazu: [Datenschutzerklärung](https://www.bergisch-digital-agentur.de/datenschutz/#ki-werkzeuge).

## Hilfe

Fragen und Fehler: [Kontakt](https://www.bergisch-digital-agentur.de/kontakt/) oder info@bergisch-digital-agentur.de. Technische Beschreibung: [Dokumentation](https://www.bergisch-digital-agentur.de/docs/mcp/#vier-pruefungen).

## English

SEO check for your own website, inside Claude. The plugin connects four read-only servers run by Bergisch Digital: an SEO check of your homepage, your Google position in Germany for one search, a check whether AI assistants may read your site and whether it states clearly what you offer (GEO), and an accessibility check with a first view on the German accessibility act (BFSG). The skill `seo-check` runs the first four checks in one go and sorts the findings by importance. Nothing runs on your computer and nothing on your website is changed. No account needed.

The servers receive the website address and, depending on the check, what you offer, your town or facts about your business (size, sales, whether consumers can order or book online, what you sell). The plugin does not ask for your name, email address or conversation. As with any connection, an IP address arrives and is only used as a checksum for counting. Searches for the Google position are passed to the measuring service DataForSEO. Homepage results are kept for up to 24 hours, positions for three days. Results are in German, Claude answers in your language.

Note on our own promotion: each check adds a link to its result that promotes our own services on the Bergisch Digital website.

## Lizenz

MIT, siehe [LICENSE](LICENSE).
