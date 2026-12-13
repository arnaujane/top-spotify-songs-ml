# Classificació del gènere de cançons de Spotify

**Podem predir l’etiqueta de gènere d’una cançó a partir de les seves característiques musicals i de la metadada `explicit`?** El projecte compara models de classificació supervisada per predir `track_genre` per a sis gèneres (`classical`, `hip-hop`, `jazz`, `metal`, `pop` i `rock`).

## Dades

El [Spotify Tracks Dataset de Kaggle](https://www.kaggle.com/datasets/maharshipandya/-spotify-tracks-dataset) conté 114.000 registres de 114 gèneres. El CSV original és a [`data/dataset.csv`](data/dataset.csv). Si et falta, descarrega’l de Kaggle i desa’l en aquesta ubicació.

Partim de 6.000 registres dels sis gèneres i agrupem les cançons repetides. Conservem una sola fila dels grups amb una única etiqueta dins dels sis gèneres i excloem els grups amb etiquetes diferents. Després de la partició i la neteja queden **3.035 cançons de desenvolupament i 759 de test**.

## Mètode i resultats

Comparem els models amb validació creuada estratificada de cinc folds i llavor `42`. L’F1 macro dona el mateix pes a cada gènere. La referència que prediu sempre la classe majoritària de cada fold obté **0,0576 d’F1 macro**.

El model final és una **MLP amb `explicit`**, amb l’F1 macro mitjà més alt en validació creuada (**0,6186**). La taula resumeix l’[avaluació descriptiva de la MLP](informe.md#15-avaluació-de-la-mlp-al-test) sobre les 759 cançons de test.

| Mètrica | Resultat |
| --- | ---: |
| F1 macro | 0,6314 |
| Accuracy | 0,6588 |
| Precisió de rock | 0,3925 |
| Recall de rock | 0,4158 |

Detecta **42 de les 101 cançons etiquetades com a rock**. Els resultats descriuen la mostra filtrada, i una cançó de test pot compartir artista amb cançons d’entrenament. L’[informe](informe.md) recull la comparació de models, les figures, l’anàlisi d’errors i els casos d’ús.

## Execució

Des de l’arrel del repositori, crea un entorn virtual amb **Python 3.14**. L’execució s’ha verificat amb Python 3.14.5.

**Windows (PowerShell)**

```powershell
py -3.14 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe -m jupyterlab notebooks/projecte.ipynb
```

**macOS i Linux**

```bash
python3.14 -m venv .venv
.venv/bin/python -m pip install -r requirements.txt
.venv/bin/python -m jupyterlab notebooks/projecte.ipynb
```

A JupyterLab, obre el [notebook del projecte](notebooks/projecte.ipynb) i tria **Run → Run All Cells**. L’execució reprodueix l’exploració i les avaluacions i desa les figures a [`figures/`](figures/). Les cerques d’hiperparàmetres poden trigar uns minuts.

## Declaració d’ús d’IA

S’ha utilitzat Codex d’OpenAI principalment per generar codi del notebook. També s’ha fet servir puntualment per ajudar a redactar l’informe i per revisar el resultat final del projecte.
