# Classificació del gènere de cançons de Spotify

## 1. Objectiu

L’objectiu és predir el gènere d’una cançó a partir de les seves característiques musicals. És un problema de classificació supervisada: cada observació té una etiqueta coneguda, `track_genre`, i volem que un model aprengui a predir-la per a cançons que no ha vist durant l’entrenament.

## 2. Dades

La font és el [Spotify Tracks Dataset de Kaggle](https://www.kaggle.com/datasets/maharshipandya/-spotify-tracks-dataset). Conté 114.000 registres i 114 gèneres, cadascun amb 1.000 files. Com que tots els gèneres empaten en nombre de registres, n’hem seleccionat sis de coneguts i variats: **classical, hip-hop, jazz, metal, pop i rock**. La mostra inicial conté 6.000 files.

Analitzem 13 variables relacionades amb l’àudio: durada, ballabilitat, energia, tonalitat, sonoritat, mode, presència de veu, acústica, instrumentalitat, presència de públic, valència, tempo i compàs.

Com a particularitat, la sonoritat (`loudness`) està expressada en decibels, una escala logarítmica.

## 3. Registres repetits i etiquetes ambigües

Hem observat que alguns enregistraments apareixen més d’una vegada, de vegades amb identificadors diferents o associats a diversos gèneres. Per reduir el risc que una mateixa cançó aparegui tant a entrenament com a test, agrupem les files que comparteixen identificador, artista i títol normalitzats, o exactament les mateixes 13 característiques musicals. Les coincidències són transitives: si A coincideix amb B i B amb C, formen un sol grup.

Hem exclòs tots els grups que contenen més d’una etiqueta entre els sis gèneres, perquè en aquest treball cada cançó ha de tenir una sola classe. Dels altres grups conservem una fila per grup. Això dona el resultat següent:

| Etapa                                        | Files |
| -------------------------------------------- | -----:|
| Selecció inicial                             | 6.000 |
| Files de grups amb més d’un gènere, excloses | 486   |
| Files addicionals repetides, retirades       | 1.699 |
| Mostra després de retirar duplicats          | 3.815 |

La regla és conservadora: dues versions poden compartir artista i títol, i dues cançons diferents podrien tenir els mateixos valors d’àudio. Per tant, podem haver agrupat observacions diferents. A més, que una cançó tingui diversos gèneres no vol dir que les etiquetes siguin errònies. Els resultats descriuen les cançons que tenen un únic gènere segons aquesta regla; els grups amb diversos gèneres queden fora de l’avaluació.

## 4. Separació i exploració

Hem reservat el 20% de la mostra per al test final i hem deixat el 80% per al desenvolupament: inicialment, 3.052 i 763 cançons, respectivament. Després hem retirat una cançó sospitosa de desenvolupament, que queda amb **3.051**. El test no s’ha modificat. La separació inicial és estratificada segons el gènere. La validació creuada també és estratificada i hem comprovat que els grups no es comparteixin entre entrenament i validació. L’exploració i la comparació de models següents utilitzen només desenvolupament. Com que conservem una sola fila per grup abans de separar, cap grup pot aparèixer als dos conjunts. 

Després de la neteja, les classes deixen d’estar perfectament equilibrades:

| Gènere    | Cançons de desenvolupament |
| --------- | --------------------------:|
| classical | 634                        |
| hip-hop   | 503                        |
| jazz      | 374                        |
| metal     | 610                        |
| pop       | 523                        |
| rock      | 407                        |

![Distribució de gèneres](figures/01_generes.png)

No hi ha valors nuls explícits en cap columna de desenvolupament. Això no descarta que algun valor absent estigui codificat d’una altra manera.

Les distribucions de les característiques mostren diferències entre gèneres: per exemple, la mediana d’energia és aproximadament 0,88 en metal i 0,14 en classical. La mediana d’acousticness és aproximadament 0,97 en classical i propera a zero en metal. També hi ha solapament entre distribucions, de manera que una característica sola no identifica necessàriament el gènere.

![Característiques musicals per gènere](figures/02_caracteristiques.png)

La correlació de Pearson entre energia i acousticness és aproximadament −0,85, mentre que entre energia i loudness és aproximadament 0,85. La tonalitat `key` és una categoria codificada numèricament i no s’ha inclòs al mapa de correlació de variables contínues.

![Correlacions de Pearson](figures/03_correlacions.png)

## 5. Auditoria de qualitat i decisions sobre les dades

### Quines columnes utilitzem?

| Tipus i funció         | Columnes                                          | Decisió                                                                    |
| ---------------------- | ------------------------------------------------- | -------------------------------------------------------------------------- |
| Identificador exportat | `Unnamed: 0`                                      | No entra al model: és un índex del fitxer.                                 |
| Identitat i text       | `track_id`, `artists`, `album_name`, `track_name` | No entren al model; ajuden a identificar duplicats i a interpretar errors. |
| Grup calculat          | `grup`                                            | Serveix per controlar duplicats; no és una característica musical.         |
| Metadades              | `popularity`, `explicit`                          | `popularity` queda fora; `explicit` es prova als models.                   |
| Àudio                  | Les 13 variables indicades a l’apartat 2          | Excloem `key` dels models; `mode` és binari i `time_signature` és discret. |
| Objectiu               | `track_genre`                                     | És el gènere que volem predir, no una entrada.                             |

No hi ha cap `NaN` explícit a desenvolupament, ni tan sols a les metadades. 

![Percentatge de nuls per columna](figures/05_nuls.png)

### Rangs i zeros

Les set variables acotades entre 0 i 1 (`danceability`, `energy`, `speechiness`, `acousticness`, `instrumentalness`, `liveness` i `valence`) no tenen valors fora d’aquest interval a desenvolupament. Els zeros no signifiquen el mateix a totes les columnes: `key=0` és una tonalitat codificada, `mode=0` és un mode i `instrumentalness=0` pot ser una mesura vàlida. No els hem substituït de manera general.

Una observació, **Hello, Dolly!**, atribuïda a Louis Armstrong i etiquetada com a jazz, presenta simultàniament `tempo=0`, `time_signature=0`, `danceability=0`, `speechiness=0` i `valence=0`. Hem retirat aquesta única observació de desenvolupament perquè la combinació dels cinc zeros fa sospitar que les mesures no són fiables. El fitxer no documenta la causa dels zeros, de manera que no afirmem saber quines mesures són errònies. 

### Durades i altres valors extrems

A desenvolupament hi ha **2 cançons de menys de 30 segons i 36 de més de 10 minuts**. El gràfic usa escala logarítmica per mostrar la durada sense haver de descartar-ne les cues. Entre els casos breus hi ha moviments de música clàssica i entre els llargs hi ha enregistraments extensos. Els títols són compatibles amb aquestes durades, però no els hem verificat amb una font externa. No eliminem files únicament perquè superin un llindar arbitrari.

![Durada i tempo per gènere](figures/06_durada_tempo.png)

El notebook inclou sis gràfics addicionals per comparar ballabilitat, presència de veu, valència, sonoritat, presència de públic i durada entre els gèneres. Les distribucions se solapen: serveixen per explorar possibles senyals.

![Altres atributs per gènere](figures/07_variables_per_genere.png)

### Solapament entre gèneres

Hem comparat les distribucions de pop i hip-hop, i de rock i metal, en energia, ballabilitat i acústica. En cada gràfic les barres representen la proporció de cançons de cada gènere, per poder comparar classes de mides diferents.

![Distribucions de pop i hip-hop, i de rock i metal](figures/14_solapament_generes.png)

Pop i hip-hop se solapen en les tres característiques, tot i que hip-hop té una mediana de ballabilitat més alta. Metal concentra més cançons amb energia alta que rock. Dividint cada variable en 20 intervals i sumant la proporció compartida en cadascun, el solapament d’energia és **0,766 per a pop i hip-hop** i **0,583 per a rock i metal**. Aquest valor depèn dels intervals utilitzats i descriu una variable cada vegada.

### Rangs i escales de les variables

A desenvolupament, la durada va de **17.453 a 2.544.561 ms**, mentre que la ballabilitat va de **0,071 a 0,964** i el tempo de **35,928 a 214,016 BPM**. Les variables tenen unitats i escales diferents: sense un preprocessament adequat, la durada podria dominar les distàncies en models com KNN. Els codis de `key` no representen una escala contínua de distàncies musicals.

![Rangs i medianes de les característiques](figures/08_rangs_escales.png)

### Distribucions de les característiques

Els histogrames mostren que `speechiness`, `instrumentalness` i `liveness` acumulen molts valors a la part baixa i tenen cues cap a valors més alts. La durada també té una cua llarga. Això pot ser rellevant per escollir un escalat o una transformació.

![Distribucions dels atributs numèrics](figures/09_distribucions.png)

### Valors extrems segons IQR

La regla descriptiva de l’interval interquartílic (IQR) marca valors per sota de Q1 − 1,5 × IQR o per sobre de Q3 + 1,5 × IQR. Assenyala **160 valors de durada** i **686 valors d’instrumentalness**. En una variable acumulada prop de zero, aquest criteri pot marcar moltes observacions perfectament vàlides; a més, la mateixa cançó pot estar marcada en diverses variables. Per això no eliminem cap fila amb aquesta regla. El notebook mostra els límits i exemples de valors mínims i màxims per variable.

![Valors marcats amb la regla IQR](figures/10_extrems_iqr.png)

### Efecte de la deduplicació i dels gèneres ambigus

Aquesta anàlisi descriu les **6.000 files inicials abans de la partició**, ja que és quan es va fer el filtratge. Dels 1.000 registres inicials per gènere, després de treure els grups ambigus i els duplicats en quedaven 793 de classical i 468 de jazz. La neteja modifica, per tant, la composició de la mostra. Aquest recompte és anterior a la retirada posterior de la cançó amb cinc zeros.

![Efecte del filtratge i grups ambigus](figures/11_duplicats_ambiguitat.png)

El mapa mostra **101 grups** amb etiquetes hip-hop i pop i **56 grups** amb etiquetes metal i rock. Un grup amb més de dos gèneres pot contribuir a diverses parelles. No és una prova que les etiquetes siguin errònies: podria tractar-se de solapament legítim o de versions diferents agrupades per la nostra regla.

### Concentració d’artistes

En desenvolupament hi ha **1.989 noms d’artista normalitzats**. Les deu entrades més freqüents apareixen, almenys una vegada, en **447 de 3.051 cançons (14,7%)**. Mozart apareix acreditat en 207 cançons; en música clàssica aquest crèdit pot correspondre al compositor, no necessàriament a l’intèrpret.

![Concentració i diversitat d’artistes](figures/12_artistes.png)

Hem separat els noms amb `;`, eliminat espais i ignorat majúscules. Una col·laboració compta per a cadascun dels artistes, però només una vegada en el percentatge de cançons amb almenys un dels deu més freqüents. No hem fusionat possibles àlies. La diversitat per gènere depèn també de la mida de cada classe i de com es consignen els crèdits.

## 6. Comparació de models

Hem comparat regressió logística, KNN, SVM i arbre de decisió amb validació creuada estratificada de cinc folds. La mètrica principal és l’**F1 macro**, que dona el mateix pes a cada gènere; també mostrem l’accuracy.

Hem tret `key` perquè, en les proves amb validació creuada, els models sense aquesta variable han obtingut un F1 macro similar o lleugerament superior. Així simplifiquem les dades d’entrada sense perdre rendiment en aquestes proves. Les variables numèriques s’escalen per a la regressió logística, KNN i SVM; l’arbre no necessita escalat. El preprocessament s’ajusta amb les dades d’entrenament de cada fold.

### Baseline

Com a referència utilitzem un classificador que prediu sempre la classe més freqüent de l'entrenament de cada fold, sense mirar les característiques. Amb els mateixos cinc folds de desenvolupament obté un **F1 macro de 0,0573** i una **accuracy de 0,2078**. Com que només prediu una classe a cada fold, no identifica les altres; els models de la comparació superen aquesta referència.

### Configuracions inicials

| Model               | F1 macro | Desviació entre folds | Accuracy |
| ------------------- | --------:| ---------------------:| --------:|
| Regressió logística | 0,5981   | 0,0155                | 0,6378   |
| KNN                 | 0,5232   | 0,0135                | 0,5687   |
| SVM                 | 0,6033   | 0,0202                | 0,6441   |
| Arbre de decisió    | 0,4983   | 0,0125                | 0,5264   |

### Encerts per gènere

El gràfic mostra el percentatge de cançons de cada gènere correctament classificades pels models inicials. Les prediccions provenen de validació creuada sobre desenvolupament.

![Encerts per gènere i model](figures/16_encerts_per_genere.png)

Ens centrarem especialment a entendre les cançons de rock que es confonen amb altres gèneres. En les configuracions inicials, els quatre models encerten menys del 32% de les cançons de rock.

### Cerca d’hiperparàmetres

Hem provat diverses configuracions amb els mateixos folds i hem triat la que obté més F1 macro mitjà.

| Model               | F1 macro | Desviació entre folds | Accuracy |
| ------------------- | --------:| ---------------------:| --------:|
| Regressió logística | 0,5981   | 0,0155                | 0,6378   |
| KNN                 | 0,5807   | 0,0122                | 0,6169   |
| SVM                 | 0,6091   | 0,0167                | 0,6493   |
| Arbre de decisió    | 0,5389   | 0,0134                | 0,5752   |

| Model               | Millors paràmetres                          |
| ------------------- | ------------------------------------------- |
| Regressió logística | `C=1`                                       |
| KNN                 | `n_neighbors=21`, `p=1`, `weights=distance` |
| SVM                 | `kernel=rbf`, `C=10`, `gamma=0.01`          |
| Arbre de decisió    | `max_depth=None`, `min_samples_leaf=15`     |

![Comparació dels quatre models](figures/04_models_cv.png)

La SVM obté l’F1 macro més alt de les configuracions provades, seguida de la regressió logística. Les puntuacions corresponen a la validació utilitzada per triar els hiperparàmetres.

### Preprocessament i variables

Hem comparat l’escalat actual amb `RobustScaler`, i hem provat d’afegir `key` o de retirar `loudness` per separat. Hem mantingut els hiperparàmetres seleccionats en la cerca anterior i els mateixos cinc folds.

| Model               | Actual | RobustScaler | Amb `key` | Sense `loudness` |
| ------------------- | ------:| ------------:| ---------:| ----------------:|
| Regressió logística | 0,5981 | 0,5936       | 0,5968    | 0,5857           |
| KNN                 | 0,5807 | 0,5585       | 0,5631    | 0,5671           |
| SVM                 | 0,6091 | 0,5997       | 0,6064    | 0,5986           |
| Arbre de decisió    | 0,5389 | —            | 0,5385    | 0,5401           |

![Comparació del preprocessament i les variables](figures/17_preprocessament_variables.png)

`RobustScaler` dona un resultat inferior a l’escalat actual en els tres models on s’ha provat. Treure `loudness` redueix l’F1 macro de la regressió logística, KNN i SVM; en l’arbre la diferència és petita. Els hiperparàmetres s’han seleccionat amb aquests mateixos folds, de manera que les puntuacions no són una avaluació independent.

## 7. Errors en les cançons de rock

Hem analitzat les 407 cançons de rock de desenvolupament amb prediccions de validació creuada dels quatre models ajustats. Els hiperparàmetres s’han triat amb els mateixos folds, de manera que aquesta anàlisi no és una avaluació independent del procés de selecció.

![Prediccions de les cançons de rock](figures/18_errors_rock.png)

La SVM classifica **103 cançons com a rock**, **133 com a metal** i **91 com a pop**. Les 80 restants reben altres etiquetes. En els quatre models, les confusions principals són amb metal i pop.

![Coincidència d’errors dels models](figures/19_coincidencia_errors_rock.png)

Els quatre models fallen en **199 cançons** i encerten tots quatre en **34**. Per exemple, els quatre prediuen *505* d’Arctic Monkeys com a metal i *(Because) It’s Christmastime* de Chicago com a pop. El notebook inclou més exemples i les característiques d’aquestes cançons.

![Característiques de les cançons de rock segons la predicció de la SVM](figures/20_caracteristiques_errors_rock.png)

Les cançons de rock que la SVM prediu com a metal tenen una mediana d’energia de **0,829** i una mediana d’acousticness de **0,014**. Les predites com a pop tenen medianes de **0,539** i **0,429**, respectivament. 

## 8. Ponderació de la classe rock

Hem comparat la SVM amb pesos d’1 a 1,5 per a la classe rock, en passos de 0,1.

| Pes de rock | F1 macro | Recall rock | Precision rock | Falses prediccions de rock |
| -----------:| --------:| -----------:| --------------:| --------------------------:|
| 1           | 0,6091   | 0,2530      | 0,4412         | 135                        |
| 1,1         | 0,6132   | 0,2972      | 0,4312         | 162                        |
| 1,2         | 0,6145   | 0,3488      | 0,3997         | 213                        |
| 1,3         | 0,6141   | 0,3734      | 0,3868         | 241                        |
| 1,4         | 0,6131   | 0,3880      | 0,3731         | 264                        |
| 1,5         | 0,6085   | 0,4126      | 0,3567         | 304                        |

![Efecte del pes de rock en les mètriques i els gèneres](figures/21_pes_rock.png)

El pes **1,2** obté l’F1 macro més alt de l’interval provat: 0,6145. El recall de rock passa de 0,2530 a 0,3488, mentre que la precision baixa de 0,4412 a 0,3997. Les falses prediccions de rock passen de 135 a 213. 

Hem triat el pes **1,2** per a `rock` com a configuració candidata de la SVM.

## 9. Duplicats, ajust conjunt i transformacions

Hem comparat les proves amb cinc folds de desenvolupament i una població comuna de validació de **2.959 cançons**. Hi ha 92 grups amb el mateix artista i títol però amb característiques diferents. Per a la medoide hem comparat les files de cada grup amb escales fixes i n’hem conservat una de real.

| Duplicats    | F1 macro | Recall rock | Precision rock |
| ------------ | --------:| -----------:| --------------:|
| Primera fila | 0,6165   | 0,3556      | 0,4020         |
| Medoide      | 0,6158   | 0,3557      | 0,3999         |
| Descartar    | 0,6161   | 0,3451      | 0,4068         |

La cerca conjunta ha provat 12 combinacions de `C`, `gamma` i pes de rock. La millor manté `C=10`, `gamma=0.01` i pes **1,2**. També hem provat `log1p` sobre la durada, la instrumentalitat i totes dues: la transformació conjunta obté l’F1 macro més alt de les quatre opcions, **0,6182**.

![Comparació de les proves](figures/22_comparacio_proves.png)

En combinar les millors opcions, l’F1 macro passa de **0,6165 a 0,6182** i el recall de rock, de **0,3556 a 0,3532**.

## 10. Random Forest

El Random Forest combina les prediccions de molts arbres de decisió. Hem provat vuit configuracions de profunditat, mida mínima de fulla i pes de rock, amb els mateixos cinc folds que la SVM.

| Model         | F1 macro | Desviació entre folds | Recall rock | Precision rock |
| ------------- | --------:| ---------------------:| -----------:| --------------:|
| SVM, pes 1,2  | 0,6145   | 0,0196                | 0,3488      | 0,3997         |
| Random Forest | 0,6164   | 0,0138                | 0,3243      | 0,4056         |

La millor configuració del Random Forest utilitza 120 arbres, `max_depth=None`, `min_samples_leaf=2` i pes 1,2 per a rock. La diferència d’F1 macro entre els dos models és petita; la SVM detecta una proporció més alta de cançons de rock.

![Encerts per gènere de la SVM i el Random Forest](figures/23_random_forest.png)

De les **199 cançons de rock** que fallaven els quatre models anteriors, el Random Forest n’encerta **20**. Continua classificant *505* d’Arctic Monkeys com a metal i *Army Dreamers* de Kate Bush com a jazz. Les prediccions són de validació creuada sobre desenvolupament.

## 11. Gradient boosting

El gradient boosting combina arbres construïts successivament. Hem provat vuit configuracions amb i sense `explicit`, utilitzant l’F1 macro per seleccionar-les.

| Variables        | F1 macro | Desviació entre folds | Recall rock | Precision rock |
| ---------------- | --------:| ---------------------:| -----------:| --------------:|
| Sense `explicit` | 0,6105   | 0,0205                | 0,3071      | 0,3929         |
| Amb `explicit`   | 0,6117   | 0,0210                | 0,3219      | 0,4088         |

![Gradient boosting amb i sense explicit](figures/25_gradient_boosting.png)

La millor configuració de cada prova utilitza 100 iteracions, `learning_rate=0.05`, `max_leaf_nodes=15` i el mateix pes per a totes les classes. Amb `explicit` l’F1 macro és 0,6117, davant de 0,6164 del Random Forest i 0,6145 de la SVM amb pes 1,2.

## 12. Escalat d’`explicit` i ajust dels models

Hem tornat a ajustar els models amb `explicit` com a variable binària. Per a la regressió logística, KNN i SVM hem comparat el valor 0/1 amb `StandardScaler`; per als arbres hem mantingut 0/1. 

| Model               | Tractament d’`explicit` | F1 macro | Recall rock | Precision rock |
| ------------------- | ----------------------- | --------:| -----------:| --------------:|
| Regressió logística | Escalada                | 0,6029   | 0,3144      | 0,3966         |
| KNN                 | 0/1                     | 0,5838   | 0,2849      | 0,3632         |
| SVM, pes 1,2        | Escalada                | 0,6143   | 0,3439      | 0,3953         |
| Arbre de decisió    | 0/1                     | 0,5392   | 0,1768      | 0,3594         |
| Random Forest       | 0/1                     | 0,6158   | 0,3513      | 0,4303         |
| Gradient boosting   | 0/1                     | 0,6117   | 0,3219      | 0,4088         |

![Comparació dels models amb explicit ajustada](figures/26_explicit_ajustada.png)

Amb `explicit` i els paràmetres ajustats, el Random Forest obté un F1 macro de **0,6158** i un recall de rock de **0,3513**. Sense `explicit`, la configuració anterior obté **0,6164** i **0,3243**, respectivament. Les puntuacions utilitzen els mateixos folds de cerca i no són una avaluació independent.

## 13. Xarxa neuronal

Hem provat una xarxa MLP amb dues capes de 64 i 32 neurones, `alpha=1`, `explicit` escalada i pes 1,2 per a rock.

| Model                        | F1 macro | Desviació entre folds | Recall rock | Precision rock |
| ---------------------------- | --------:| ---------------------:| -----------:| --------------:|
| Random Forest amb `explicit` | 0,6158   | 0,0183                | 0,3513      | 0,4303         |
| MLP                          | 0,6221   | 0,0196                | 0,3783      | 0,3919         |

![Comparació de la xarxa neuronal i el Random Forest](figures/27_mlp.png)

La MLP obté un F1 macro i un recall de rock més alts, però una precision de rock inferior. La configuració s’ha triat amb els mateixos folds de la comparació.

## 14. Comparació final dels candidats

Hem comparat les configuracions seleccionades amb els mateixos cinc folds.

| Model                              | F1 macro | Desviació F1 | Recall rock | Precision rock |
| ---------------------------------- | --------:| ------------:| -----------:| --------------:|
| MLP amb `explicit`                 | 0,6221   | 0,0196       | 0,3783      | 0,3919         |
| Random Forest                      | 0,6164   | 0,0138       | 0,3243      | 0,4056         |
| Random Forest amb `explicit`       | 0,6158   | 0,0183       | 0,3513      | 0,4303         |
| SVM, pes 1,2                       | 0,6145   | 0,0196       | 0,3488      | 0,3997         |
| Gradient boosting amb `explicit`   | 0,6117   | 0,0210       | 0,3219      | 0,4088         |
| Regressió logística amb `explicit` | 0,6029   | 0,0179       | 0,3144      | 0,3966         |
| KNN amb `explicit`                 | 0,5838   | 0,0179       | 0,2849      | 0,3632         |
| Arbre de decisió amb `explicit`    | 0,5392   | 0,0323       | 0,1768      | 0,3594         |

Triem el Random Forest amb `explicit`. Tot i que la MLP obté un F1 macro més alt, preferim el Random Forest. Amb `explicit`, detecta més cançons de rock i té més precision de rock que sense aquesta variable, amb un F1 macro molt semblant.

## 15. Avaluació del model final

Hem entrenat el Random Forest amb tot el conjunt de desenvolupament i l’hem avaluat amb les 763 cançons del test reservat.

![Matriu de confusió del Random Forest al test](figures/28_matriu_confusio_test.png)

| Mètrica        | Test   |
| -------------- | ------:|
| F1 macro       | 0,6280 |
| Accuracy       | 0,6606 |
| Recall rock    | 0,3431 |
| Precision rock | 0,4118 |

L’F1 macro de test és semblant al de validació creuada (0,6158). El model detecta el 34,3 % de les cançons de rock del test.

## 16. Revisió de les etiquetes

Hem contrastat amb fonts externes algunes cançons de desenvolupament etiquetades com a rock. Hi ha errors en què l’etiqueta és compatible amb les fonts: [*505* d’Arctic Monkeys](https://axis.wmg.com/h/sellsheets/2-26-13_3-5-13.pdf#page=3) pertany a un àlbum classificat com a rock i [*All the Small Things* de blink-182](https://en.wikipedia.org/wiki/All_the_Small_Things) es descriu com a pop-punk i punk rock; els quatre models inicials les classificaven com a metal.

També hi ha etiquetes discutibles: [*A Que No Me Dejas* d’Alejandro Sanz i Alejandro Fernández](https://music.apple.com/us/album/a-que-no-me-dejas-feat-alejandro-fern%C3%A1ndez-single/1444889608) apareix com a pop llatí, tot i que [una altra font](https://musicbase.net/a-que-no-me-dejas) també inclou pop rock; [*A Thousand Years, Pt. 2* de Christina Perri i Steve Kazee](https://geerdes.media/apps/midifile/en/a-thousand-years-part-2-christina-perri-steve-kazee-36797.00.html) es classifica com a pop. La pertinença a més d’un gènere pot fer que una predicció diferent de l’etiqueta única sigui raonable.

La revisió suggereix que les etiquetes poden contribuir als errors, però no els expliquen tots: també fallen cançons amb una etiqueta de rock recolzada per les fonts. Les mostres revisades són petites i no permeten quantificar l’efecte global de les etiquetes ni descartar que sigui important.

## 17. Interpretació del resultat

El Random Forest final obté un **F1 macro de 0,6280** i una **accuracy de 0,6606** al test. L’F1 macro dona el mateix pes a cada gènere, de manera que els resultats baixos d’una classe afecten la mitjana encara que el model identifiqui bé altres classes. La matriu de l’apartat 15 mostra diferències clares: el model encerta **145 de 159** cançons de classical, però només **35 de 102** de rock i **59 de 131** de pop.

En el test, el model classifica **38 de les 102 cançons de rock com a metal** i **17 com a pop**. També hi ha confusió entre pop i hip-hop en les dues direccions: 31 cançons de pop es prediuen com a hip-hop i 24 de hip-hop com a pop. Això indica quines parelles concentren errors; no demostra per si sol per què es produeixen.

### Solapament entre gèneres

Les característiques no separen els gèneres de manera neta. En desenvolupament, les medianes d’energia són **0,884** per a metal, **0,692** per a rock i **0,616** per a pop. La mediana d’acousticness és **0,003**, **0,127** i **0,311**, respectivament. Són valors centrals: dins de cada gènere hi ha cançons amb característiques diferents i les distribucions se solapen.

Això es veu en els errors de la SVM inicial: de les **407 cançons de rock** de desenvolupament, en prediu **133 com a metal** i **91 com a pop**. Les predites com a metal tenen una mediana d’energia de **0,829** i d’acousticness de **0,014**; les predites com a pop tenen medianes de **0,539** i **0,429**. Els errors segueixen, per tant, perfils diferents dins del mateix rock.

La taula mostra exemples concrets de desenvolupament. Tots estan etiquetats com a rock i la SVM inicial els classifica en un altre gènere:

| Cançó                                                      | Energia | Acousticness | Predicció de la SVM |
| ---------------------------------------------------------- | -------:| ------------:| ------------------- |
| *505* — Arctic Monkeys                                     | 0,866   | 0,00287      | Metal               |
| *All the Small Things* — blink-182                         | 0,900   | 0,01090      | Metal               |
| *A Great Big Sled* — The Killers i Toni Halliday           | 0,872   | 0,00223      | Metal               |
| *Aaoge Tum Kabhi* — The Local Train                        | 0,863   | 0,01520      | Metal               |
| *Afraid* — The Neighbourhood                               | 0,701   | 0,00892      | Metal               |
| *A Que No Me Dejas* — Alejandro Sanz i Alejandro Fernández | 0,665   | 0,42400      | Pop                 |
| *(Because) It’s Christmastime* — Chicago                   | 0,742   | 0,17200      | Pop                 |
| *Algún Lugar Encontraré* — Andrés Calamaro i Carlos Vives  | 0,520   | 0,41200      | Pop                 |
| *A Thousand Years, Pt. 2* — Christina Perri i Steve Kazee  | 0,281   | 0,61800      | Pop                 |

En aquests exemples, les cançons predites com a metal tenen valors d’acousticness més baixos que les predites com a pop. L’energia també sol ser més alta, però hi ha excepcions: *(Because) It’s Christmastime* té més energia que *Afraid*. La taula il·lustra els perfils, però no prova que aquestes dues variables determinin la predicció: la SVM utilitza també les altres entrades. Els exemples corresponen a validació creuada de desenvolupament, no al test del Random Forest final. Els altres models inicials també fallen aquestes cançons, però no sempre prediuen el mateix gènere.

El solapament també apareix entre gèneres diferents, com es veu a les distribucions de l’apartat 5. Per exemple, rock i metal comparteixen valors d’energia, i pop i hip-hop comparteixen valors de ballabilitat i acousticness. Les comparacions d’una variable ajuden a entendre el problema, però els models utilitzen diverses variables alhora i poden aprendre combinacions més complexes.

### Errors compartits i pes de rock

La regressió logística, KNN, la SVM i l’arbre inicials fallen tots quatre en **199 de les 407 cançons de rock** de desenvolupament. El Random Forest n’encerta 20, però continua fallant les altres 179. Per exemple, aquests models prediuen *505* d’Arctic Monkeys com a metal. La coincidència suggereix que algunes cançons són difícils de distingir amb les variables utilitzades, tot i que no demostra que sigui impossible millorar el model.

Donar més pes al rock ajuda a recuperar-ne més, però també augmenta les prediccions falses. En la prova amb la SVM, el pes 1,2 fa pujar el recall de rock de **0,2530 a 0,3488**, mentre que la precision baixa de **0,4412 a 0,3997**. És un compromís entre detectar més cançons de rock i mantenir fiables les prediccions d’aquesta classe.

### Confiança de les prediccions

En validació creuada sobre desenvolupament, agrupem les prediccions del Random Forest segons la probabilitat més alta assignada a un gènere:

| Probabilitat màxima     | Cançons | Encerts |
| ----------------------- | -------:| -------:|
| Menys de 0,40           | 890     | 42,7 %  |
| De 0,40 a menys de 0,50 | 604     | 52,0 %  |
| De 0,50 a menys de 0,60 | 387     | 63,0 %  |
| De 0,60 a menys de 0,70 | 289     | 78,9 %  |
| De 0,70 a menys de 0,80 | 235     | 85,5 %  |
| De 0,80 a menys de 0,90 | 248     | 93,5 %  |
| 0,90 o més              | 398     | 97,7 %  |

El model assigna una probabilitat màxima inferior a **0,50** a **1.494 de les 3.051 cançons**. En aquest grup es concentren **800 dels 1.063 errors**. En canvi, de les **646** prediccions amb una puntuació d’almenys **0,80**, el model n’encerta **621**.

El model tendeix a encertar més quan assigna una puntuació més alta al gènere predit. Globalment, el fet que moltes prediccions tinguin una puntuació màxima baixa i que s’hi concentrin molts errors és compatible amb una separació difusa entre alguns gèneres: amb les variables disponibles, el model sovint no troba un únic gènere clarament diferenciat.

### Casos d’ús

El cas d’ús principal és ajudar una persona que gestiona un catàleg musical a **revisar possibles inconsistències en les etiquetes**. El model proposa un dels sis gèneres estudiats i, si no coincideix amb l’etiqueta existent, la cançó es pot marcar per a revisió. Una discrepància no demostra que l’etiqueta sigui incorrecta: el model pot equivocar-se i una cançó pot encaixar en més d’un gènere. La decisió final correspon a la persona que revisa el catàleg.

També podria ajudar a **etiquetar cançons noves** proposant un gènere perquè una persona l’accepti o el corregeixi. Les prediccions amb una puntuació màxima baixa requereixen especialment aquesta revisió. Les puntuacions no estan calibrades i no s’ha establert cap llindar operatiu; caldria validar-lo abans d’utilitzar-lo per prioritzar revisions. En tots dos usos, el sistema es limita als sis gèneres i necessita les característiques musicals i la metadada `explicit` disponibles en el moment de la predicció.

## 18. Conclusió

El procés ha mostrat que classificar el gènere musical és més complex que trobar el model amb la puntuació més alta. Abans d’entrenar-los, hem hagut de tractar les cançons repetides i els grups amb diverses etiquetes. Aquesta neteja redueix el risc d’avaluar el model amb còpies de cançons ja vistes, però també fa que el resultat descrigui una mostra filtrada i deixi fora casos en què una cançó pot pertànyer a més d’un gènere.

La comparació de models ens ha obligat a valorar què volíem prioritzar. La MLP obté un F1 macro i un recall de rock més alts en validació creuada, mentre que el Random Forest amb `explicit` té una precision de rock més alta. Hem escollit aquest últim tenint en compte aquest compromís. Al test obté un **F1 macro de 0,6280** i una **accuracy de 0,6606**, però només detecta el **34,3 %** de les cançons etiquetades com a rock. Per tant, el resultat global és moderat i amaga una debilitat important en aquest gènere.

L’anàlisi dels errors apunta que una part important de la dificultat és definir i separar categories tan àmplies com **pop i rock** amb la informació disponible. Al test, moltes cançons de rock es classifiquen com a metal o pop, i també hi ha confusions entre pop i hip-hop. Diversos models fallen en algunes de les mateixes cançons. Això suggereix que el problema no depèn només del model escollit: les característiques se solapen i una mateixa cançó pot encaixar en més d’un gènere, tot i que aquí se li exigeix una única etiqueta. Algunes etiquetes també són discutibles, però la revisió feta no permet quantificar-ne l’efecte ni descartar que el model es pugui millorar.

Com a prova exploratòria sobre desenvolupament, hem avaluat amb validació creuada el Random Forest només amb **classical, hip-hop, jazz i metal**. Obté un **F1 macro de 0,8292** i una **accuracy de 0,8487**. La tasca té menys classes i utilitza la neteja inicial dels sis gèneres; per tant, no és directament comparable amb el problema de sis gèneres ni permet atribuir la diferència a una única causa.

La quantitat i la varietat de dades també limiten l’estudi: de les 6.000 files inicials, després de la neteja i la partició queden **3.051 cançons de desenvolupament**, de les quals **407 són rock**. Més cançons independents i variades, amb etiquetes contrastades i característiques d’àudio més detallades, podrien ajudar el model a aprendre millor els diferents estils; caldria comprovar-ne l’efecte, perquè afegir dades no garanteix una millora. Finalment, la partició pot compartir artistes entre entrenament i avaluació, de manera que una mostra independent d’artistes nous permetria estudiar millor la generalització.
