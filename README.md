# Classificació del gènere de cançons de Spotify

Projecte d’aprenentatge automàtic per classificar cançons en sis gèneres a partir de les característiques musicals.

## Resultats principals

El model final és un Random Forest que utilitza les característiques musicals i la metadada `explicit` per predir un dels sis gèneres. Al conjunt de test obté un **F1 macro de 0,6280** i una **accuracy de 0,6606**. El rendiment varia segons el gènere: detecta el **34,3 %** de les cançons etiquetades com a rock.

## Preparació

1. El fitxer `data/dataset.csv` està inclòs al repositori. Prové del [Spotify Tracks Dataset de Kaggle](https://www.kaggle.com/datasets/maharshipandya/-spotify-tracks-dataset).
2. Crea i activa un entorn virtual de Python.
3. Instal·la les dependències amb `pip install -r requirements.txt`.
4. Obre `notebooks/projecte.ipynb` amb Jupyter i executa les cel·les en ordre.

L’explicació de les dades, les decisions de neteja, l’EDA ampliada, la comparació de models i l’avaluació final és a `informe.md`. El notebook crea les figures a `figures/`. El Random Forest seleccionat ja s’ha avaluat amb el test reservat.

