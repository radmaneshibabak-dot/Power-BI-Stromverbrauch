# Stromverbrauch und Kosten im ersten Quartal 2026

**Babak Radmaneshi** · Power BI · Energiewirtschaft

Für drei fiktive Stromkunden habe ich neun Monatswerte mit den jeweiligen Arbeitspreisen verknüpft. Im ersten Quartal verbrauchten die Kunden zusammen **1.955 kWh**. Die verbrauchsabhängigen Kosten betrugen **695,35 €**.

[Fallstudie als PDF öffnen · 13 Seiten](Babak_Radmaneshi_PowerBI_Fallstudie_v2.pdf)

## Was der Monatsvergleich zeigt

Von Januar bis März sank der Verbrauch von 705 auf 600 kWh. Das entspricht einem Rückgang um 14,89 %. Der Februar zeigt, warum sich ein zusätzlicher Blick auf die Kalendertage lohnt. Obwohl die Monatsmenge auf 650 kWh fiel, stieg der Tagesdurchschnitt gegenüber Januar von 22,74 auf 23,21 kWh.

## Vom Monatswert zum Dashboard

- **Power Query und M** – In einer Testkopie habe ich eine Dublette, einen fehlenden Wert und ein falsches Vorzeichen anhand der Referenzdaten korrigiert.
- **Datenmodell und DAX** – Über die Kunden-ID habe ich die Monatswerte den Stammdaten zugeordnet, die Verbrauchskosten berechnet und sieben Kennzahlen mit einem Excel-Export abgeglichen.
- **Bericht und Dashboard** – Die Kundentabelle führt Verbrauch, Tarif und Kosten zusammen. Mit einem Kundenfilter habe ich geprüft, ob Karten, Diagramme und Tabelle dieselben Werte anzeigen.

Die PDF enthält die Ergebnisübersicht auf Seite 1, den Prozess auf Seite 2 und die fertige Kundentabelle auf Seite 9. Sie lässt sich ohne Power-BI-Konto lesen. Die Berechnungen berücksichtigen nur den Arbeitspreis.
