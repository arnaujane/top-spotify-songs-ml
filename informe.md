# Classificació del gènere de cançons de Spotify

## 1. Objectiu

Volem predir l’etiqueta de gènere (`track_genre`) de cançons noves, que poden ser d’artistes coneguts, a partir de les característiques musicals i la metadada `explicit`. És una tasca de classificació supervisada entre sis gèneres.

## 2. Dades

La font és el [Spotify Tracks Dataset de Kaggle](https://www.kaggle.com/datasets/maharshipandya/-spotify-tracks-dataset). Conté 114.000 registres i 114 gèneres, cadascun amb 1.000 files. Com que tots els gèneres empaten en nombre de registres, n’hem seleccionat sis de coneguts i variats: **classical, hip-hop, jazz, metal, pop i rock**. La mostra inicial conté 6.000 files.

Analitzem 13 variables relacionades amb l’àudio: durada, ballabilitat, energia, tonalitat, sonoritat, mode, presència de parla, acústica, instrumentalitat, presència de públic, valència, tempo i compàs.

Com a particularitat, la sonoritat (`loudness`) està expressada en decibels, una escala logarítmica.

## 3. Registres repetits i etiquetes ambigües

Agrupem les files que comparteixen identificador, la parella artista–títol normalitzada o les 13 característiques d’àudio exactes. També agrupem les que coincideixen en el primer artista acreditat, el títol sense sufixos `(From …)` o `(feat. …)` i la durada exacta en mil·lisegons. Les coincidències són transitives. Aquest quart criteri redueix el nombre de grups en 20.

Hem exclòs tots els grups que contenen més d’una etiqueta entre els sis gèneres, perquè en aquest treball cada cançó ha de tenir una sola classe. Dels altres grups conservem la primera fila de cada grup. Això dona el resultat següent:

| Etapa                                        | Files |
| -------------------------------------------- | -----:|
| Selecció inicial                             | 6.000 |
| Files de grups amb més d’un gènere, excloses | 488   |
| Files addicionals repetides, retirades       | 1.717 |
| Mostra després de retirar duplicats          | 3.795 |

La regla és conservadora: dues versions poden compartir artista i títol, i dues cançons diferents podrien tenir els mateixos valors d’àudio. Per tant, podem haver agrupat observacions diferents. A més, que una cançó tingui diversos gèneres no vol dir que les etiquetes siguin errònies. Els resultats descriuen les cançons que tenen un únic gènere segons aquesta regla; els grups amb diversos gèneres queden fora de l’avaluació.

## 4. Separació i exploració

Hem reservat 759 cançons per al test (20 %) i 3.036 per al desenvolupament (80 %). Després de retirar una observació sospitosa de desenvolupament, hi queden **3.035 cançons**. Tant la partició inicial com els cinc folds de validació creuada mantenen les proporcions dels gèneres. Hem comprovat que cap grup de duplicats quedi repartit entre desenvolupament i test ni entre entrenament i validació. Fem l’exploració de les característiques i la comparació dels models amb les dades de desenvolupament.

Després de la neteja, les classes deixen d’estar perfectament equilibrades:

| Gènere    | Cançons de desenvolupament |
| --------- | --------------------------:|
| classical | 634                        |
| hip-hop | 497 |
| jazz | 373 |
| metal     | 610                        |
| pop | 515 |
| rock | 406 |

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

### Contingut explícit per gènere

![Percentatge de cançons amb contingut explícit per gènere](figures/31_explicit_genere.png)

A desenvolupament, el 28,6 % de les cançons de hip-hop i el 15,2 % de les de metal tenen `explicit=True`, davant del 5,2 % de rock i cap de classical. Aquestes diferències ens porten a provar si la metadada ajuda a distingir els gèneres.

### Rangs i zeros

Les set variables acotades entre 0 i 1 (`danceability`, `energy`, `speechiness`, `acousticness`, `instrumentalness`, `liveness` i `valence`) no tenen valors fora d’aquest interval a desenvolupament. Els zeros no signifiquen el mateix a totes les columnes: `key=0` és una tonalitat codificada, `mode=0` és un mode i `instrumentalness=0` pot ser una mesura vàlida. No els hem substituït de manera general.

Una observació, **Hello, Dolly!**, atribuïda a Louis Armstrong i etiquetada com a jazz, presenta simultàniament `tempo=0`, `time_signature=0`, `danceability=0`, `speechiness=0` i `valence=0`. Hem retirat aquesta única observació de desenvolupament perquè la combinació dels cinc zeros fa sospitar que les mesures no són fiables. El fitxer no documenta la causa dels zeros, de manera que no afirmem saber quines mesures són errònies.

### Durades i altres valors extrems

A desenvolupament hi ha **2 cançons de menys de 30 segons i 38 de més de 10 minuts**. El gràfic usa escala logarítmica per mostrar la durada sense haver de descartar-ne les cues. Entre els casos breus hi ha moviments de música clàssica i entre els llargs hi ha enregistraments extensos. Els títols són compatibles amb aquestes durades, però no els hem verificat amb una font externa. No eliminem files únicament perquè superin un llindar arbitrari.

![Durada i tempo per gènere](figures/06_durada_tempo.png)

El notebook inclou sis gràfics addicionals per comparar ballabilitat, presència de parla, valència, sonoritat, presència de públic i durada entre els gèneres. Les distribucions se solapen: serveixen per explorar possibles senyals.

![Altres atributs per gènere](figures/07_variables_per_genere.png)

### Solapament entre gèneres

Hem comparat les distribucions de pop i hip-hop, i de rock i metal, en energia, ballabilitat i acústica. En cada gràfic les barres representen la proporció de cançons de cada gènere, per poder comparar classes de mides diferents.

![Distribucions de pop i hip-hop, i de rock i metal](figures/14_solapament_generes.png)

Pop i hip-hop se solapen en les tres característiques, tot i que hip-hop té una mediana de ballabilitat més alta. Metal concentra més cançons amb energia alta que rock. Dividint cada variable en 20 intervals i sumant la proporció compartida en cadascun, el solapament d’energia és **0,769 per a pop i hip-hop** i **0,609 per a rock i metal**. Aquest valor depèn dels intervals utilitzats i descriu una variable cada vegada.

### Rangs i escales de les variables

A desenvolupament, la durada va de **17.453 a 2.544.561 ms**, mentre que la ballabilitat va de **0,071 a 0,964** i el tempo de **35,928 a 214,016 BPM**. Les variables tenen unitats i escales diferents: sense un preprocessament adequat, la durada podria dominar les distàncies en models com KNN. Els codis de `key` no representen una escala contínua de distàncies musicals.

![Rangs i medianes de les característiques](figures/08_rangs_escales.png)

### Distribucions de les característiques

Els histogrames mostren que `speechiness`, `instrumentalness` i `liveness` acumulen molts valors a la part baixa i tenen cues cap a valors més alts. La durada també té una cua llarga. Això pot ser rellevant per escollir un escalat o una transformació.

![Distribucions dels atributs numèrics](figures/09_distribucions.png)

### Valors extrems segons IQR

La regla descriptiva de l’interval interquartílic (IQR) marca valors per sota de Q1 − 1,5 × IQR o per sobre de Q3 + 1,5 × IQR. Assenyala **170 valors de durada** i **682 valors d’instrumentalness**. En una variable acumulada prop de zero, aquest criteri pot marcar moltes observacions perfectament vàlides; a més, la mateixa cançó pot estar marcada en diverses variables. Per això no eliminem cap fila amb aquesta regla. El notebook mostra els límits i exemples de valors mínims i màxims per variable.

![Valors marcats amb la regla IQR](figures/10_extrems_iqr.png)

### Efecte de la deduplicació i dels gèneres ambigus

Aquesta anàlisi descriu les **6.000 files inicials abans de la partició**, ja que és quan es va fer el filtratge. Dels 1.000 registres inicials per gènere, després de treure els grups ambigus i els duplicats en quedaven 793 de classical i 468 de jazz. La neteja modifica, per tant, la composició de la mostra. Aquest recompte és anterior a la retirada posterior de la cançó amb cinc zeros.

![Efecte del filtratge i grups ambigus](figures/11_duplicats_ambiguitat.png)

El mapa mostra **101 grups** amb etiquetes hip-hop i pop i **56 grups** amb etiquetes metal i rock. Un grup amb més de dos gèneres pot contribuir a diverses parelles. No és una prova que les etiquetes siguin errònies: podria tractar-se de solapament legítim o de versions diferents agrupades per la nostra regla.

### Concentració d’artistes

En desenvolupament hi ha **1.970 noms d’artista normalitzats**. Les deu entrades més freqüents apareixen, almenys una vegada, en **467 de 3.035 cançons (15,4%)**. Mozart apareix acreditat en 207 cançons; en música clàssica aquest crèdit pot correspondre al compositor, no necessàriament a l’intèrpret.

![Concentració i diversitat d’artistes](figures/12_artistes.png)

Hem separat els noms amb `;`, eliminat espais i ignorat majúscules. Una col·laboració compta per a cadascun dels artistes, però només una vegada en el percentatge de cançons amb almenys un dels deu més freqüents. No hem fusionat possibles àlies. La diversitat per gènere depèn també de la mida de cada classe i de com es consignen els crèdits.

## 6. Comparació de models

Comparem els models amb els mateixos cinc folds estratificats. Triem l’**F1 macro** perquè combina precisió i recall per a cada gènere i dona el mateix pes als sis. Així compten tant les assignacions incorrectes com les cançons que el model deixa de detectar. L’accuracy resumeix els encerts totals i pot amagar errors en els gèneres menys freqüents.

- **Regressió logística.** Combina linealment les variables i ens permet comprovar fins on arriben les fronteres lineals entre gèneres.
- **KNN.** Prediu per vot de les cançons més properes. Comparem les distàncies Manhattan i euclidiana per veure quina identifica millor veïns del mateix gènere.
- **SVM.** Busca una frontera amb marge ampli. Comparem el kernel lineal amb l’RBF per comprovar si una frontera corba separa millor els gèneres que se solapen.
- **Arbre de decisió.** Encadena llindars sobre les variables per captar regles com ara si l’energia ajuda a distingir gèneres segons el nivell d’acousticness.

Prescindim de `key` perquè afegir-la no millora l’F1 macro dels quatre models en les proves següents. Escalem les altres variables per a la logística, KNN i SVM. L’arbre només utilitza l’ordre dels valors. Ajustem el preprocessament dins de cada fold amb les dades d’entrenament.

### Baseline

Com a referència utilitzem un classificador que prediu sempre la classe més freqüent de l'entrenament de cada fold, sense mirar les característiques. Amb els mateixos cinc folds de desenvolupament obté un **F1 macro de 0,0576** i una **accuracy de 0,2089**. Com que només prediu una classe a cada fold, no identifica les altres; els models de la comparació superen aquesta referència.

### Configuracions inicials

| Model               | F1 macro | Desviació entre folds | Accuracy |
| ------------------- | --------:| ---------------------:| --------:|
| Regressió logística | 0,6004 | 0,0200 | 0,6386 |
| KNN | 0,5297 | 0,0247 | 0,5740 |
| SVM | 0,5967 | 0,0316 | 0,6382 |
| Arbre de decisió | 0,5006 | 0,0148 | 0,5278 |

### Encerts per gènere

El gràfic mostra el percentatge de cançons de cada gènere correctament classificades pels models inicials. Les prediccions provenen de validació creuada sobre desenvolupament.

![Encerts per gènere i model](figures/16_encerts_per_genere.png)

La SVM inicial encerta el 63,8 % de les cançons, però només el 26,1 % de les de rock. El rock té el recall més baix en els quatre models inicials.

### Cerca d’hiperparàmetres

Hem provat diverses configuracions amb els mateixos folds i hem triat la que obté més F1 macro mitjà.

| Model               | F1 macro | Desviació entre folds | Accuracy |
| ------------------- | --------:| ---------------------:| --------:|
| Regressió logística | 0,6017 | 0,0198 | 0,6392 |
| KNN | 0,5777 | 0,0161 | 0,6142 |
| SVM | 0,6049 | 0,0219 | 0,6438 |
| Arbre de decisió | 0,5484 | 0,0124 | 0,5835 |

| Model               | Millors paràmetres                          |
| ------------------- | ------------------------------------------- |
| Regressió logística | `C=10`                                       |
| KNN                 | `n_neighbors=21`, `p=1`, `weights=distance` |
| SVM                 | `kernel=rbf`, `C=10`, `gamma=0.01`          |
| Arbre de decisió    | `max_depth=12`, `min_samples_leaf=15`     |

![Comparació dels quatre models](figures/04_models_cv.png)

La SVM obté l’F1 macro més alt de les configuracions provades, seguida de la regressió logística. Les puntuacions corresponen a la validació utilitzada per triar els hiperparàmetres.

### Preprocessament i variables

Hem comparat l’escalat actual amb `RobustScaler`, i hem provat d’afegir `key` o de retirar `loudness` per separat. Hem mantingut els hiperparàmetres seleccionats en la cerca anterior i els mateixos cinc folds.

| Model               | Actual | RobustScaler | Amb `key` | Sense `loudness` |
| ------------------- | ------:| ------------:| ---------:| ----------------:|
| Regressió logística | 0,6017 | 0,6014 | 0,5920 | 0,5879 |
| KNN | 0,5777 | 0,5594 | 0,5592 | 0,5623 |
| SVM | 0,6049 | 0,6033 | 0,6019 | 0,5949 |
| Arbre de decisió | 0,5484 | — | 0,5484 | 0,5468 |

![Comparació del preprocessament i les variables](figures/17_preprocessament_variables.png)

`RobustScaler` dona un resultat inferior a l’escalat actual en els tres models on s’ha provat. Treure `loudness` redueix l’F1 macro de la regressió logística, KNN i SVM; en l’arbre la diferència és petita. Els hiperparàmetres s’han seleccionat amb aquests mateixos folds, de manera que les puntuacions no són una avaluació independent.

## 7. Errors en les cançons de rock

Hem analitzat les 406 cançons de rock de desenvolupament amb prediccions de validació creuada dels quatre models ajustats. Els hiperparàmetres s’han triat amb els mateixos folds, de manera que aquesta anàlisi no és una avaluació independent del procés de selecció.

![Prediccions de les cançons de rock](figures/18_errors_rock.png)

De les 406 cançons de rock, la SVM en classifica **116 com a rock**, **137 com a metal** i **85 com a pop**. En els quatre models, les confusions principals són amb metal i pop.

![Coincidència d’errors dels models](figures/19_coincidencia_errors_rock.png)

Els quatre models fallen en **200 cançons de rock** i encerten tots quatre en **40**. Tots prediuen *505* d’Arctic Monkeys com a metal i *A Que No Me Dejas* d’Alejandro Sanz i Alejandro Fernández com a pop.

![Característiques de les cançons de rock segons la predicció de la SVM](figures/20_caracteristiques_errors_rock.png)

Les cançons de rock que la SVM classifica com a metal tenen medianes d’energia i d’acousticness de **0,829** i **0,013**. Les que classifica com a pop tenen medianes de **0,533** i **0,455**, respectivament.

## 8. Ponderació de la classe rock

Com que el rock té el recall més baix, provem pesos d’1 a 1,5 en passos de 0,1. Augmentar el pes penalitza més els errors sobre cançons de rock durant l’entrenament. Seguim triant la SVM per l’F1 macro sense ponderar.

| Pes de rock | F1 macro | Recall rock | Precisió rock | Falses prediccions de rock |
| -----------:| --------:| -----------:| --------------:| --------------------------:|
| 1 | 0,6049 | 0,2859 | 0,4473 | 142 |
| 1,1 | 0,6053 | 0,3130 | 0,4190 | 173 |
| 1,2 | 0,6099 | 0,3549 | 0,4182 | 198 |
| 1,3 | 0,6091 | 0,3820 | 0,3973 | 232 |
| 1,4 | 0,6065 | 0,4067 | 0,3828 | 261 |
| 1,5 | 0,6036 | 0,4141 | 0,3628 | 290 |

![Efecte del pes de rock en les mètriques i els gèneres](figures/21_pes_rock.png)

El pes **1,2** obté el millor F1 macro (0,6099). El recall de rock puja de 0,2859 a 0,3549 i la precisió baixa de 0,4473 a 0,4182. Els falsos positius passen de 142 a 198.

Hem triat el pes **1,2** per a `rock` com a configuració candidata de la SVM.

## 9. Duplicats, ajust conjunt i transformacions

Hem comparat les proves amb cinc folds de desenvolupament i una població comuna de validació de **2.938 cançons**. Hi ha 97 grups amb el mateix artista i títol però amb característiques diferents. Per a la medoide hem comparat les files de cada grup amb escales fixes i n’hem conservat una de real.

| Duplicats    | F1 macro | Recall rock | Precisió rock |
| ------------ | --------:| -----------:| --------------:|
| Primera fila | 0,6105 | 0,3575 | 0,4169 |
| Medoide | 0,6107 | 0,3523 | 0,4136 |
| Descartar | 0,6089 | 0,3524 | 0,4128 |

La cerca conjunta ha provat 12 combinacions de `C`, `gamma` i pes de rock. La millor manté `C=10`, `gamma=0.01` i pes **1,2**. També hem provat `log1p` sobre la durada, la instrumentalitat i totes dues: la transformació conjunta obté l’F1 macro més alt de les quatre opcions, **0,6135**.

![Comparació de les proves](figures/22_comparacio_proves.png)

L’ajust conjunt coincideix amb la SVM de partida i es representa una sola vegada. La combinació amb la medoide obté un F1 macro de **0,6130**. Mantenim la primera fila, que amb les dues transformacions arriba a **0,6135** sobre les mateixes 2.938 cançons.

## 10. Random Forest

El Random Forest combina les prediccions de 120 arbres entrenats amb mostres diferents per reduir la variabilitat d’un sol arbre. Comparem vuit combinacions de profunditat, mida mínima de fulla i pes de rock amb els mateixos folds que la SVM.

| Model         | F1 macro | Desviació entre folds | Recall rock | Precisió rock |
| ------------- | --------:| ---------------------:| -----------:| --------------:|
| SVM, pes 1,2 | 0,6099 | 0,0227 | 0,3549 | 0,4182 |
| Random Forest | 0,6140 | 0,0108 | 0,3351 | 0,4220 |

La millor configuració del Random Forest utilitza 120 arbres, `max_depth=None`, `min_samples_leaf=6` i pes 1,2 per a rock. La diferència d’F1 macro entre els dos models és petita; la SVM detecta una proporció més alta de cançons de rock.

![Encerts per gènere de la SVM i el Random Forest](figures/23_random_forest.png)

De les **200 cançons de rock** que fallaven els quatre models anteriors, el Random Forest n’encerta **10**. Continua classificant *505* d’Arctic Monkeys com a metal i *Army Dreamers* de Kate Bush com a jazz. Les prediccions són de validació creuada sobre desenvolupament.

## 11. Gradient boosting

El gradient boosting afegeix arbres successivament per corregir els errors del conjunt anterior. Comprovem si així supera el Random Forest. Avaluem vuit configuracions amb `explicit` i les mateixes vuit sense aquesta variable.

| Variables        | F1 macro | Desviació entre folds | Recall rock | Precisió rock |
| ---------------- | --------:| ---------------------:| -----------:| --------------:|
| Sense explicit | 0,6149 | 0,0107 | 0,3203 | 0,4047 |
| Amb explicit | 0,6152 | 0,0047 | 0,3179 | 0,3781 |

![Gradient boosting amb i sense explicit](figures/25_gradient_boosting.png)

Ambdues configuracions utilitzen 100 iteracions i `learning_rate=0.05`. Sense `explicit`, la cerca selecciona `max_leaf_nodes=15` i pesos uniformes. Amb `explicit`, selecciona `max_leaf_nodes=31` i pes 1,2 per a rock.

## 12. Escalat d’`explicit` i ajust dels models

Hem tornat a ajustar els models amb `explicit` com a variable binària. Per a la regressió logística, KNN i SVM hem comparat el valor 0/1 amb `StandardScaler`; per als arbres hem mantingut 0/1.

| Model               | Tractament d’`explicit` | F1 macro | Recall rock | Precisió rock |
| ------------------- | ----------------------- | --------:| -----------:| --------------:|
| Regressió logística | 0/1 | 0,6036 | 0,3254 | 0,4075 |
| KNN | StandardScaler | 0,5780 | 0,2512 | 0,3746 |
| SVM ponderada | StandardScaler | 0,6107 | 0,3549 | 0,4293 |
| Arbre de decisió | 0/1 | 0,5499 | 0,2859 | 0,3449 |
| Random Forest | 0/1 | 0,6174 | 0,3055 | 0,4040 |
| Gradient boosting | 0/1 | 0,6152 | 0,3179 | 0,3781 |

![Comparació dels models amb explicit ajustada](figures/26_explicit_ajustada.png)

Amb `explicit`, el Random Forest obté un F1 macro de **0,6174** i un recall de rock de **0,3055**. Sense `explicit`, obté 0,6140 i 0,3351, respectivament.

## 13. Xarxa neuronal

Provem si una xarxa neuronal (MLP) pot distingir gèneres aprenent combinacions no lineals de les 12 variables d’àudio i `explicit`. Les dues capes ocultes de 64 i 32 neurones permeten combinar i després resumir aquests senyals. La regularització L2 (`alpha=1`) limita la magnitud dels pesos.

Escalem `explicit` com la resta d’entrades i mantenim el pes 1,2 per a rock que havia funcionat millor amb la SVM. Avaluem una única configuració de la MLP, de manera que desconeixem si altres valors donarien un resultat millor.

| Model                        | F1 macro | Desviació entre folds | Recall rock | Precisió rock |
| ---------------------------- | --------:| ---------------------:| -----------:| --------------:|
| Random Forest | 0,6174 | 0,0083 | 0,3055 | 0,4040 |
| MLP | 0,6186 | 0,0169 | 0,3696 | 0,4146 |

![Comparació de la xarxa neuronal i el Random Forest](figures/27_mlp.png)

L’F1 macro mitjà de la MLP passa de **0,6614 en entrenament** a **0,6186 en validació**. La diferència de 0,0428 suggereix un cert sobreajustament.

## 14. Comparació final dels candidats

Mostrem la millor configuració de cada família segons l’F1 macro mitjà dels cinc folds sobre les 3.035 cançons. La SVM amb `log1p` s’ha tornat a avaluar sobre aquesta mateixa mostra.

| Model                              | F1 macro | Desviació F1 | Recall rock | Precisió rock |
| ---------------------------------- | --------:| ------------:| -----------:| --------------:|
| MLP + explicit | 0,6186 | 0,0169 | 0,3696 | 0,4146 |
| Random Forest + explicit | 0,6174 | 0,0083 | 0,3055 | 0,4040 |
| Gradient boosting + explicit | 0,6152 | 0,0047 | 0,3179 | 0,3781 |
| SVM amb log1p | 0,6126 | 0,0201 | 0,3500 | 0,4152 |
| Regressió logística + explicit | 0,6036 | 0,0205 | 0,3254 | 0,4075 |
| KNN + explicit | 0,5780 | 0,0148 | 0,2512 | 0,3746 |
| Arbre de decisió + explicit | 0,5499 | 0,0104 | 0,2859 | 0,3449 |

Triem la **MLP amb `explicit`** perquè obté l’F1 macro mitjà més alt en validació creuada (0,6186).

![F1 macro dels quinze candidats per fold i mitjana](figures/29_f1_folds.png)

La MLP supera el Random Forest amb `explicit` en tres dels cinc folds. La diferència mitjana és de 0,0012 i la desviació entre folds és més gran en la MLP (0,0169 davant de 0,0083). L’avantatge pot variar amb la partició.

## 15. Avaluació de la MLP al test

Hem entrenat la MLP amb les 3.035 cançons de desenvolupament i pes 1,2 per a rock. La matriu i les mètriques descriuen les prediccions sobre les 759 cançons de test.

![Matriu de confusió, suport, precisió, recall i F1 per gènere al test](figures/28_matriu_confusio_test.png)

| Mètrica        | Test   |
| -------------- | ------:|
| F1 macro | 0,6314 |
| Accuracy | 0,6588 |
| Recall rock | 0,4158 |
| Precisió rock | 0,3925 |

El suport és el nombre de cançons reals de cada gènere. L’F1 va de 0,398 en pop a 0,910 en classical. La MLP encerta **42 de les 101** cançons de rock i en confon 26 amb metal.

### Exemples d’errors de rock al test

Hi ha **65 falsos positius** i **59 falsos negatius** de rock. Aquests dos exemples provenen de les mateixes prediccions que la matriu de confusió.

| Tipus d’error respecte a rock | Cançó | Artista | Etiqueta del dataset | Predicció |
| --- | --- | --- | --- | --- |
| Fals positiu | *In the Shadows* | The Rasmus | metal | rock |
| Fals negatiu | *Postcards* | James Blunt | rock | pop |

## 16. Revisió de les etiquetes

Hem contrastat amb fonts externes algunes cançons de desenvolupament etiquetades com a rock. Hi ha errors en què l’etiqueta és compatible amb les fonts: [*505* d’Arctic Monkeys](https://axis.wmg.com/h/sellsheets/2-26-13_3-5-13.pdf#page=3) pertany a un àlbum classificat com a rock. Els quatre models ajustats la classifiquen com a metal.

També hi ha etiquetes discutibles: [*A Que No Me Dejas* d’Alejandro Sanz i Alejandro Fernández](https://music.apple.com/us/album/a-que-no-me-dejas-feat-alejandro-fern%C3%A1ndez-single/1444889608) apareix com a pop llatí, tot i que [una altra font](https://musicbase.net/a-que-no-me-dejas) també inclou pop rock; [*A Thousand Years, Pt. 2* de Christina Perri i Steve Kazee](https://geerdes.media/apps/midifile/en/a-thousand-years-part-2-christina-perri-steve-kazee-36797.00.html) es classifica com a pop. La pertinença a més d’un gènere pot fer que una predicció diferent de l’etiqueta única sigui raonable.

La revisió suggereix que les etiquetes poden contribuir als errors, però no els expliquen tots: també fallen cançons amb una etiqueta de rock recolzada per les fonts. Les mostres revisades són petites i no permeten quantificar l’efecte global de les etiquetes ni descartar que sigui important.

## 17. Interpretació del resultat

La matriu de l’apartat 15 mostra diferències entre gèneres. El model encerta **146 de 159** cançons de classical, **42 de 101** de rock i **50 de 129** de pop.

El model classifica **26** cançons de rock com a metal i **17** com a pop. També confon **32** cançons de pop amb hip-hop i **31** de hip-hop amb pop.

### Solapament entre gèneres

Les característiques no separen els gèneres de manera neta. En desenvolupament, les medianes d’energia són **0,884** per a metal, **0,702** per a rock i **0,612** per a pop. La mediana d’acousticness és **0,003**, **0,107** i **0,329**, respectivament. Són valors centrals: dins de cada gènere hi ha cançons amb característiques diferents i les distribucions se solapen.

La SVM ajustada sense ponderar confon 137 cançons de rock amb metal i 85 amb pop. Com mostra l’apartat 7, les primeres tendeixen a tenir més energia i menys acousticness.

La taula mostra exemples concrets de desenvolupament. Tots estan etiquetats com a rock i la SVM ajustada sense ponderar els classifica en un altre gènere:

| Cançó                                                      | Energia | Acousticness | Predicció de la SVM |
| ---------------------------------------------------------- | -------:| ------------:| ------------------- |
| *505* — Arctic Monkeys                                     | 0,866   | 0,00287      | Metal               |
| *Adam’s Song* — blink-182 | 0,775 | 0,03400 | Metal |
| *A Great Big Sled* — The Killers i Toni Halliday           | 0,872   | 0,00223      | Metal               |
| *Aaoge Tum Kabhi* — The Local Train                        | 0,863   | 0,01520      | Metal               |
| *Afraid* — The Neighbourhood                               | 0,701   | 0,00892      | Metal               |
| *A Que No Me Dejas* — Alejandro Sanz i Alejandro Fernández | 0,665   | 0,42400      | Pop                 |
| *Angels From The Realms of Glory* — Annie Lennox | 0,322 | 0,53500 | Pop |
| *A Thousand Years, Pt. 2* — Christina Perri i Steve Kazee  | 0,281   | 0,61800      | Pop                 |

En aquests exemples, les cançons predites com a metal tenen més energia i menys acousticness que les predites com a pop. La SVM utilitza més variables, de manera que la taula no permet atribuir la decisió només a aquestes dues.

### Resultats segons els artistes

Per a cada cançó de validació, comprovem si almenys un dels artistes apareix a l’entrenament del mateix fold. Agrupem les prediccions dels cinc folds i calculem les mètriques per separat.

![Resultats de la MLP segons els artistes compartits amb entrenament](figures/32_resultats_artistes.png)

La MLP encerta el **66,8 %** de les 2.560 cançons amb algun artista conegut i el **56,2 %** de les 475 amb tots els artistes desconeguts. La proporció de cada gènere també varia entre grups, de manera que no podem atribuir tota la diferència als artistes.

### Confiança de les prediccions

En validació creuada sobre desenvolupament, agrupem les prediccions de la MLP segons la probabilitat més alta assignada a un gènere.

| Probabilitat màxima | Cançons | Encerts |
| --- | ---: | ---: |
| Menys de 0,40 | 395 | 34,2 % |
| De 0,40 a menys de 0,50 | 640 | 47,3 % |
| De 0,50 a menys de 0,60 | 506 | 56,3 % |
| De 0,60 a menys de 0,70 | 345 | 66,7 % |
| De 0,70 a menys de 0,80 | 292 | 77,4 % |
| De 0,80 a menys de 0,90 | 308 | 87,0 % |
| 0,90 o més | 549 | 96,5 % |

Entre les **857** prediccions amb una puntuació màxima d’almenys **0,80**, la MLP n’encerta **798**. Les puntuacions no estan calibrades.

### Precisió i recall per gènere

Amb les prediccions fora de fold, comparem cada gènere amb la resta. La línia discontínua indica la proporció de cançons del gènere a desenvolupament.

![Corbes de precisió i recall dels sis gèneres](figures/30_precisio_recall_generes.png)

La precisió mitjana (AP) supera la prevalença en els sis gèneres. La mitjana de les sis AP és **0,647**. La MLP manté una precisió alta fins i tot quan recupera bona part de les cançons de classical (AP de 0,939) i metal (0,854). En pop (0,432) i rock (0,379), recuperar més cançons comporta més falsos positius.

### Casos d’ús

En un catàleg musical, la MLP pot ajudar a **revisar possibles inconsistències en les etiquetes**. Si el gènere predit no coincideix amb l’etiqueta existent, es pot marcar la cançó per a revisió. Al test, això suposaria revisar **259 de les 759 cançons**. La decisió final correspon a la persona que gestiona el catàleg, perquè el model es pot equivocar i una cançó pot encaixar en més d’un gènere.

La MLP també pot proposar un dels sis gèneres per **etiquetar cançons noves**. A desenvolupament, les prediccions amb una puntuació màxima inferior a 0,50 representen el **34,1 % de les cançons** (1.035 de 3.035) i concentren el **56,4 % dels errors** (597 de 1.058). Caldria validar aquest llindar abans de fer-lo servir per prioritzar la revisió.

## 18. Conclusió

El procés ha mostrat que classificar el gènere musical és més complex que trobar el model amb la puntuació més alta. Abans d’entrenar-los, hem hagut de tractar les cançons repetides i els grups amb diverses etiquetes. Aquesta neteja redueix el risc d’avaluar el model amb còpies de cançons ja vistes, però també fa que el resultat descrigui una mostra filtrada i deixi fora casos en què una cançó pot pertànyer a més d’un gènere.

El model seleccionat, la **MLP amb `explicit`**, obté un F1 macro mitjà de **0,6186** en validació creuada. Els 0,0012 punts d’avantatge sobre el Random Forest no demostren una superioritat estable. Al test obté un **F1 macro de 0,6314** i una **accuracy de 0,6588**. El recall de rock (41,6 %) continua sent una limitació.

Al test, **pop i rock** representen el 30,3 % de les cançons i concentren el 53,3 % dels errors. Moltes cançons de rock es classifiquen com a metal o pop, i també hi ha confusions entre pop i hip-hop. Diversos models fallen en algunes de les mateixes cançons. Això suggereix que el problema no depèn només del model escollit: les característiques se solapen. Una classificació multietiqueta permetria assignar més d’un gènere a una mateixa cançó. Algunes etiquetes també són discutibles, però la revisió feta no permet quantificar-ne l’efecte ni descartar que el model es pugui millorar.

Com a prova exploratòria sobre desenvolupament, hem avaluat amb validació creuada el Random Forest només amb **classical, hip-hop, jazz i metal**. Obté un **F1 macro de 0,8436** i una **accuracy de 0,8600**. La tasca té menys classes i utilitza la neteja inicial dels sis gèneres; per tant, no és directament comparable amb el problema de sis gèneres ni permet atribuir la diferència a una única causa.

Més cançons de rock amb etiquetes contrastades i característiques d’àudio més detallades podrien ajudar a distingir-lo de pop i metal. Al test, **658 de les 759 cançons (86,7 %)** comparteixen algun artista amb desenvolupament. Per estudiar la generalització a artistes nous caldria separar les dades per artista.
