# Car Price Prediction

Detta projekt handlar om att analysera ett dataset med bilar och deras priser.  
Syftet är att bygga en modell som kan förutsäga priset på bilar baserat på deras egenskaper, samt att analysera vilka egenskaper som påverkar priset mest.

Jag har gjort följande steg i projektet:  

- **Dataförberedelse:**  
  Jag började med att undersöka datasetet för saknade värden och dubletter.  
  Kategoriska variabler konverterades till numeriska med one-hot encoding och numeriska värden skalerades.

- **EDA (Exploratory Data Analysis):**  
  Jag skapade visualiseringar och korrelationsmatriser för att se samband mellan olika variabler och priset.  
  Syftet med EDA var att identifiera vilka egenskaper som har störst påverkan på priset och att upptäcka eventuella mönster eller anomalier i data.

- **Modellering:**  
  Jag valde Random Forest Regression eftersom den är robust och är mindre känslig för överanpassning.  
  Data delades upp i träning (80%) och test (20%).  
  Träningsdatan användes för att lära modellen samband mellan bilens egenskaper och pris, medan testdatan sparades i `X_test.csv` och `y_test.csv` för utvärdering.  
  Genom Random Forest kan jag även analysera feature importance, alltså vilka egenskaper som bidrar mest till prisförutsägelsen.

- **Utvärdering:**  
  Modellens prestanda kontrollerades genom att jämföra predikterade priser med de faktiska priserna i `y_test.csv`.  
  Jag använde metrics som medelkvadratfel (MSE), medelabsolutfel (MAE) och R² för att mäta hur väl modellen förutsäger priserna.

- **Prediktion:**  
  När du öppnar `X_test.csv` ser du alla kolumner med bilens egenskaper.  
  Den första raden efter kolumnnamnen har index 0.  
  För att prediktera priset på en specifik bil:
  1. Välj index på bilen i `X_test.csv`.
  2. Hämta raden med det indexet.
  3. Använd modellen i `Modeling.ipynb` för att prediktera priset, den sista kodcellen i `Modeling.ipynb` .
     Modellen ger en uppskattning av priset i kronor.

  Skapad av: Paul Winkler
