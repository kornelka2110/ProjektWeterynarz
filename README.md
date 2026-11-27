# ProjektWeterynarz
Projekt studencki relacyjnej bazy danych do obsługi wizyt, kartotek zwierząt,
recept, magazynu leków i rozliczeń kliniki weterynaryjnej.

Modele danych przygotowano w PowerDesignerze. Projekt obejmował dwa warianty
bazy: PostgreSQL 18 i Sybase SQL Anywhere 12.

## Zakres projektu

- Model konceptualny i fizyczny bazy danych.
- Powiązania między zwierzętami, właścicielami, wizytami i receptami.
- Widoki do przeglądania historii leczenia i braków magazynowych.
- Wyzwalacze do sprawdzania poprawności dat i aktualizacji stanu magazynu leków.

## Diagram konceptualny

![Diagram bazy danych kliniki weterynaryjnej](diagram.jpeg)

## Pliki modeli

- [Model konceptualny (CDM)](Weterynarz_CDM.cdm)
- [Model fizyczny dla SQL Anywhere 12 (PDM)](Weterynarz_PDM_Postgres.pdm)
