# Classificació del gènere de cançons de Spotify

## 1. Objectiu

L’objectiu és predir el gènere d’una cançó a partir de les seves característiques musicals. És un problema de classificació supervisada: cada observació té una etiqueta coneguda, `track_genre`, i volem que un model aprengui a predir-la per a cançons que no ha vist durant l’entrenament.

## 2. Dades

La font és el [Spotify Tracks Dataset de Kaggle](https://www.kaggle.com/datasets/maharshipandya/-spotify-tracks-dataset). Conté 114.000 registres i 114 gèneres, cadascun amb 1.000 files. Com que tots els gèneres empaten en nombre de registres, n’hem seleccionat sis de coneguts i variats: **classical, hip-hop, jazz, metal, pop i rock**. La mostra inicial conté 6.000 files.

Utilitzem 13 variables relacionades amb l’àudio: durada, ballabilitat, energia, tonalitat, sonoritat, mode, presència de veu, acústica, instrumentalitat, presència de públic, valència, tempo i compàs.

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

La regla és conservadora: dues versions poden compartir artista i títol, i dues cançons diferents podrien tenir els mateixos valors d’àudio. Per tant, podem haver agrupat observacions diferents. A més, que una cançó tingui diversos gèneres no vol dir que les etiquetes siguin errònies.

## 4. Separació i exploració

Hem reservat el 20% de la mostra per al test final i hem deixat el 80% per al desenvolupament: inicialment, 3.052 i 763 cançons, respectivament. Després hem retirat una cançó sospitosa de desenvolupament, que queda amb **3.051**. El test no s’ha modificat. La separació inicial és estratificada segons el gènere. L’exploració i la baseline següents utilitzen només desenvolupament. Com que conservem una sola fila per grup abans de separar, cap grup pot aparèixer als dos conjunts. 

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

| Tipus i funció         | Columnes                                          | Decisió                                                                                                                             |
| ---------------------- | ------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------- |
| Identificador exportat | `Unnamed: 0`                                      | No entra al model: és un índex del fitxer.                                                                                          |
| Identitat i text       | `track_id`, `artists`, `album_name`, `track_name` | No entren al model; ajuden a identificar duplicats i a interpretar errors.                                                          |
| Grup calculat          | `grup`                                            | Serveix per controlar duplicats; no és una característica musical.                                                                  |
| Metadades              | `popularity`, `explicit`                          | Fora de les entrades actuals perquè la pregunta se centra en característiques d’àudio. Això no demostra que no siguin predictives.  |
| Àudio                  | Les 13 variables indicades a l’apartat 2          | Es mantenen com a candidates. `key` és nominal, `mode` és binari i `time_signature` és discret; la resta inclou mesures numèriques. |
| Objectiu               | `track_genre`                                     | És el gènere que volem predir, no una entrada.                                                                                      |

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

### Medianes per gènere

El mapa compara les medianes de deu característiques musicals. Cada columna té la seva pròpia escala de color: el valor més clar correspon a la mediana més baixa entre gèneres i el més fosc, a la més alta. Això permet comparar gèneres dins d’una mateixa variable, però no la magnitud de les diferències entre variables.

La mediana d’energia és **0,144 en classical** i **0,884 en metal**. En ballabilitat, hip-hop té la mediana més alta (**0,735**), seguida de pop (**0,638**). Les medianes no mostren tota la variabilitat de cada gènere.

![Medianes de les característiques per gènere](figures/13_medianes_genere.png)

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

## 6. Baseline

Hem utilitzat `DummyClassifier(strategy="most_frequent")`, que prediu sempre la classe més freqüent de l’entrenament de cada fold, sense tenir en compte les característiques musicals. Serveix com a referència mínima: un model útil hauria de millorar-la i, alhora, distingir les classes.

Hem aplicat validació creuada estratificada de cinc folds sobre desenvolupament. El resultat és:

| Mètrica  | Mitjana | Desviació estàndard entre folds |
| -------- | -------:| -------------------------------:|
| Accuracy | 0,2078  | 0,0006                          |
| F1 macro | 0,0573  | 0,0001                          |

L’accuracy indica la proporció de cançons classificades correctament. L’F1 macro fa la mitjana de l’F1 dels sis gèneres i els dona el mateix pes. El valor baix reflecteix que la baseline només prediu una classe i no és capaç de reconèixer les altres. El test encara no s’ha utilitzat per avaluar cap model.

![Matriu de confusió de la baseline](figures/04_baseline.png)
