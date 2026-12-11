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

| Mètrica | Test |
| --- | ---: |
| F1 macro | 0,6280 |
| Accuracy | 0,6606 |
| Recall rock | 0,3431 |
| Precision rock | 0,4118 |

L’F1 macro de test és semblant al de validació creuada (0,6158). El model detecta el 34,3 % de les cançons de rock del test.

## 16. Revisió de les etiquetes

Una revisió no aleatòria d’11 cançons conflictives de desenvolupament mostra etiquetes de rock compatibles amb fonts externes, com [*505*](https://axis.wmg.com/h/sellsheets/2-26-13_3-5-13.pdf#page=3), i casos discutibles, com [*A Que No Me Dejas*](https://music.apple.com/us/album/a-que-no-me-dejas-feat-alejandro-fern%C3%A1ndez-single/1444889608). Les etiquetes poden contribuir als errors, però aquesta mostra no permet quantificar-ne l’efecte ni explicar tots els errors.
