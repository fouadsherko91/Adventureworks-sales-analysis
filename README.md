# Försäljningsuppföljning – AdventureWorks2025

Denna repository innehåller en Jupyter Notebook med analys av försäljning, månadsutveckling, regioner och kunder i databasen `AdventureWorks2025`, inklusive återanvändbar rapportfunktion och periodjämförelse.

## Fil att öppna
* `Forsaljningsuppfoljning_AdventureWorks.ipynb` – innehåller SQL-frågor, kontroller, tabeller, diagram och resonemang i Markdown-celler.

## Pythonpaket som behövs
* `pandas`
* `matplotlib`
* `sqlalchemy`
* `pyodbc`

## Lokal databasanslutning
1. Säkerställ att SQL Server och databasen `AdventureWorks2025` är installerade och tillgängliga lokalt samt att nödvändig ODBC-drivrutin är installerad.
2. Konfigurera anslutningssträngen i notebooken (till exempel med Windows Authentication / `Trusted_Connection=yes` eller miljövariabler) utan att hårdkoda lösenord i filerna.
3. Öppna `Forsaljningsuppfoljning_AdventureWorks.ipynb` och kör cellerna uppifrån och ned (**Restart & Run All**).
