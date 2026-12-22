## Zasady konkursu SRD
### Zespoły
Na czas konkursu należy dobrać się w zespoły. Proszę nazwać zespół (nazwa zespołu pojawi się w tabeli z wynikami). Proszę nie używać danych osobowych w nazwach.

### Zbiór danych i cel konkursu
Celem konkursu jest uzyskanie jak największej metryki celu w klasyfikacji zmiennej celu **IsIPA**.
Metryką celu jest:
* [**F1-Score**](https://en.wikipedia.org/wiki/F-score) dla grup 11, 13, 15, 17,
* [**Accuracy**](https://en.wikipedia.org/wiki/Accuracy_and_precision) dla grup 12, 14, 16.

Do stworzenia i optymalizacji modelu proszę wykorzystać zbiór danych **IPA.csv**, natomiast finalną predykcję należy wykonać na zbiorze **IPA_test.csv**. Opis zbioru znajduje się w pliku **IPA_description.txt**.


### Zgłaszanie wyników
Wyniki należy przesłać na adres **lkrain@sgh.waw.pl** lub **mruteck@sgh.waw.pl** do końca zajęć danej grupy. W treści maila należy podać nazwę grupy oraz imiona i nazwiska członków - wystarczy mail od jednego członka grupy.

Jako załączniki należy zamieścić:
1. Skrypt/notatnik z wykorzystanym kodem (w dowolnym języku programowania)
2. Plik CSV o nazwie **[nazwa_grupy]_prediction.csv** zawierający jedną kolumnę z 5000 obserwacji (i opcjonalnym nagłówkiem) z wartościami 1/0 lub TRUE/FALSE oznaczających predykcję dla kolejnych wierszy ze zbioru testowego **IPA_test.csv**.

Proszę sprawdzić czy kolejność predykcji zgadza się z kolejnością obserwacji w zbiorze testowym. Proszę również zwrócić uwagę na braki danych w zbiorze testowym - należy je odpowiednio obsłużyć tak, aby otrzymać dokładnie 5000 predykcji.

Tabela z rankingiem zespołów pojawi się na GitHubie w poniższym pliku README. Najlepszy zespół w każdej grupie zajęciowej otrzyma dodatkowe 5 punktów, kolejny 4 punkty, itd.

Życzę powodzenia.

## Wyniki

**Grupa 11**

| **Zespół**        | **F1-score** | **Punkty** | **Model**                                                 | **Język** |
|-------------------|--------------|------------|-----------------------------------------------------------|-----------|
| 404 IPA Not Found | 0.7995       | 5          | Ensemble: logistic regression + CatBoost + LightGBM + MLP | Python    |
| Jupiterki         | 0.7962       | 4          | Ensemble: Random Forest + HistGradientBoosting + XGBoost  | Python    |
| Meow              | 0.7944       | 3          | Ensemble: XGBoost + Random Forest                         | R         |
| Żmije             | 0.7936       | 2          | Ensemble: XGBoost + XGBoost + KNN                         | Python    |
| ŁAK               | 0.7896       | 1          | HistGradientBoosting                                      | Python    |
| Misie Kolorowe    | 0.7054       | 0          | Logistic Regression                                       | Python    |

**Grupa 12**

| **Zespół**   | **Accuracy** | **Punkty** | **Model**                                                           | **Język** |
|--------------|--------------|------------|---------------------------------------------------------------------|-----------|
| Opusy        | 0.8742       | 5          | Ensemble: CatBoost, LightGBM, XGBoost i TabICL                      | Python    |
| skibidisigma | 0.8712       | 4          | Ensemble: LightGBM, XGBoost, CatBoost, ExtraTrees, RF, Log Reg, MLP | Python    |
| Karczochy    | 0.8698       | 3          | HistGradientBoosting + CatBoost                                     | Python    |

**Grupa 13**

| **Zespół**  | **F1-score** | **Punkty** | **Model**                                                                                               | **Język** |
|-------------|--------------|------------|---------------------------------------------------------------------------------------------------------|-----------|
| KIWS        | 0.7984       | 5          | ?                                                                                                       | Python    |
| JDTJ        | 0.7978       | 4          | HistGradientBoosting                                                                                    | Python    |
| Spsosz      | 0.7973       | 3          | XGBoost                                                                                                 | Python    |
| Renifery 67 | 0.7970       | 2          | Ensemble: LightGBM, CatBoost, XGBoost, ExtraTrees, MLP                                                  | Python    |


**Grupa 14**

| **Zespół**         | **Accuracy** | **Punkty** | **Model**                                                  | **Język** |
|--------------------|--------------|------------|------------------------------------------------------------|-----------|
| Misspredict        | 0.8722       | 5          | Ensemble: HGB, RF, ExtraTrees, LightGBM, XGBoost, CatBoost | Python    |
| SRDoom             | 0.8720       | 4          | XGBoost                                                    | Python    |
| Niechińska Agentka | 0.8712       | 3          | HistGradientBoosting                                       | Python    |

**Grupa 15**

| **Zespół** | **F1-score** | **Punkty** | **Model** | **Język** |
|------------|--------------|------------|-----------|-----------|
| Juhuski    | 0.7978       | 5          | XGBoost   | Python    |
| Rumba      | 0.7969       | 4          | XGBoost   | Python    |

**Grupa 16**

| **Zespół**                | **Accuracy** | **Punkty** | **Model**                                               | **Język** |
|---------------------------|--------------|------------|---------------------------------------------------------|-----------|
| Ensemble: Claude + Gemini | 0.8736       | 5          | Ensemble: LightGBM, XGBoost, CatBoost, ExtraTrees i MLP | Python    |
| Tresmontadidos            | 0.8726       | 4          | Ensemble: LightGBM, XGBoost, CatBoost, ExtraTrees i MLP | Python    |
| XDDMM                     | 0.8724       | 3          | Ensemble: LightGBM, CatBoost, XGBoost                   | Python    |

**Grupa 17**

| **Zespół**       | **F1-score** | **Punkty** | **Model**                                                                | **Język** |
|------------------|--------------|------------|--------------------------------------------------------------------------|-----------|
| Floryda          | 0.8013       | 5          | Ensemble: CatBoost + RF + XGBoost + LightGBM + HistGB                    | Python    |
| Śpiochy          | 0.7986       | 4          | LightGBM                                                                 | Python    |
| Duża Data        | 0.7980       | 3          | Ensemble: CatBoost, LightGBM, XGBoost, HGB, RF, MLP, KNN                 | Python    |
| Elegnackie Chamy | 0.7956       | 2          | Ensemble: XGBoost + CatBoost + ExtraTrees                                | Python    |
| LingLangs Opony  | 0.7953       | 1          | Ensemble: ExtraTrees + XGBoost + LightGBM + CatBoost + TabICL            | Python    |
| Syreny           | 0.7927       | 0          | Ensemble: HistGradientBoosting + Random Forest + ExtraTrees              | Python    |
