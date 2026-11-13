De Semantische Selectie Tool is een statische browserapplicatie in TypeScript, HTML en CSS. De build bundelt de interface en neemt de benodigde gegevensbestanden op. GitHub Pages is de beoogde distributieomgeving. De browser verwerkt de gegevens lokaal, zonder eigen backend, serverdatabase, verplichte externe API of live AI-verzoeken.

## Gegevens en zoekfuncties

De gegevenslaag laadt de gekozen lijst op aanvraag en hergebruikt geladen gegevens binnen de sessie. Trefwoordzoeken gebruikt een lokale index op officiële tekst. De begripsgerichte modus laadt het lexicon en de relaties voor de gekozen lijst pas wanneer die modus wordt gebruikt. De officiële brongegevens en aanvullende zoekverrijking staan in afzonderlijke gegevensbestanden.

De doorlopende tabellen en Excel-downloads gebruiken dezelfde compacte publicatieprojecties. De originele gegevenslaag ondersteunt de boom, zoekfuncties en details. Bronverwijzingen, technische identificaties en afzonderlijke aantekeningen helpen om de weergave terug te leiden naar het juiste record.

## Controle en onderhoud

Schema- en verwijzingscontroles bewaken de technische samenhang. Module- en browsertests controleren onder meer laden, navigatie, zoeken en downloads. De repository bevat de datasets, schema’s, publicatiebestanden en controles voor reproduceerbaar onderhoud.

[Gegevenslaag](https://github.com/EGRten/semantische-selectie-tool/blob/main/docs/gegevenslaag.md) · [Veldmatrix](https://github.com/EGRten/semantische-selectie-tool/blob/main/docs/publicatie-veldmatrix.md) · [Releaseacceptatie](https://github.com/EGRten/semantische-selectie-tool/blob/main/docs/release-acceptatie.md)