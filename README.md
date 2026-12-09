# Classificació del gènere de cançons de Spotify

Projecte d’aprenentatge automàtic per classificar cançons en sis gèneres a partir de les característiques musicals.

## Preparació

1. Descarrega el [Spotify Tracks Dataset de Kaggle](https://www.kaggle.com/datasets/maharshipandya/-spotify-tracks-dataset) i col·loca el fitxer `dataset.csv` a `data/dataset.csv`. El fitxer de dades no està inclòs al repositori.
2. Crea i activa un entorn virtual de Python.
3. Instal·la les dependències amb `pip install -r requirements.txt`.
4. Obre `notebooks/projecte.ipynb` amb Jupyter i executa les cel·les en ordre.

L’explicació de les dades, les decisions de neteja, l’EDA ampliada i la baseline és a `informe.md`. El notebook crea les figures a `figures/`. El test es reserva per a l’avaluació final; abans d’entrenar els models cal revisar el filtre actual de grups amb etiquetes ambigües.

Les alternatives que cal revisar abans de tancar el model i l’avaluació són a [decisions_pendents.md](decisions_pendents.md).
