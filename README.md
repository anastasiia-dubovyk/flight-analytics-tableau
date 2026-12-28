# Flight Analytics Dashboard (Tableau)

Interaktives Tableau-Dashboard zur Analyse von Flugverspätungen, Annullierungen und der Pünktlichkeitsperformance von Airlines und Flughäfen im Jahr 2015.

🔗 **[Interaktives Dashboard auf Tableau Public ansehen](https://public.tableau.com/app/profile/anastasiia.dubovyk/viz/ProjectDubovyk/FlightAnalytics)**

![Flight Analytics Dashboard Preview](./flight_analytics_dashboard.png)

---

## 🎯 Ziel & Fragestellungen

* **Gesamtperformance:** Wie hoch ist der Anteil pünktlicher, verspäteter, annullierter und umgeleiteter Flüge im Jahresverlauf?
* **Airline-Vergleich:** Welche Fluggesellschaften schneiden bei Pünktlichkeit und Verspätungen am besten bzw. am schlechtesten ab?
* **Ursachenanalyse:** Was sind die Hauptgründe für Verspätungen und Flugausfälle (z. B. Wetter, Airline-Probleme, Air System)?
* **Geografie & Flughäfen:** Welche Abflughäfen verzeichnen das höchste Flugaufkommen sowie die höchsten Verspätungs- und Stornoquoten?

---

## 📊 Zentrale Kennzahlen (aus dem Dashboard, 2015)

* **Status-Übersicht:**
  * **On Time:** **80,6 %**
  * **Delayed:** **17,6 %**
  * **Unrecovered:** **13,7 %**
  * **Cancelled:** **1,5 %**
  * **Diverted:** **0,3 %**
* **Hauptgründe für Annullierungen (`Cancellation Reason`):**
  1. **Weather:** **53,85 %**
  2. **Airline / Carrier:** **28,86 %**
  3. **National Air System:** **17,27 %**
  4. **Security:** **0,03 %**
* **Verspätungsdauer (`Delay Analytics`):** **62,34 %** der Flüge sind pünktlich, **18,28 %** haben ca. 15 Min. Verspätung, **12,11 %** ca. 1 Stunde und **3,51 %** 1–2 Stunden.
* **Top-Flughäfen nach Flugvolumen (`Airports`):** u. a. **ATL** (15.067 Flüge, 15,8 % verspätet, 0,7 % storniert), **ORD** (12.239 Flüge, 22,5 % verspätet, 2,9 % storniert) und **DFW** (10.554 Flüge, 20,3 % verspätet, 2,6 % storniert).

---

## 🗂️ Aufbau & Funktionen des Dashboards

* **Globale Filter:** `Airline`, `Month of Flight Date` und `Departure Airport`.
* **Best and Worst Airlines:** Ranking der Airlines nach ausgewählter Metrik (z. B. `On Time`).
* **Airport Map:** Geografische Verteilung der Verspätungsursachen (`% Air System`, `% Airline`, `% Late Aircraft`, `% Security`, `% Weather`).
* **Causes of Airline Delays:** Heatmap zum schnellen Vergleich der Verspätungsgründe pro Airline.
* **Cancellation Reason & Delay Analytics:** Aufschlüsselung der Stornierungsgründe und Dauer der Verspätungen.
* **Airports-Tabelle:** Kennzahlen zu Gesamtflügen, Verspätungs- und Stornoquote mit Schwellenwert-Filter (`CNT Flights`).

---

## 🛠️ Verwendete Tools

* **Tableau Public** (Datenvisualisierung, interaktive Filter, Parameter, Mapbox-Integration, Heatmap)
```[cite: 11]
