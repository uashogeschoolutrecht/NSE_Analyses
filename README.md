# NSE-Analyses

Data analyses uitgevoerd voor de Nationale Studenten Enquête, zie ook de
wiki: <https://github.com/uashogeschoolutrecht/NSE_Analyses/wiki>

1.  Significantie analyses
2.  Prioriteitenmatrix

Belangrijke notities bij het gebruik van NSE respondent data

<https://github.com/uashogeschoolutrecht/NSE_Analyses/wiki/Methoden-weegfactor-&-normalisatie>

## 
"This work made use of the Dutch national e-infrastructure with the support of the SURF Cooperative using grant no. EINF-3303."


# Python analyses
Installatie

```bash
pip install -r requirements-dwh.txt
```

Maak een `.env`-bestand met de servertemplate en database namen:

```dotenv
DWH_SERVER_TEMPLATE=your-server-{otap}.database.windows.net
DWH_DATABASE=your-database
```

Vervang de voorbeeldwaarden door de eigen configuratie. `{otap}` wordt
vervangen door de gekozen omgeving, bijvoorbeeld `dev`. Het `.env`-bestand
wordt niet door Git gevolgd. Bestaande omgevingsvariabelen hebben voorrang.

### Gegevens uit het DWH ophalen

Voer de cel in `NSE_inst_datacleaning.ipynb` uit. Pas indien nodig de
omgeving, het schema en de tabelnaam aan. De query haalt maximaal 10 rijen
op als een pandas DataFrame.

Voor de tabel zijn leesrechten nodig. Controleer of gegevens op je scherm
getoond mogen worden; de cel slaat geen gegevens op.