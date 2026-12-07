# Cas Kaggle · Costos mèdics

El projecte estima el cost mèdic facturat (`charges`) a partir de dades com l'edat, l'IMC i el tabaquisme. El repositori inclou el CSV original de [Medical Cost Personal Datasets](https://www.kaggle.com/datasets/mirichoi0218/insurance).

Al [notebook](insurance_apc.ipynb) hi ha els gràfics, la comparació dels quatre models i el test final. Random Forest va obtenir el menor MAE en validació. Al test, el seu error absolut mitjà va ser d'uns 2.624 $.

## Com executar-lo

Amb Python 3.12, executa des de la carpeta del projecte:

```sh
python -m pip install -r requirements.txt
python -m jupyter notebook insurance_apc.ipynb
```

A Colab, obre el notebook, puja `insurance.csv` i executa totes les cel·les en ordre.
