# Analyse de l'expérience de classification de Posner & Mitchell (1967)

**Étude exploratoire des données issue du site https://welkenburg.github.io/projet-hss-p12026/**  
**Article de référence :** Posner, M. I., & Mitchell, R. F. (1967), *Chronometric Analysis of Classification*, *Psychological Review*, 74(5), 392–409.

Ce devoir reprend les trois niveaux de classification de l'article : identité physique, identité du nom et identité de règle. Il les applique au dataset issu des données collectées par le biais du site https://welkenburg.github.io/projet-hss-p12026/. Il décrit le jeu de données, analyse les temps de réaction et les erreurs, puis confronte les résultats aux valeurs publiées en 1967.

> **Nature de l'analyse :** Il s'agit d'une adaptation pédagogique et non d'une réplication stricte. Les différences de protocole et de génération des stimuli sont explicitées avant toute comparaison. Les résultats statistiques doivent être interprétés comme exploratoires.

## 1. Introduction : objectif de l'expérience

Posner et Mitchell cherchent à étudier les opérations mentales mobilisées lorsqu'une personne doit décider rapidement si deux lettres sont "identiques" ou "différentes". Leur idée centrale est de conserver une tâche de réponse très simple (deux lettres, deux réponses possibles) tout en changeant la définition du mot *identique* donnée au participant.

Trois niveaux de traitement sont distingués :

1. **Identité physique (niveau 1).** Deux caractères sont identiques uniquement s'ils ont exactement la même forme, casse comprise : `A–A` est "pareil", mais `A–a` est "différent".
2. **Identité du nom (niveau 2).** Deux lettres sont identiques lorsqu'elles portent le même nom, même si leur casse diffère : `A–a` est "pareil", tandis que `A–B` est "différent".
3. **Identité de règle (niveau 3).** Deux lettres sont identiques lorsqu'elles appartiennent à la même catégorie : deux voyelles ou deux consonnes. Une paire voyelle–consonne est "différente".

Les participants doivent répondre aussi vite que possible tout en limitant les erreurs. La variable centrale est le **temps de réaction** (*reaction time*, RT), mesuré en millisecondes. L'approche dite *soustractive* consiste à comparer les temps associés à des conditions supposées mobiliser des niveaux de traitement différents. Les différences de temps donnent une estimation du coût supplémentaire associé à une classification plus élaborée.

L'article insiste toutefois sur une précaution importante : une différence de temps entre deux conditions ne démontre pas à elle seule que les opérations mentales sont strictement sérielles. Des processus parallèles, ou une combinaison de processus sériels et parallèles, restent possibles.

## 2. Fonctionnement du site et différences de protocole

Le site reprend explicitement les trois définitions de "pareil" de l'article. Il utilise six lettres : **A, E, I** (voyelles) et **B, C, H** (consonnes), en majuscules et minuscules. Le participant répond avec les touches `F` / `J` ou les boutons à l'écran.

- chaque niveau comporte **48 essais principaux**.
- six essais d'entraînement précèdent chaque bloc, mais ils ne sont pas enregistrés dans le fichier de résultats.
- l'ordre des trois niveaux est aléatoire.
- une croix de fixation est affichée pendant 600 ms. Le temps de réaction démarre au moment où les lettres apparaissent.
- Un retour indique la justesse après chaque réponse. Il est affiché pendant 900 ms.
- le temps de réaction est mesuré dans le navigateur avec `performance.now()`.

Les proportions choisies pour chaque niveau sont les suivantes :
| Niveau | Composition d'un bloc de 48 essais | Réponse "pareil" attendue |
|---|---|---|
| 1 | 24 identités physiques (`pi`), 12 identités de nom (`ni`), 12 paires de lettres différentes (`ra`) | 24 essais |
| 2 | 12 identités physiques, 12 identités de nom, 24 paires de lettres différentes | 24 essais |
| 3 | 12 paires de voyelles, 12 paires de consonnes, 24 paires mixtes | 24 essais |

Le niveau 3 mérite une attention particulière : dans les paires de voyelles et de consonnes, le générateur peut produire une identité physique, une identité de nom ou deux lettres différentes appartenant à la même catégorie. Les proportions de ces sous-types sont tirées au hasard (20 %, 30 % et 50 % dans le générateur). Le niveau 3 du site ne reproduit donc pas exactement la composition du niveau 3 de l'Expérience IV de l'article.

## 3. Description du jeu de données

Une fois l'utilisateur ayant fini l'experience, ses données sont envoyées puis enregistrées dans un fichier google sheets grâce à l'API Google. `HSSdata.csv` correspond aux données exportées le 05/12/2026 à 12h16.

Les principales variables sont :

| Variable | Signification |
|---|---|
| `participant_id` | Identifiant pseudonyme du participant, commun à ses trois blocs |
| `age` | Âge déclaré |
| `timestamp` | Horodatage de la réponse, en UTC |
| `phase` | Phase de l'expérience (`main` pour les essais principaux) |
| `level` | Niveau d'instruction (1, 2 ou 3) |
| `trial_index` | Numéro de l'essai dans le bloc |
| `letter1`, `letter2` | Les deux caractères présentés |
| `trial_type` | `pi` : identité physique ; `ni` : identité du nom ; `ra` : lettres différentes |
| `rule_type` | `vowel_vowel`, `consonant_consonant` ou `mixed` |
| `expected`, `response` | Réponse attendue et réponse donnée (`same` / `diff`) |
| `correct` | 1 si la réponse est correcte, 0 sinon |
| `rt_ms` | Temps de réaction en millisecondes |
| `device` | User-Agent du navigateur (système / navigateur déclaré) |

Les identifiants sont remplacés ci-dessous par des codes `P01`, `P02`, ..., afin de ne pas afficher les identifiants bruts dans les tableaux du notebook.


```python
from pathlib import Path
import numpy as np
import pandas as pd
import matplotlib.pyplot as plt
from scipy import stats
from IPython.display import display

pd.set_option("display.max_columns", 30)
pd.set_option("display.width", 140)

# ouverture du fichier contenant les données
DATA_PATH = "HSSdata.csv"
if DATA_PATH is None:
    raise FileNotFoundError(f"{DATA_PATH} est introuvable.")

df = pd.read_csv(DATA_PATH)
df["timestamp"] = pd.to_datetime(df["timestamp"], utc=True, errors="coerce")

# Ordre chronologique de première apparition, afin d'afficher des codes neutres P01, P02...
participant_order = (
    df.groupby("participant_id")["timestamp"].min().sort_values().index.tolist()
)
participant_codes = {pid: f"P{i:02d}" for i, pid in enumerate(participant_order, start=1)}
df["participant_code"] = df["participant_id"].map(participant_codes)

print(f"Fichier chargé : {DATA_PATH}")
print(f"Dimensions : {df.shape[0]} lignes × {df.shape[1]} colonnes (avec le code participant ajouté).")
display(df.drop(columns=["participant_id", "device"]).head(8))
```

    Fichier chargé : HSSdata.csv
    Dimensions : 1728 lignes × 16 colonnes (avec le code participant ajouté).
    


<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }

    .dataframe thead th {
        text-align: right;
    }
</style>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>age</th>
      <th>timestamp</th>
      <th>phase</th>
      <th>level</th>
      <th>trial_index</th>
      <th>letter1</th>
      <th>letter2</th>
      <th>trial_type</th>
      <th>rule_type</th>
      <th>expected</th>
      <th>response</th>
      <th>correct</th>
      <th>rt_ms</th>
      <th>participant_code</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>0</th>
      <td>21</td>
      <td>2026-11-19 10:49:40.007000+00:00</td>
      <td>main</td>
      <td>1</td>
      <td>1</td>
      <td>e</td>
      <td>e</td>
      <td>pi</td>
      <td>vowel_vowel</td>
      <td>same</td>
      <td>same</td>
      <td>1</td>
      <td>807</td>
      <td>P01</td>
    </tr>
    <tr>
      <th>1</th>
      <td>21</td>
      <td>2026-11-19 10:49:42.017000+00:00</td>
      <td>main</td>
      <td>1</td>
      <td>2</td>
      <td>b</td>
      <td>B</td>
      <td>ni</td>
      <td>consonant_consonant</td>
      <td>diff</td>
      <td>diff</td>
      <td>1</td>
      <td>496</td>
      <td>P01</td>
    </tr>
    <tr>
      <th>2</th>
      <td>21</td>
      <td>2026-11-19 10:49:43.959000+00:00</td>
      <td>main</td>
      <td>1</td>
      <td>3</td>
      <td>e</td>
      <td>e</td>
      <td>pi</td>
      <td>vowel_vowel</td>
      <td>same</td>
      <td>same</td>
      <td>1</td>
      <td>421</td>
      <td>P01</td>
    </tr>
    <tr>
      <th>3</th>
      <td>21</td>
      <td>2026-11-19 10:49:46.090000+00:00</td>
      <td>main</td>
      <td>1</td>
      <td>4</td>
      <td>E</td>
      <td>E</td>
      <td>pi</td>
      <td>vowel_vowel</td>
      <td>same</td>
      <td>same</td>
      <td>1</td>
      <td>616</td>
      <td>P01</td>
    </tr>
    <tr>
      <th>4</th>
      <td>21</td>
      <td>2026-11-19 10:49:48.077000+00:00</td>
      <td>main</td>
      <td>1</td>
      <td>5</td>
      <td>e</td>
      <td>E</td>
      <td>ni</td>
      <td>vowel_vowel</td>
      <td>diff</td>
      <td>diff</td>
      <td>1</td>
      <td>476</td>
      <td>P01</td>
    </tr>
    <tr>
      <th>5</th>
      <td>21</td>
      <td>2026-11-19 10:49:50.038000+00:00</td>
      <td>main</td>
      <td>1</td>
      <td>6</td>
      <td>C</td>
      <td>B</td>
      <td>ra</td>
      <td>consonant_consonant</td>
      <td>diff</td>
      <td>diff</td>
      <td>1</td>
      <td>430</td>
      <td>P01</td>
    </tr>
    <tr>
      <th>6</th>
      <td>21</td>
      <td>2026-11-19 10:49:51.983000+00:00</td>
      <td>main</td>
      <td>1</td>
      <td>7</td>
      <td>C</td>
      <td>C</td>
      <td>pi</td>
      <td>consonant_consonant</td>
      <td>same</td>
      <td>same</td>
      <td>1</td>
      <td>410</td>
      <td>P01</td>
    </tr>
    <tr>
      <th>7</th>
      <td>21</td>
      <td>2026-11-19 10:49:54.113000+00:00</td>
      <td>main</td>
      <td>1</td>
      <td>8</td>
      <td>H</td>
      <td>h</td>
      <td>ni</td>
      <td>consonant_consonant</td>
      <td>diff</td>
      <td>diff</td>
      <td>1</td>
      <td>607</td>
      <td>P01</td>
    </tr>
  </tbody>
</table>
</div>


### 3.1. Contrôles de cohérence

Avant d'analyser les temps de réaction, on vérifie le nombre de participants et d'essais, les valeurs manquantes, les doublons et la cohérence de la variable `correct`.


```python
# Contrôles généraux
missing = df.isna().sum().rename("Valeurs manquantes")
participant_counts = df.groupby("participant_code").size()
participant_level_counts = df.groupby(["participant_code", "level"]).size()

quality_checks = pd.Series({
    "Nombre de participants": df["participant_id"].nunique(),
    "Nombre total d'essais": len(df),
    "Phases présentes": ", ".join(sorted(df["phase"].dropna().unique())),
    "Niveaux présents": ", ".join(map(str, sorted(df["level"].dropna().unique()))),
    "Doublons participant x niveau x essai": df.duplicated(["participant_id", "level", "trial_index"]).sum(),
    "Essais dont correct ne correspond pas à expected/response": (
        df["correct"].astype(int).ne(df["response"].eq(df["expected"]).astype(int)).sum()
    ),
    "User-Agent distincts": df["device"].nunique(),
})
display(quality_checks.to_frame("Valeur"))

print("Valeurs manquantes par colonne :")
display(missing.to_frame())

print("Essais par participant (doit être 144) :")
display(participant_counts.rename("Essais").to_frame())

print("Essais par participant et par niveau (doit être 48) :")
display(participant_level_counts.unstack("level"))
```


<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }

    .dataframe thead th {
        text-align: right;
    }
</style>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>Valeur</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>Nombre de participants</th>
      <td>12</td>
    </tr>
    <tr>
      <th>Nombre total d'essais</th>
      <td>1728</td>
    </tr>
    <tr>
      <th>Phases présentes</th>
      <td>main</td>
    </tr>
    <tr>
      <th>Niveaux présents</th>
      <td>1, 2, 3</td>
    </tr>
    <tr>
      <th>Doublons participant x niveau x essai</th>
      <td>0</td>
    </tr>
    <tr>
      <th>Essais dont correct ne correspond pas à expected/response</th>
      <td>0</td>
    </tr>
    <tr>
      <th>User-Agent distincts</th>
      <td>9</td>
    </tr>
  </tbody>
</table>
</div>


    Valeurs manquantes par colonne :
    


<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }

    .dataframe thead th {
        text-align: right;
    }
</style>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>Valeurs manquantes</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>participant_id</th>
      <td>0</td>
    </tr>
    <tr>
      <th>age</th>
      <td>0</td>
    </tr>
    <tr>
      <th>timestamp</th>
      <td>0</td>
    </tr>
    <tr>
      <th>phase</th>
      <td>0</td>
    </tr>
    <tr>
      <th>level</th>
      <td>0</td>
    </tr>
    <tr>
      <th>trial_index</th>
      <td>0</td>
    </tr>
    <tr>
      <th>letter1</th>
      <td>0</td>
    </tr>
    <tr>
      <th>letter2</th>
      <td>0</td>
    </tr>
    <tr>
      <th>trial_type</th>
      <td>0</td>
    </tr>
    <tr>
      <th>rule_type</th>
      <td>0</td>
    </tr>
    <tr>
      <th>expected</th>
      <td>0</td>
    </tr>
    <tr>
      <th>response</th>
      <td>0</td>
    </tr>
    <tr>
      <th>correct</th>
      <td>0</td>
    </tr>
    <tr>
      <th>rt_ms</th>
      <td>0</td>
    </tr>
    <tr>
      <th>device</th>
      <td>0</td>
    </tr>
    <tr>
      <th>participant_code</th>
      <td>0</td>
    </tr>
  </tbody>
</table>
</div>


    Essais par participant (doit être 144) :
    


<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }

    .dataframe thead th {
        text-align: right;
    }
</style>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>Essais</th>
    </tr>
    <tr>
      <th>participant_code</th>
      <th></th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>P01</th>
      <td>144</td>
    </tr>
    <tr>
      <th>P02</th>
      <td>144</td>
    </tr>
    <tr>
      <th>P03</th>
      <td>144</td>
    </tr>
    <tr>
      <th>P04</th>
      <td>144</td>
    </tr>
    <tr>
      <th>P05</th>
      <td>144</td>
    </tr>
    <tr>
      <th>P06</th>
      <td>144</td>
    </tr>
    <tr>
      <th>P07</th>
      <td>144</td>
    </tr>
    <tr>
      <th>P08</th>
      <td>144</td>
    </tr>
    <tr>
      <th>P09</th>
      <td>144</td>
    </tr>
    <tr>
      <th>P10</th>
      <td>144</td>
    </tr>
    <tr>
      <th>P11</th>
      <td>144</td>
    </tr>
    <tr>
      <th>P12</th>
      <td>144</td>
    </tr>
  </tbody>
</table>
</div>


    Essais par participant et par niveau (doit être 48) :
    


<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }

    .dataframe thead th {
        text-align: right;
    }
</style>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th>level</th>
      <th>1</th>
      <th>2</th>
      <th>3</th>
    </tr>
    <tr>
      <th>participant_code</th>
      <th></th>
      <th></th>
      <th></th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>P01</th>
      <td>48</td>
      <td>48</td>
      <td>48</td>
    </tr>
    <tr>
      <th>P02</th>
      <td>48</td>
      <td>48</td>
      <td>48</td>
    </tr>
    <tr>
      <th>P03</th>
      <td>48</td>
      <td>48</td>
      <td>48</td>
    </tr>
    <tr>
      <th>P04</th>
      <td>48</td>
      <td>48</td>
      <td>48</td>
    </tr>
    <tr>
      <th>P05</th>
      <td>48</td>
      <td>48</td>
      <td>48</td>
    </tr>
    <tr>
      <th>P06</th>
      <td>48</td>
      <td>48</td>
      <td>48</td>
    </tr>
    <tr>
      <th>P07</th>
      <td>48</td>
      <td>48</td>
      <td>48</td>
    </tr>
    <tr>
      <th>P08</th>
      <td>48</td>
      <td>48</td>
      <td>48</td>
    </tr>
    <tr>
      <th>P09</th>
      <td>48</td>
      <td>48</td>
      <td>48</td>
    </tr>
    <tr>
      <th>P10</th>
      <td>48</td>
      <td>48</td>
      <td>48</td>
    </tr>
    <tr>
      <th>P11</th>
      <td>48</td>
      <td>48</td>
      <td>48</td>
    </tr>
    <tr>
      <th>P12</th>
      <td>48</td>
      <td>48</td>
      <td>48</td>
    </tr>
  </tbody>
</table>
</div>


### 3.2. Profil des participants et ordre des blocs

Le CSV contient 12 participants âgés de 20 à 22 ans. La date de chaque essai permet de reconstituer l'ordre de passage des blocs, même si cet ordre n'est pas stocké dans une colonne dédiée. Le code du site prévoit un mélange aléatoire des niveaux ; dans ce petit échantillon, certains ordres sont donc plus fréquents que d'autres.


```python
participant_info = (
    df.groupby("participant_code")
      .agg(
          age=("age", "first"),
          essais=("trial_index", "size"),
          date_debut=("timestamp", "min"),
          date_fin=("timestamp", "max"),
      )
      .sort_values("date_debut")
)

first_block_time = df.groupby(["participant_code", "level"])["timestamp"].min().unstack("level")
block_order = first_block_time.apply(
    lambda row: " → ".join(f"N{int(level)}" for level in row.sort_values().index), axis=1
)
participant_info["ordre_des_blocs"] = block_order

print("Répartition des âges :")
display(participant_info["age"].value_counts().sort_index().rename_axis("Âge").to_frame("Participants"))
print(f"Âge moyen : {participant_info['age'].mean():.1f} ans.")
print(f"Collecte : du {df['timestamp'].min():%d/%m/%Y} au {df['timestamp'].max():%d/%m/%Y} (UTC).")
print("Ordre des blocs observé :")
display(participant_info[["age", "essais", "ordre_des_blocs"]])
```

    Répartition des âges :
    


<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }

    .dataframe thead th {
        text-align: right;
    }
</style>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>Participants</th>
    </tr>
    <tr>
      <th>Âge</th>
      <th></th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>20</th>
      <td>2</td>
    </tr>
    <tr>
      <th>21</th>
      <td>2</td>
    </tr>
    <tr>
      <th>22</th>
      <td>8</td>
    </tr>
  </tbody>
</table>
</div>


    Âge moyen : 21.5 ans.
    Collecte : du 19/11/2026 au 25/11/2026 (UTC).
    Ordre des blocs observé :
    


<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }

    .dataframe thead th {
        text-align: right;
    }
</style>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>age</th>
      <th>essais</th>
      <th>ordre_des_blocs</th>
    </tr>
    <tr>
      <th>participant_code</th>
      <th></th>
      <th></th>
      <th></th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>P01</th>
      <td>21</td>
      <td>144</td>
      <td>N1 → N2 → N3</td>
    </tr>
    <tr>
      <th>P02</th>
      <td>22</td>
      <td>144</td>
      <td>N1 → N2 → N3</td>
    </tr>
    <tr>
      <th>P03</th>
      <td>22</td>
      <td>144</td>
      <td>N1 → N2 → N3</td>
    </tr>
    <tr>
      <th>P04</th>
      <td>22</td>
      <td>144</td>
      <td>N1 → N2 → N3</td>
    </tr>
    <tr>
      <th>P05</th>
      <td>22</td>
      <td>144</td>
      <td>N1 → N2 → N3</td>
    </tr>
    <tr>
      <th>P06</th>
      <td>22</td>
      <td>144</td>
      <td>N3 → N2 → N1</td>
    </tr>
    <tr>
      <th>P07</th>
      <td>20</td>
      <td>144</td>
      <td>N2 → N3 → N1</td>
    </tr>
    <tr>
      <th>P08</th>
      <td>22</td>
      <td>144</td>
      <td>N1 → N2 → N3</td>
    </tr>
    <tr>
      <th>P09</th>
      <td>22</td>
      <td>144</td>
      <td>N3 → N2 → N1</td>
    </tr>
    <tr>
      <th>P10</th>
      <td>21</td>
      <td>144</td>
      <td>N3 → N1 → N2</td>
    </tr>
    <tr>
      <th>P11</th>
      <td>20</td>
      <td>144</td>
      <td>N3 → N1 → N2</td>
    </tr>
    <tr>
      <th>P12</th>
      <td>22</td>
      <td>144</td>
      <td>N1 → N2 → N3</td>
    </tr>
  </tbody>
</table>
</div>


## 4. Méthode d'analyse

### Temps de réaction

L'analyse principale porte sur les essais **corrects seulement** (`correct == 1`). Les temps sont d'abord résumés pour chaque participant et chaque condition, puis moyénnés entre participants.


```python
# Sous-ensembles et agrégats au niveau participant
correct_trials = df.loc[df["correct"].eq(1)].copy()

rt_by_person_level = correct_trials.groupby(["participant_code", "level"])["rt_ms"].mean().unstack("level")
median_rt_by_person_level = correct_trials.groupby(["participant_code", "level"])["rt_ms"].median().unstack("level")
accuracy_by_person_level = df.groupby(["participant_code", "level"])["correct"].mean().unstack("level")

level_summary = pd.DataFrame({
    "RT moyen (moyenne des moyennes individuelles, ms)": rt_by_person_level.mean(),
    "Écart-type inter-participants (ms)": rt_by_person_level.std(),
    "Médiane des moyennes individuelles (ms)": rt_by_person_level.median(),
    "Moyenne des médianes individuelles (ms)": median_rt_by_person_level.mean(),
    "Exactitude (%)": accuracy_by_person_level.mean() * 100,
    "Taux d'erreur (%)": (1 - accuracy_by_person_level.mean()) * 100,
    "Essais principaux": df.groupby("level").size(),
})
level_summary.index = [f"Niveau {i}" for i in level_summary.index]
display(level_summary.round(1))

print("Temps de réaction moyen par participant (essais corrects) :")
display(rt_by_person_level.rename(columns={1: "N1", 2: "N2", 3: "N3"}).round(1))
```


<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }

    .dataframe thead th {
        text-align: right;
    }
</style>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>RT moyen (moyenne des moyennes individuelles, ms)</th>
      <th>Écart-type inter-participants (ms)</th>
      <th>Médiane des moyennes individuelles (ms)</th>
      <th>Moyenne des médianes individuelles (ms)</th>
      <th>Exactitude (%)</th>
      <th>Taux d'erreur (%)</th>
      <th>Essais principaux</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>Niveau 1</th>
      <td>586.5</td>
      <td>79.0</td>
      <td>560.0</td>
      <td>559.0</td>
      <td>96.9</td>
      <td>3.1</td>
      <td>576</td>
    </tr>
    <tr>
      <th>Niveau 2</th>
      <td>636.1</td>
      <td>98.8</td>
      <td>591.7</td>
      <td>601.2</td>
      <td>96.9</td>
      <td>3.1</td>
      <td>576</td>
    </tr>
    <tr>
      <th>Niveau 3</th>
      <td>936.7</td>
      <td>257.3</td>
      <td>890.1</td>
      <td>834.8</td>
      <td>92.0</td>
      <td>8.0</td>
      <td>576</td>
    </tr>
  </tbody>
</table>
</div>


    Temps de réaction moyen par participant (essais corrects) :
    


<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }

    .dataframe thead th {
        text-align: right;
    }
</style>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th>level</th>
      <th>N1</th>
      <th>N2</th>
      <th>N3</th>
    </tr>
    <tr>
      <th>participant_code</th>
      <th></th>
      <th></th>
      <th></th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>P01</th>
      <td>475.2</td>
      <td>537.7</td>
      <td>869.9</td>
    </tr>
    <tr>
      <th>P02</th>
      <td>548.0</td>
      <td>596.8</td>
      <td>639.7</td>
    </tr>
    <tr>
      <th>P03</th>
      <td>664.8</td>
      <td>774.1</td>
      <td>1566.2</td>
    </tr>
    <tr>
      <th>P04</th>
      <td>650.8</td>
      <td>687.8</td>
      <td>1052.3</td>
    </tr>
    <tr>
      <th>P05</th>
      <td>712.5</td>
      <td>564.5</td>
      <td>1100.3</td>
    </tr>
    <tr>
      <th>P06</th>
      <td>609.6</td>
      <td>852.4</td>
      <td>1039.2</td>
    </tr>
    <tr>
      <th>P07</th>
      <td>485.3</td>
      <td>579.0</td>
      <td>731.9</td>
    </tr>
    <tr>
      <th>P08</th>
      <td>694.5</td>
      <td>715.0</td>
      <td>1096.0</td>
    </tr>
    <tr>
      <th>P09</th>
      <td>531.7</td>
      <td>559.6</td>
      <td>910.3</td>
    </tr>
    <tr>
      <th>P10</th>
      <td>556.0</td>
      <td>586.7</td>
      <td>663.9</td>
    </tr>
    <tr>
      <th>P11</th>
      <td>564.0</td>
      <td>575.3</td>
      <td>775.5</td>
    </tr>
    <tr>
      <th>P12</th>
      <td>545.4</td>
      <td>604.3</td>
      <td>795.1</td>
    </tr>
  </tbody>
</table>
</div>


## 5. Résultats descriptifs : effet du niveau de classification

On examine d'abord si les temps de réaction augmentent lorsque la définition de "pareil" devient plus abstraite. On vérifie simultanément l'évolution du taux de réussite : une réponse plus lente pourrait simplement refléter une stratégie plus prudente, tandis qu'une réponse plus rapide accompagnée de davantage d'erreurs pourrait traduire un compromis vitesse–exactitude.


```python
# Figure 1 : trajectoires individuelles des temps de réaction moyens
fig, ax = plt.subplots(figsize=(8, 5))
x = np.array([1, 2, 3])
for _, row in rt_by_person_level.iterrows():
    ax.plot(x, row.values, marker="o", alpha=0.45, linewidth=1)
means = rt_by_person_level.mean().values
ax.plot(x, means, marker="o", linewidth=3, label="Moyenne des participants")
ax.set_xticks(x, ["Niveau 1\nIdentité physique", "Niveau 2\nIdentité du nom", "Niveau 3\nIdentité de règle"])
ax.set_ylabel("Temps moyen des essais corrects (ms)")
ax.set_title("Temps de réaction individuel selon le niveau")
ax.grid(axis="y", alpha=0.25)
ax.legend()
plt.tight_layout()
plt.show()

# Figure 2 : exactitude individuelle
fig, ax = plt.subplots(figsize=(8, 4.5))
acc_means = accuracy_by_person_level.mean() * 100
acc_sd = accuracy_by_person_level.std() * 100
ax.errorbar([1, 2, 3], acc_means.values, yerr=acc_sd.values, fmt="o", capsize=5, linewidth=2)
ax.set_xticks([1, 2, 3], ["Niveau 1", "Niveau 2", "Niveau 3"])
ax.set_ylim(75, 101)
ax.set_ylabel("Réponses correctes (%)")
ax.set_title("Exactitude moyenne par niveau (barres : ± 1 écart-type inter-participants)")
ax.grid(axis="y", alpha=0.25)
plt.tight_layout()
plt.show()
```


    
![png](images/analyse_12_0.png)
    



    
![png](images/analyse_12_1.png)
    



```python
# Test global de Friedman et comparaisons post-hoc de Wilcoxon avec correction de Holm
def holm_adjust(p_values):
    p_values = np.asarray(p_values, dtype=float)
    m = len(p_values)
    order = np.argsort(p_values)
    adjusted_sorted = np.maximum.accumulate((m - np.arange(m)) * p_values[order])
    adjusted_sorted = np.minimum(adjusted_sorted, 1.0)
    adjusted = np.empty(m)
    adjusted[order] = adjusted_sorted
    return adjusted

friedman_rt = stats.friedmanchisquare(
    rt_by_person_level[1], rt_by_person_level[2], rt_by_person_level[3]
)
friedman_acc = stats.friedmanchisquare(
    accuracy_by_person_level[1], accuracy_by_person_level[2], accuracy_by_person_level[3]
)
print(f"Friedman - temps de réaction : χ²(2) = {friedman_rt.statistic:.2f}, p = {friedman_rt.pvalue:.3g}")
print(f"Friedman - exactitude : χ²(2) = {friedman_acc.statistic:.2f}, p = {friedman_acc.pvalue:.3g}")

pairs = [(1, 2), (2, 3), (1, 3)]
rt_posthoc = []
acc_posthoc = []
for a, b in pairs:
    r = stats.wilcoxon(rt_by_person_level[a], rt_by_person_level[b], alternative="two-sided")
    q = stats.wilcoxon(accuracy_by_person_level[a], accuracy_by_person_level[b], alternative="two-sided")
    rt_posthoc.append({"Comparaison": f"N{a} – N{b}", "Différence moyenne (ms)": (rt_by_person_level[b] - rt_by_person_level[a]).mean(), "p Wilcoxon": r.pvalue})
    acc_posthoc.append({"Comparaison": f"N{a} – N{b}", "Différence exactitude (points %)": 100 * (accuracy_by_person_level[b] - accuracy_by_person_level[a]).mean(), "p Wilcoxon": q.pvalue})

rt_posthoc = pd.DataFrame(rt_posthoc)
rt_posthoc["p corrigée (Holm)"] = holm_adjust(rt_posthoc["p Wilcoxon"])
acc_posthoc = pd.DataFrame(acc_posthoc)
acc_posthoc["p corrigée (Holm)"] = holm_adjust(acc_posthoc["p Wilcoxon"])
print("Comparaisons post-hoc des temps de réaction :")
display(rt_posthoc.round(4))
print("Comparaisons post-hoc de l'exactitude :")
display(acc_posthoc.round(4))
```

    Friedman — temps de réaction : χ²(2) = 22.17, p = 1.54e-05
    Friedman — exactitude : χ²(2) = 16.97, p = 0.000206
    

    Comparaisons post-hoc des temps de réaction :
    


<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }

    .dataframe thead th {
        text-align: right;
    }
</style>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>Comparaison</th>
      <th>Différence moyenne (ms)</th>
      <th>p Wilcoxon</th>
      <th>p corrigée (Holm)</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>0</th>
      <td>N1 – N2</td>
      <td>49.6043</td>
      <td>0.0269</td>
      <td>0.0269</td>
    </tr>
    <tr>
      <th>1</th>
      <td>N2 – N3</td>
      <td>300.6064</td>
      <td>0.0005</td>
      <td>0.0015</td>
    </tr>
    <tr>
      <th>2</th>
      <td>N1 – N3</td>
      <td>350.2107</td>
      <td>0.0005</td>
      <td>0.0015</td>
    </tr>
  </tbody>
</table>
</div>


    Comparaisons post-hoc de l'exactitude :
    


<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }

    .dataframe thead th {
        text-align: right;
    }
</style>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>Comparaison</th>
      <th>Différence exactitude (points %)</th>
      <th>p Wilcoxon</th>
      <th>p corrigée (Holm)</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>0</th>
      <td>N1 – N2</td>
      <td>-0.0000</td>
      <td>1.000</td>
      <td>1.0000</td>
    </tr>
    <tr>
      <th>1</th>
      <td>N2 – N3</td>
      <td>-4.8611</td>
      <td>0.002</td>
      <td>0.0039</td>
    </tr>
    <tr>
      <th>2</th>
      <td>N1 – N3</td>
      <td>-4.8611</td>
      <td>0.001</td>
      <td>0.0029</td>
    </tr>
  </tbody>
</table>
</div>


**Lecture des résultats.** Les moyennes des temps de réaction augmentent de N1 à N2, puis beaucoup plus nettement de N2 à N3. Le test global de Friedman permet de vérifier si cette progression est régulière au niveau des participants. L'exactitude diminue au niveau 3 : il faut donc éviter de lire l'allongement du temps comme un simple effet de prudence, car la tâche de catégorisation est aussi plus difficile.

## 6. Analyse par type d'essai

La moyenne par niveau résume plusieurs types de paires. Pour se rapprocher de l'analyse de l'article, on distingue donc les identités physiques, les identités de nom, les paires de noms différents, les paires de voyelles, les paires de consonnes et les paires mixtes.

Les temps ci-dessous sont calculés sur les essais corrects, d'abord par participant, puis moyennés entre participants. Les effectifs indiquent le nombre total d'essais dans la condition et le nombre moyen d'essais corrects par participant.


```python
condition_masks = {
    "N1 - identité physique (pi)": (1, "trial_type", "pi"),
    "N1 - même nom, casse différente (ni)": (1, "trial_type", "ni"),
    "N1 - noms différents (ra)": (1, "trial_type", "ra"),
    "N2 - identité physique (pi)": (2, "trial_type", "pi"),
    "N2 - identité du nom (ni)": (2, "trial_type", "ni"),
    "N2 - noms différents (ra)": (2, "trial_type", "ra"),
    "N3 - identité physique (pi)": (3, "trial_type", "pi"),
    "N3 - identité du nom (ni)": (3, "trial_type", "ni"),
    "N3 - deux voyelles": (3, "rule_type", "vowel_vowel"),
    "N3 - deux consonnes": (3, "rule_type", "consonant_consonant"),
    "N3 - paire mixte": (3, "rule_type", "mixed"),
}

condition_rows = []
condition_mean = {}
condition_median = {}
condition_n_correct = {}
for label, (level, column, value) in condition_masks.items():
    all_condition = df.loc[df["level"].eq(level) & df[column].eq(value)]
    correct_condition = all_condition.loc[all_condition["correct"].eq(1)]
    person_means = correct_condition.groupby("participant_code")["rt_ms"].mean()
    person_medians = correct_condition.groupby("participant_code")["rt_ms"].median()
    person_counts = correct_condition.groupby("participant_code").size()
    condition_mean[label] = person_means
    condition_median[label] = person_medians
    condition_n_correct[label] = person_counts
    condition_rows.append({
        "Condition": label,
        "Essais totaux": len(all_condition),
        "Essais corrects": len(correct_condition),
        "Corrects moyens / participant": person_counts.mean(),
        "Corrects min-max / participant": f"{person_counts.min()}-{person_counts.max()}",
        "Exactitude (%)": 100 * all_condition["correct"].mean(),
        "RT moyen des moyennes individuelles (ms)": person_means.mean(),
        "ET inter-participants (ms)": person_means.std(),
        "Médiane des moyennes individuelles (ms)": person_means.median(),
    })

condition_summary = pd.DataFrame(condition_rows).set_index("Condition")
display(condition_summary.round(1))
```


<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }

    .dataframe thead th {
        text-align: right;
    }
</style>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>Essais totaux</th>
      <th>Essais corrects</th>
      <th>Corrects moyens / participant</th>
      <th>Corrects min-max / participant</th>
      <th>Exactitude (%)</th>
      <th>RT moyen des moyennes individuelles (ms)</th>
      <th>ET inter-participants (ms)</th>
      <th>Médiane des moyennes individuelles (ms)</th>
    </tr>
    <tr>
      <th>Condition</th>
      <th></th>
      <th></th>
      <th></th>
      <th></th>
      <th></th>
      <th></th>
      <th></th>
      <th></th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>N1 - identité physique (pi)</th>
      <td>288</td>
      <td>280</td>
      <td>23.3</td>
      <td>21-24</td>
      <td>97.2</td>
      <td>556.5</td>
      <td>75.4</td>
      <td>529.8</td>
    </tr>
    <tr>
      <th>N1 - même nom, casse différente (ni)</th>
      <td>144</td>
      <td>138</td>
      <td>11.5</td>
      <td>9-12</td>
      <td>95.8</td>
      <td>641.1</td>
      <td>94.3</td>
      <td>634.0</td>
    </tr>
    <tr>
      <th>N1 - noms différents (ra)</th>
      <td>144</td>
      <td>140</td>
      <td>11.7</td>
      <td>11-12</td>
      <td>97.2</td>
      <td>591.2</td>
      <td>91.7</td>
      <td>576.6</td>
    </tr>
    <tr>
      <th>N2 - identité physique (pi)</th>
      <td>144</td>
      <td>143</td>
      <td>11.9</td>
      <td>11-12</td>
      <td>99.3</td>
      <td>553.6</td>
      <td>72.4</td>
      <td>534.0</td>
    </tr>
    <tr>
      <th>N2 - identité du nom (ni)</th>
      <td>144</td>
      <td>137</td>
      <td>11.4</td>
      <td>10-12</td>
      <td>95.1</td>
      <td>661.8</td>
      <td>134.6</td>
      <td>636.9</td>
    </tr>
    <tr>
      <th>N2 - noms différents (ra)</th>
      <td>288</td>
      <td>278</td>
      <td>23.2</td>
      <td>22-24</td>
      <td>96.5</td>
      <td>665.8</td>
      <td>118.0</td>
      <td>615.1</td>
    </tr>
    <tr>
      <th>N3 - identité physique (pi)</th>
      <td>51</td>
      <td>50</td>
      <td>4.2</td>
      <td>2-6</td>
      <td>98.0</td>
      <td>779.2</td>
      <td>272.9</td>
      <td>701.3</td>
    </tr>
    <tr>
      <th>N3 - identité du nom (ni)</th>
      <td>80</td>
      <td>77</td>
      <td>6.4</td>
      <td>3-8</td>
      <td>96.2</td>
      <td>783.6</td>
      <td>195.7</td>
      <td>790.8</td>
    </tr>
    <tr>
      <th>N3 - deux voyelles</th>
      <td>144</td>
      <td>140</td>
      <td>11.7</td>
      <td>10-12</td>
      <td>97.2</td>
      <td>773.8</td>
      <td>172.9</td>
      <td>771.2</td>
    </tr>
    <tr>
      <th>N3 - deux consonnes</th>
      <td>144</td>
      <td>119</td>
      <td>9.9</td>
      <td>7-12</td>
      <td>82.6</td>
      <td>1033.5</td>
      <td>350.3</td>
      <td>977.1</td>
    </tr>
    <tr>
      <th>N3 - paire mixte</th>
      <td>288</td>
      <td>271</td>
      <td>22.6</td>
      <td>20-24</td>
      <td>94.1</td>
      <td>980.0</td>
      <td>273.8</td>
      <td>915.9</td>
    </tr>
  </tbody>
</table>
</div>



```python
# Figure : profils de temps de réaction par condition
plot_labels = [
    "N1 - identité physique (pi)",
    "N1 - même nom, casse différente (ni)",
    "N1 - noms différents (ra)",
    "N2 - identité physique (pi)",
    "N2 - identité du nom (ni)",
    "N2 - noms différents (ra)",
    "N3 - deux voyelles",
    "N3 - deux consonnes",
    "N3 - paire mixte",
]
plot_means = [condition_mean[k].mean() for k in plot_labels]
plot_sds = [condition_mean[k].std() for k in plot_labels]
fig, ax = plt.subplots(figsize=(10, 6))
y = np.arange(len(plot_labels))
ax.errorbar(plot_means, y, xerr=plot_sds, fmt="o", capsize=4)
ax.set_yticks(y, plot_labels)
ax.invert_yaxis()
ax.set_xlabel("Temps moyen des essais corrects (ms)")
ax.set_title("Temps de réaction selon le type de paire")
ax.grid(axis="x", alpha=0.25)
plt.tight_layout()
plt.show()
```


    
![png](images/analyse_17_0.png)
    


### 6.1. Réponses "pareil" et "différent"

L'article montre que, sous les instructions de niveau 1, répondre "pareil" à une paire physiquement identique et répondre "différent" à une paire de lettres de noms différents peut prendre des temps très proches (Expérience I, Tableau 2, p. 396 : 468 ms contre 464 ms). Il examine aussi séparément les paires de même nom mais de casse différente. Nous faisons ici une comparaison descriptive analogue, en gardant à l'esprit que le groupe "différent" du site rassemble plusieurs types de paires.


```python
response_rt_person = correct_trials.groupby(["participant_code", "level", "expected"])["rt_ms"].mean().unstack("expected")
response_rows = []
for level in [1, 2, 3]:
    same = response_rt_person.loc[:, level] if False else response_rt_person.xs(level, level="level")["same"]
    different = response_rt_person.xs(level, level="level")["diff"]
    test = stats.wilcoxon(same, different, alternative="two-sided")
    response_rows.append({
        "Niveau": f"N{level}",
        "RT moyen pareil (ms)": same.mean(),
        "RT moyen différent (ms)": different.mean(),
        "Différent - pareil (ms)": (different - same).mean(),
        "p Wilcoxon apparié": test.pvalue,
    })
response_comparison = pd.DataFrame(response_rows).set_index("Niveau")
display(response_comparison.round(3))

print("Détail du niveau 1 :")
level1_detail = condition_summary.loc[[
    "N1 - identité physique (pi)",
    "N1 - même nom, casse différente (ni)",
    "N1 - noms différents (ra)",
], ["RT moyen des moyennes individuelles (ms)", "Exactitude (%)", "Essais corrects"]]
display(level1_detail.round(1))
```


<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }

    .dataframe thead th {
        text-align: right;
    }
</style>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>RT moyen pareil (ms)</th>
      <th>RT moyen différent (ms)</th>
      <th>Différent - pareil (ms)</th>
      <th>p Wilcoxon apparié</th>
    </tr>
    <tr>
      <th>Niveau</th>
      <th></th>
      <th></th>
      <th></th>
      <th></th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>N1</th>
      <td>556.460</td>
      <td>616.279</td>
      <td>59.819</td>
      <td>0.002</td>
    </tr>
    <tr>
      <th>N2</th>
      <td>606.259</td>
      <td>665.781</td>
      <td>59.522</td>
      <td>0.007</td>
    </tr>
    <tr>
      <th>N3</th>
      <td>891.169</td>
      <td>980.034</td>
      <td>88.865</td>
      <td>0.007</td>
    </tr>
  </tbody>
</table>
</div>


    Détail du niveau 1 :
    


<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }

    .dataframe thead th {
        text-align: right;
    }
</style>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>RT moyen des moyennes individuelles (ms)</th>
      <th>Exactitude (%)</th>
      <th>Essais corrects</th>
    </tr>
    <tr>
      <th>Condition</th>
      <th></th>
      <th></th>
      <th></th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>N1 - identité physique (pi)</th>
      <td>556.5</td>
      <td>97.2</td>
      <td>280</td>
    </tr>
    <tr>
      <th>N1 - même nom, casse différente (ni)</th>
      <td>641.1</td>
      <td>95.8</td>
      <td>138</td>
    </tr>
    <tr>
      <th>N1 - noms différents (ra)</th>
      <td>591.2</td>
      <td>97.2</td>
      <td>140</td>
    </tr>
  </tbody>
</table>
</div>


Dans les données du site, les réponses "différent" sont plus lentes que les réponses "pareil" à chacun des trois niveaux. Au niveau 1, les paires `ni` (même lettre, casse différente) sont plus lentes que les paires `ra` (lettres différentes). Cela suggère que la similarité visuelle des paires influence le temps de décision. La comparaison simple "pareil/différent" ne doit donc pas être interprétée comme un pur effet de la réponse : les types de stimuli ne sont pas identiques entre les deux groupes. Le résultat diffère de la proximité des moyennes "pareil" et "différent" rapportée dans le Tableau 2 de l'article.

## 7. Estimation du temps entre le niveau 1 et le niveau 2

L'article propose trois méthodes de soustraction pour estimer l'écart entre l'identité physique (N1) et l'identité du nom (N2). On applique les mêmes contrastes aux moyennes individuelles :

- **Different–Different (DD)** : RT(N2, noms différents, réponse "différent") − RT(N1, noms différents, réponse "différent").
- **Same–Different (SD)** : RT(N2, noms différents, réponse "différent") − RT(N1, identité physique, réponse "pareil").
- **Same–Same (SS)** : RT(N2, identité du nom, réponse "pareil") − RT(N1, identité physique, réponse " pareil").

Dans le Tableau 5 (p. 398), Posner et Mitchell rapportent respectivement **92 ms**, **104 ms** et **71 ms** pour ces trois méthodes. L'article souligne que les trois estimations sont relativement proches, sans que cela prouve un modèle strictement sériel.

**Limite de l'adaptation :** les listes du site sont générées aléatoirement à chaque bloc. Les contrastes portent sur des catégories comparables, mais pas nécessairement sur les mêmes paires exactes de lettres d'un niveau à l'autre. Dans l'Expérience II de l'article, la même liste standard était utilisée aux deux niveaux. Nos soustractions sont donc des estimations exploratoires, pas une reproduction exacte du Tableau 5.


```python
# Moyennes et médianes individuelles pour les conditions utilisées dans les contrastes
m = condition_mean
med = condition_median

estimates_12 = pd.DataFrame({
    "DD - N2 RA - N1 RA": m["N2 - noms différents (ra)"] - m["N1 - noms différents (ra)"],
    "SD - N2 RA - N1 PI": m["N2 - noms différents (ra)"] - m["N1 - identité physique (pi)"],
    "SS - N2 NI - N1 PI": m["N2 - identité du nom (ni)"] - m["N1 - identité physique (pi)"],
})
median_estimates_12 = pd.DataFrame({
    "DD - N2 RA - N1 RA": med["N2 - noms différents (ra)"] - med["N1 - noms différents (ra)"],
    "SD - N2 RA - N1 PI": med["N2 - noms différents (ra)"] - med["N1 - identité physique (pi)"],
    "SS - N2 NI - N1 PI": med["N2 - identité du nom (ni)"] - med["N1 - identité physique (pi)"],
})

paper_12 = {
    "DD - N2 RA - N1 RA": 92,
    "SD - N2 RA - N1 PI": 104,
    "SS - N2 NI - N1 PI": 71,
}

rows = []
for col in estimates_12.columns:
    vals = estimates_12[col].dropna()
    n = len(vals)
    sem = stats.sem(vals)
    ci = stats.t.interval(0.95, n - 1, loc=vals.mean(), scale=sem)
    ttest = stats.ttest_1samp(vals, 0)
    wilcox = stats.wilcoxon(vals, alternative="two-sided")
    rows.append({
        "Méthode": col,
        "Moyenne (ms)": vals.mean(),
        "ET (ms)": vals.std(),
        "IC 95 % bas": ci[0],
        "IC 95 % haut": ci[1],
        "Moyenne des différences de médianes (ms)": median_estimates_12[col].mean(),
        "Article (ms)": paper_12[col],
        "p (t à 1 échantillon)": ttest.pvalue,
        "p (Wilcoxon)": wilcox.pvalue,
    })
subtractive_12_summary = pd.DataFrame(rows).set_index("Méthode")
subtractive_12_display = subtractive_12_summary.copy().round(2)
for pcol in ["p (t à 1 échantillon)", "p (Wilcoxon)"]:
    subtractive_12_display[pcol] = subtractive_12_summary[pcol].map(lambda p: f"{p:.4f}")
display(subtractive_12_display)

print("Différences individuelles (moyennes) :")
display(estimates_12.round(1))
```


<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }

    .dataframe thead th {
        text-align: right;
    }
</style>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>Moyenne (ms)</th>
      <th>ET (ms)</th>
      <th>IC 95 % bas</th>
      <th>IC 95 % haut</th>
      <th>Moyenne des différences de médianes (ms)</th>
      <th>Article (ms)</th>
      <th>p (t à 1 échantillon)</th>
      <th>p (Wilcoxon)</th>
    </tr>
    <tr>
      <th>Méthode</th>
      <th></th>
      <th></th>
      <th></th>
      <th></th>
      <th></th>
      <th></th>
      <th></th>
      <th></th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>DD - N2 RA - N1 RA</th>
      <td>74.55</td>
      <td>102.63</td>
      <td>9.34</td>
      <td>139.76</td>
      <td>62.17</td>
      <td>92</td>
      <td>0.0287</td>
      <td>0.0342</td>
    </tr>
    <tr>
      <th>SD - N2 RA - N1 PI</th>
      <td>109.32</td>
      <td>108.70</td>
      <td>40.26</td>
      <td>178.38</td>
      <td>87.25</td>
      <td>104</td>
      <td>0.0051</td>
      <td>0.0015</td>
    </tr>
    <tr>
      <th>SS - N2 NI - N1 PI</th>
      <td>105.31</td>
      <td>128.61</td>
      <td>23.60</td>
      <td>187.03</td>
      <td>95.79</td>
      <td>71</td>
      <td>0.0162</td>
      <td>0.0161</td>
    </tr>
  </tbody>
</table>
</div>


    Différences individuelles (moyennes) :
    


<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }

    .dataframe thead th {
        text-align: right;
    }
</style>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>DD - N2 RA - N1 RA</th>
      <th>SD - N2 RA - N1 PI</th>
      <th>SS - N2 NI - N1 PI</th>
    </tr>
    <tr>
      <th>participant_code</th>
      <th></th>
      <th></th>
      <th></th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>P01</th>
      <td>102.9</td>
      <td>88.7</td>
      <td>67.9</td>
    </tr>
    <tr>
      <th>P02</th>
      <td>-15.4</td>
      <td>90.0</td>
      <td>167.0</td>
    </tr>
    <tr>
      <th>P03</th>
      <td>241.8</td>
      <td>343.4</td>
      <td>83.0</td>
    </tr>
    <tr>
      <th>P04</th>
      <td>-1.5</td>
      <td>90.0</td>
      <td>113.5</td>
    </tr>
    <tr>
      <th>P05</th>
      <td>-118.0</td>
      <td>-66.6</td>
      <td>-132.5</td>
    </tr>
    <tr>
      <th>P06</th>
      <td>244.2</td>
      <td>281.1</td>
      <td>433.7</td>
    </tr>
    <tr>
      <th>P07</th>
      <td>141.6</td>
      <td>131.3</td>
      <td>138.5</td>
    </tr>
    <tr>
      <th>P08</th>
      <td>40.2</td>
      <td>4.3</td>
      <td>89.7</td>
    </tr>
    <tr>
      <th>P09</th>
      <td>51.2</td>
      <td>95.3</td>
      <td>101.9</td>
    </tr>
    <tr>
      <th>P10</th>
      <td>67.1</td>
      <td>85.2</td>
      <td>9.2</td>
    </tr>
    <tr>
      <th>P11</th>
      <td>47.1</td>
      <td>83.5</td>
      <td>73.3</td>
    </tr>
    <tr>
      <th>P12</th>
      <td>93.5</td>
      <td>85.6</td>
      <td>118.6</td>
    </tr>
  </tbody>
</table>
</div>



```python
# Figure : estimations N1 -> N2, moyennes et références de l'article
fig, ax = plt.subplots(figsize=(8, 4.8))
labels = list(estimates_12.columns)
site_means = [estimates_12[c].mean() for c in labels]
site_ci = []
for c in labels:
    v = estimates_12[c].dropna()
    sem = stats.sem(v)
    ci = stats.t.interval(0.95, len(v) - 1, loc=v.mean(), scale=sem)
    site_ci.append((v.mean() - ci[0], ci[1] - v.mean()))
site_err = np.array(site_ci).T
x = np.arange(len(labels))
ax.errorbar(x, site_means, yerr=site_err, fmt="o", capsize=5, label="Site : moyenne et IC 95 %")
ax.scatter(x, [paper_12[c] for c in labels], marker="D", s=55, label="Posner & Mitchell (1967)")
ax.axhline(0, color="black", linewidth=0.8)
ax.set_xticks(x, ["DD", "SD", "SS"])
ax.set_ylabel("Temps estimé (ms)")
ax.set_title("Estimation du coût entre N1 et N2")
ax.legend()
ax.grid(axis="y", alpha=0.25)
plt.tight_layout()
plt.show()
```


    
![png](images/analyse_23_0.png)
    


**Interprétation.** Les trois estimations du site sont positives et du même ordre de grandeur que celles de l'article. La méthode DD donne ici une valeur plus faible (environ 75 ms contre 92 ms), SD est proche (environ 109 ms contre 104 ms), tandis que SS est plus élevée (environ 105 ms contre 71 ms). Les estimations fondées sur les médianes vont dans le même sens, mais sont moins élevées. La convergence est encourageante, mais elle ne supprime pas le biais possible dû aux listes aléatoires différentes entre les blocs.

On peut aussi regarder la comparaison directe des réponses "pareil" à des paires physiquement identiques entre N1 et N2. Dans les données du site, le temps moyen individuel change très peu (N2 - N1 ≈ -3 ms), alors que l'article rapporte un petit ralentissement de l'ordre de 24 ms dans l'Expérience II (Tableau 4, p. 396). Cette différence constitue un autre indice du caractère approximatif de la réplication.

## 8. Estimation du temps entre le niveau 2 et le niveau 3

On applique des contrastes analogues pour comparer l'identité du nom (N2) à l'identité de règle (N3) :

- **DD** : N3, paire mixte ("différent ") - N2, noms différents ("différent ").
- **SD** : N3, paire mixte ("différent ") - N2, identité du nom ("pareil ").
- **SS voyelles** : N3, deux voyelles ("pareil ") - N2, identité du nom ("pareil ").
- **SS consonnes** : N3, deux consonnes ("pareil ") - N2, identité du nom ("pareil ").

Le Tableau 11 (p. 403) rapporte, pour l'Expérience II, DD = 97 ms, SD = 103 ms et des estimations SS de 1 ms pour les voyelles et 113 ms pour les consonnes (moyenne : 57 ms). Pour l'Expérience IV, l'article rapporte SD = 178 ms et SS = 76 ms pour les voyelles, 281 ms pour les consonnes (moyenne : 178 ms).

Ces chiffres sont des points de repère, pas des seuils auxquels notre expérience devrait nécessairement aboutir : l'Expérience II ne disposait que de deux jours de pratique pour le niveau 3, tandis que l'Expérience IV utilisait quatre jours et un autre calendrier d'essais.


```python
estimates_23 = pd.DataFrame({
    "DD - N3 mixte - N2 RA": m["N3 - paire mixte"] - m["N2 - noms différents (ra)"],
    "SD - N3 mixte - N2 NI": m["N3 - paire mixte"] - m["N2 - identité du nom (ni)"],
    "SS voyelles - N3 VV - N2 NI": m["N3 - deux voyelles"] - m["N2 - identité du nom (ni)"],
    "SS consonnes - N3 CC - N2 NI": m["N3 - deux consonnes"] - m["N2 - identité du nom (ni)"],
})
estimates_23["SS moyenne des deux catégories"] = (
    estimates_23["SS voyelles - N3 VV - N2 NI"] + estimates_23["SS consonnes - N3 CC - N2 NI"]
) / 2

median_estimates_23 = pd.DataFrame({
    "DD - N3 mixte - N2 RA": med["N3 - paire mixte"] - med["N2 - noms différents (ra)"],
    "SD - N3 mixte - N2 NI": med["N3 - paire mixte"] - med["N2 - identité du nom (ni)"],
    "SS voyelles - N3 VV - N2 NI": med["N3 - deux voyelles"] - med["N2 - identité du nom (ni)"],
    "SS consonnes - N3 CC - N2 NI": med["N3 - deux consonnes"] - med["N2 - identité du nom (ni)"],
})
median_estimates_23["SS moyenne des deux catégories"] = (
    median_estimates_23["SS voyelles - N3 VV - N2 NI"] + median_estimates_23["SS consonnes - N3 CC - N2 NI"]
) / 2

paper_23 = {
    "DD - N3 mixte - N2 RA": {"Expérience II": 97, "Expérience IV": np.nan},
    "SD - N3 mixte - N2 NI": {"Expérience II": 103, "Expérience IV": 178},
    "SS voyelles - N3 VV - N2 NI": {"Expérience II": 1, "Expérience IV": 76},
    "SS consonnes - N3 CC - N2 NI": {"Expérience II": 113, "Expérience IV": 281},
    "SS moyenne des deux catégories": {"Expérience II": 57, "Expérience IV": 178},
}

rows = []
for col in estimates_23.columns:
    vals = estimates_23[col].dropna()
    n = len(vals)
    sem = stats.sem(vals)
    ci = stats.t.interval(0.95, n - 1, loc=vals.mean(), scale=sem)
    rows.append({
        "Méthode": col,
        "Site - moyenne (ms)": vals.mean(),
        "ET (ms)": vals.std(),
        "IC 95 % bas": ci[0],
        "IC 95 % haut": ci[1],
        "Site - moyenne des différences de médianes (ms)": median_estimates_23[col].mean(),
        "Article - Exp. II (ms)": paper_23[col]["Expérience II"],
        "Article - Exp. IV (ms)": paper_23[col]["Expérience IV"],
        "p (t à 1 échantillon)": stats.ttest_1samp(vals, 0).pvalue,
        "p (Wilcoxon)": stats.wilcoxon(vals, alternative="two-sided").pvalue,
    })
subtractive_23_summary = pd.DataFrame(rows).set_index("Méthode")
subtractive_23_display = subtractive_23_summary.copy().round(2)
for pcol in ["p (t à 1 échantillon)", "p (Wilcoxon)"]:
    subtractive_23_display[pcol] = subtractive_23_summary[pcol].map(lambda p: f"{p:.4f}")
subtractive_23_display = subtractive_23_display.fillna("-")
display(subtractive_23_display)
```


<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }

    .dataframe thead th {
        text-align: right;
    }
</style>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>Site - moyenne (ms)</th>
      <th>ET (ms)</th>
      <th>IC 95 % bas</th>
      <th>IC 95 % haut</th>
      <th>Site - moyenne des différences de médianes (ms)</th>
      <th>Article - Exp. II (ms)</th>
      <th>Article - Exp. IV (ms)</th>
      <th>p (t à 1 échantillon)</th>
      <th>p (Wilcoxon)</th>
    </tr>
    <tr>
      <th>Méthode</th>
      <th></th>
      <th></th>
      <th></th>
      <th></th>
      <th></th>
      <th></th>
      <th></th>
      <th></th>
      <th></th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>DD - N3 mixte - N2 RA</th>
      <td>314.25</td>
      <td>195.86</td>
      <td>189.81</td>
      <td>438.69</td>
      <td>252.00</td>
      <td>97</td>
      <td>-</td>
      <td>0.0002</td>
      <td>0.0005</td>
    </tr>
    <tr>
      <th>SD - N3 mixte - N2 NI</th>
      <td>318.26</td>
      <td>273.45</td>
      <td>144.52</td>
      <td>492.00</td>
      <td>243.46</td>
      <td>103</td>
      <td>178.0</td>
      <td>0.0020</td>
      <td>0.0010</td>
    </tr>
    <tr>
      <th>SS voyelles - N3 VV - N2 NI</th>
      <td>111.99</td>
      <td>176.20</td>
      <td>0.04</td>
      <td>223.94</td>
      <td>52.17</td>
      <td>1</td>
      <td>76.0</td>
      <td>0.0499</td>
      <td>0.0771</td>
    </tr>
    <tr>
      <th>SS consonnes - N3 CC - N2 NI</th>
      <td>371.72</td>
      <td>335.50</td>
      <td>158.56</td>
      <td>584.88</td>
      <td>299.46</td>
      <td>113</td>
      <td>281.0</td>
      <td>0.0028</td>
      <td>0.0015</td>
    </tr>
    <tr>
      <th>SS moyenne des deux catégories</th>
      <td>241.86</td>
      <td>247.26</td>
      <td>84.75</td>
      <td>398.96</td>
      <td>175.81</td>
      <td>57</td>
      <td>178.0</td>
      <td>0.0061</td>
      <td>0.0024</td>
    </tr>
  </tbody>
</table>
</div>



```python
labels = list(estimates_23.columns)
short_labels = ["DD", "SD", "SS\nvoyelles", "SS\nconsonnes", "SS\nmoyen"]
site_means = subtractive_23_summary["Site - moyenne (ms)"].to_numpy()
ci_low = subtractive_23_summary["IC 95 % bas"].to_numpy()
ci_high = subtractive_23_summary["IC 95 % haut"].to_numpy()
site_yerr = np.vstack([site_means - ci_low, ci_high - site_means])
article_exp2 = np.array([paper_23[label]["Expérience II"] for label in labels], dtype=float)
article_exp4 = np.array([paper_23[label]["Expérience IV"] for label in labels], dtype=float)
x = np.arange(len(labels))

fig, ax = plt.subplots(figsize=(9, 5.2))
site_handle = ax.errorbar(
    x, site_means, yerr=site_yerr,
    fmt="o", capsize=5, markersize=7, linewidth=1.6,
    label="Site : moyenne et IC 95 %",
)
exp2_handle = ax.scatter(x - 0.12, article_exp2, marker="D", s=55,
                         label="Posner & Mitchell - Expérience II")
exp4_handle = ax.scatter(x + 0.12, article_exp4, marker="s", s=55,
                         label="Posner & Mitchell - Expérience IV")

# Afficher les moyennes du site à proximité des points pour faciliter la lecture.
for xi, mean in zip(x, site_means):
    ax.annotate(f"{mean:.0f}", (xi, mean), xytext=(0, 8),
                textcoords="offset points", ha="center", fontsize=8)

ax.axhline(0, color="black", linewidth=0.8)
ax.set_xticks(x, short_labels)
ax.set_ylabel("Temps estimé entre N2 et N3 (ms)")
ax.set_title("Estimation du coût entre N2 et N3")
ax.set_ylim(bottom=-35)
ax.legend(
    handles=[site_handle, exp2_handle, exp4_handle],
    labels=["Site : moyenne et IC 95 %", "Posner & Mitchell - Expérience II", "Posner & Mitchell - Expérience IV"],
    frameon=False,
)
ax.grid(axis="y", alpha=0.25)
plt.tight_layout()
plt.show()
```


    
![png](images/analyse_27_0.png)
    


**Interprétation.** Les contrastes N2-N3 calculés à partir des moyennes sont importants, en particulier pour les consonnes. Les médianes conduisent à des estimations plus faibles : l'estimation SS moyenne passe d'environ 242 ms avec les moyennes à environ 176 ms avec les médianes, très proche des 178 ms de l'Expérience IV. Ce rapprochement ne signifie pas que les médianes sont automatiquement "meilleures". Il montre que les latences très longues ont une influence importante sur les moyennes du niveau 3.

L'article observe lui aussi un écart entre les temps associés aux voyelles et aux consonnes. Dans notre échantillon, les paires de consonnes sont nettement plus lentes que les paires de voyelles. Le niveau 3 semble donc regrouper des opérations de difficulté différente selon la catégorie à identifier.

## 9. Comparaison des temps bruts avec le Tableau 10 de l'article

Le Tableau 10 (p. 403) donne les temps moyens sous les instructions de niveau 3. L'Expérience IV est la référence la plus proche de notre jeu de lettres : elle utilise six lettres, trois voyelles et trois consonnes (`A, B, C, E, I, H`) et quatre participants.

Dans le site, on peut isoler les essais de niveau 3 correspondant à l'identité physique (`pi`) et à l'identité du nom (`ni`). Attention : le générateur du site ne garantit pas 12 essais de chaque sous-type par personne. Leur nombre dépend du tirage aléatoire. Les lignes "deux voyelles", "deux consonnes" et "paire mixte" correspondent, elles, à la règle de classification demandée au niveau 3.


```python
level3_reference_conditions = {
    "N3 - identité physique (pi)": 549,
    "N3 - identité du nom (ni)": 623,
    "N3 - deux voyelles": 699,
    "N3 - deux consonnes": 904,
    "N3 - paire mixte": 801,
}

rows = []
for label, paper_value in level3_reference_conditions.items():
    s = condition_mean[label]
    counts = condition_n_correct[label]
    rows.append({
        "Condition": label,
        "Site - moyenne inter-participants (ms)": s.mean(),
        "Site - ET (ms)": s.std(),
        "Essais corrects (total)": int(counts.sum()),
        "Essais corrects moyens / participant": counts.mean(),
        "Min-max corrects / participant": f"{counts.min()}-{counts.max()}",
        "Posner & Mitchell, Exp. IV (ms)": paper_value,
        "Écart site - article (ms)": s.mean() - paper_value,
    })
comparison_table10 = pd.DataFrame(rows).set_index("Condition")
display(comparison_table10.round(1))
```


<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }

    .dataframe thead th {
        text-align: right;
    }
</style>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>Site - moyenne inter-participants (ms)</th>
      <th>Site - ET (ms)</th>
      <th>Essais corrects (total)</th>
      <th>Essais corrects moyens / participant</th>
      <th>Min-max corrects / participant</th>
      <th>Posner &amp; Mitchell, Exp. IV (ms)</th>
      <th>Écart site - article (ms)</th>
    </tr>
    <tr>
      <th>Condition</th>
      <th></th>
      <th></th>
      <th></th>
      <th></th>
      <th></th>
      <th></th>
      <th></th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>N3 - identité physique (pi)</th>
      <td>779.2</td>
      <td>272.9</td>
      <td>50</td>
      <td>4.2</td>
      <td>2-6</td>
      <td>549</td>
      <td>230.2</td>
    </tr>
    <tr>
      <th>N3 - identité du nom (ni)</th>
      <td>783.6</td>
      <td>195.7</td>
      <td>77</td>
      <td>6.4</td>
      <td>3-8</td>
      <td>623</td>
      <td>160.6</td>
    </tr>
    <tr>
      <th>N3 - deux voyelles</th>
      <td>773.8</td>
      <td>172.9</td>
      <td>140</td>
      <td>11.7</td>
      <td>10-12</td>
      <td>699</td>
      <td>74.8</td>
    </tr>
    <tr>
      <th>N3 - deux consonnes</th>
      <td>1033.5</td>
      <td>350.3</td>
      <td>119</td>
      <td>9.9</td>
      <td>7-12</td>
      <td>904</td>
      <td>129.5</td>
    </tr>
    <tr>
      <th>N3 - paire mixte</th>
      <td>980.0</td>
      <td>273.8</td>
      <td>271</td>
      <td>22.6</td>
      <td>20-24</td>
      <td>801</td>
      <td>179.0</td>
    </tr>
  </tbody>
</table>
</div>



```python
# Graphique : temps bruts du site (moyenne + IC 95 %) et valeurs du Tableau 10.
# Les IC du site sont calculés sur les moyennes individuelles, et non sur les essais bruts.
plot_conditions = [
    "N3 - identité physique (pi)",
    "N3 - identité du nom (ni)",
    "N3 - deux voyelles",
    "N3 - deux consonnes",
    "N3 - paire mixte",
]
plot_short_labels = [
    "Identité\nphysique",
    "Identité\ndu nom",
    "Deux\nvoyelles",
    "Deux\nconsonnes",
    "Paire\nmixte",
]

site_means = []
site_ci_low = []
site_ci_high = []
site_ns = []
for condition in plot_conditions:
    values = condition_mean[condition].dropna()
    n = len(values)
    mean = values.mean()
    ci = stats.t.interval(0.95, n - 1, loc=mean, scale=stats.sem(values))
    site_means.append(mean)
    site_ci_low.append(ci[0])
    site_ci_high.append(ci[1])
    site_ns.append(n)

site_means = np.asarray(site_means)
site_ci_low = np.asarray(site_ci_low)
site_ci_high = np.asarray(site_ci_high)
site_yerr = np.vstack([site_means - site_ci_low, site_ci_high - site_means])
x = np.arange(len(plot_conditions))

# Valeurs du Tableau 10, p. 403 : colonnes "Physical identity", "Name identity",
# "Vowels", "Consonants" et "Different".
paper_exp2 = np.array([442, 550, 551, 663, 653], dtype=float)
paper_exp4 = np.array([549, 623, 699, 904, 801], dtype=float)

fig, ax = plt.subplots(figsize=(10, 5.8))
site_handle = ax.errorbar(
    x, site_means, yerr=site_yerr,
    fmt="o", markersize=7, capsize=5, linewidth=1.6,
    label="Site : moyenne et IC 95 %",
    zorder=3,
)
exp2_handle = ax.scatter(
    x - 0.13, paper_exp2, marker="D", s=58,
    label="Posner & Mitchell - Expérience II", zorder=4,
)
exp4_handle = ax.scatter(
    x + 0.13, paper_exp4, marker="s", s=58,
    label="Posner & Mitchell - Expérience IV", zorder=4,
)

for xi, mean, n in zip(x, site_means, site_ns):
    ax.annotate(
        f"{mean:.0f} ms",
        (xi, mean), xytext=(0, 9), textcoords="offset points",
        ha="center", fontsize=8,
    )

ax.set_xticks(x, plot_short_labels)
ax.set_ylabel("Temps de réaction moyen (ms)")
ax.set_title("Temps de réaction au niveau 3 : site et Posner & Mitchell (1967)")
ax.set_ylim(0, max(site_ci_high.max(), paper_exp4.max()) * 1.12)
ax.legend(
    handles=[site_handle, exp2_handle, exp4_handle],
    labels=[
        "Site : moyenne et IC 95 %",
        "Posner & Mitchell - Expérience II",
        "Posner & Mitchell - Expérience IV",
    ],
    frameon=False,
    loc="upper left",
)
ax.grid(axis="y", alpha=0.25)
plt.tight_layout()
plt.show()
```


    
![png](images/analyse_31_0.png)
    


    Effectifs participants utilisés pour les IC : {'Identité\nphysique': 12, 'Identité\ndu nom': 12, 'Deux\nvoyelles': 12, 'Deux\nconsonnes': 12, 'Paire\nmixte': 12}
    

Les temps du site sont supérieurs à ceux de l'Expérience IV pour ces conditions, mais cette différence doit être interprétée prudemment. La comparaison des sous-types `pi` et `ni` est particulièrement fragile : ils ne représentent en moyenne qu'environ quatre et six essais corrects par participant dans le bloc de niveau 3, contre 12 essais prévus pour chacun de ces nœuds dans la description de l'Expérience IV. Les deux jeux de données ne donnent donc pas la même précision à ces estimations.

## 10. Exactitude et difficulté des catégories au niveau 3

La baisse générale de l'exactitude au niveau 3 peut être détaillée par catégorie. Cette analyse permet de vérifier si la difficulté provient surtout des paires de consonnes, des paires de voyelles ou des paires mixtes.


```python
level3_accuracy = (
    df.loc[df["level"].eq(3)]
      .groupby("rule_type")
      .agg(
          essais=("correct", "size"),
          corrects=("correct", "sum"),
          exactitude=("correct", "mean"),
      )
)
level3_accuracy["Taux d'erreur (%)"] = 100 * (1 - level3_accuracy["exactitude"])
level3_accuracy["Exactitude (%)"] = 100 * level3_accuracy.pop("exactitude")
display(level3_accuracy.round(1))

# Comparaison intra-participant des voyelles et consonnes au niveau 3
level3_accuracy_person = df.loc[df["level"].eq(3)].groupby(
    ["participant_code", "rule_type"]
)["correct"].mean().unstack("rule_type")
level3_rt_person = correct_trials.loc[correct_trials["level"].eq(3)].groupby(
    ["participant_code", "rule_type"]
)["rt_ms"].mean().unstack("rule_type")

rt_consonants_minus_vowels = level3_rt_person["consonant_consonant"] - level3_rt_person["vowel_vowel"]
acc_consonants_minus_vowels = level3_accuracy_person["consonant_consonant"] - level3_accuracy_person["vowel_vowel"]
print(f"Écart moyen de RT consonnes − voyelles : {rt_consonants_minus_vowels.mean():.1f} ms")
print("Wilcoxon apparié, RT consonnes vs voyelles :", stats.wilcoxon(
    level3_rt_person["consonant_consonant"], level3_rt_person["vowel_vowel"]
))
print(f"Écart moyen d'exactitude consonnes − voyelles : {100*acc_consonants_minus_vowels.mean():.1f} points de pourcentage")
print("Wilcoxon apparié, exactitude consonnes vs voyelles :", stats.wilcoxon(
    level3_accuracy_person["consonant_consonant"], level3_accuracy_person["vowel_vowel"]
))
```


<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }

    .dataframe thead th {
        text-align: right;
    }
</style>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>essais</th>
      <th>corrects</th>
      <th>Taux d'erreur (%)</th>
      <th>Exactitude (%)</th>
    </tr>
    <tr>
      <th>rule_type</th>
      <th></th>
      <th></th>
      <th></th>
      <th></th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>consonant_consonant</th>
      <td>144</td>
      <td>119</td>
      <td>17.4</td>
      <td>82.6</td>
    </tr>
    <tr>
      <th>mixed</th>
      <td>288</td>
      <td>271</td>
      <td>5.9</td>
      <td>94.1</td>
    </tr>
    <tr>
      <th>vowel_vowel</th>
      <td>144</td>
      <td>140</td>
      <td>2.8</td>
      <td>97.2</td>
    </tr>
  </tbody>
</table>
</div>


    Écart moyen de RT consonnes − voyelles : 259.7 ms
    Wilcoxon apparié, RT consonnes vs voyelles : WilcoxonResult(statistic=np.float64(0.0), pvalue=np.float64(0.00048828125))
    Écart moyen d'exactitude consonnes − voyelles : -14.6 points de pourcentage
    

    Wilcoxon apparié, exactitude consonnes vs voyelles : WilcoxonResult(statistic=np.float64(0.0), pvalue=np.float64(0.00390625))
    

## 11. Distribution des temps et analyse de sensibilité

Aucun seuil d'exclusion des temps lents n'a été fixé avant l'analyse. Il serait donc discutable de supprimer après coup toutes les réponses supérieures à une valeur arbitraire. On signale plutôt leur fréquence et on compare les résultats basés sur les moyennes et les médianes individuelles.


```python
slow_counts = pd.DataFrame({
    "Essais > 1 500 ms": df["rt_ms"].gt(1500).groupby(df["level"]).sum(),
    "Essais > 2 000 ms": df["rt_ms"].gt(2000).groupby(df["level"]).sum(),
    "Essais > 3 000 ms": df["rt_ms"].gt(3000).groupby(df["level"]).sum(),
})
slow_counts.index = [f"Niveau {i}" for i in slow_counts.index]
display(slow_counts)
print(f"Maximum observé : {df['rt_ms'].max():.0f} ms ; médiane de tous les essais : {df['rt_ms'].median():.0f} ms.")

fig, ax = plt.subplots(figsize=(8, 4.5))
ax.boxplot(
    [correct_trials.loc[correct_trials["level"].eq(i), "rt_ms"] for i in [1, 2, 3]],
    tick_labels=["Niveau 1", "Niveau 2", "Niveau 3"],
    showfliers=True,
)
ax.set_ylabel("Temps de réaction (ms), essais corrects")
ax.set_title("Distribution des temps de réaction par niveau")
ax.grid(axis="y", alpha=0.25)
plt.tight_layout()
plt.show()

robustness_12 = pd.DataFrame({
    "Estimation basée sur les moyennes (ms)": estimates_12.mean(),
    "Estimation basée sur les médianes individuelles (ms)": median_estimates_12.mean(),
    "Référence article (ms)": pd.Series(paper_12),
})
robustness_23 = pd.DataFrame({
    "Estimation basée sur les moyennes (ms)": estimates_23.mean(),
    "Estimation basée sur les médianes individuelles (ms)": median_estimates_23.mean(),
})
print("Sensibilité des estimations N1 → N2 :")
display(robustness_12.round(1))
print("Sensibilité des estimations N2 → N3 :")
display(robustness_23.round(1))
```


<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }

    .dataframe thead th {
        text-align: right;
    }
</style>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>Essais &gt; 1 500 ms</th>
      <th>Essais &gt; 2 000 ms</th>
      <th>Essais &gt; 3 000 ms</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>Niveau 1</th>
      <td>1</td>
      <td>0</td>
      <td>0</td>
    </tr>
    <tr>
      <th>Niveau 2</th>
      <td>5</td>
      <td>2</td>
      <td>1</td>
    </tr>
    <tr>
      <th>Niveau 3</th>
      <td>39</td>
      <td>18</td>
      <td>5</td>
    </tr>
  </tbody>
</table>
</div>


    Maximum observé : 6283 ms ; médiane de tous les essais : 622 ms.
    


    
![png](images/analyse_36_2.png)
    


    Sensibilité des estimations N1 → N2 :
    


<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }

    .dataframe thead th {
        text-align: right;
    }
</style>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>Estimation basée sur les moyennes (ms)</th>
      <th>Estimation basée sur les médianes individuelles (ms)</th>
      <th>Référence article (ms)</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>DD — N2 RA − N1 RA</th>
      <td>74.6</td>
      <td>62.2</td>
      <td>92</td>
    </tr>
    <tr>
      <th>SD — N2 RA − N1 PI</th>
      <td>109.3</td>
      <td>87.2</td>
      <td>104</td>
    </tr>
    <tr>
      <th>SS — N2 NI − N1 PI</th>
      <td>105.3</td>
      <td>95.8</td>
      <td>71</td>
    </tr>
  </tbody>
</table>
</div>


    Sensibilité des estimations N2 → N3 :
    


<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }

    .dataframe thead th {
        text-align: right;
    }
</style>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>Estimation basée sur les moyennes (ms)</th>
      <th>Estimation basée sur les médianes individuelles (ms)</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>DD — N3 mixte − N2 RA</th>
      <td>314.3</td>
      <td>252.0</td>
    </tr>
    <tr>
      <th>SD — N3 mixte − N2 NI</th>
      <td>318.3</td>
      <td>243.5</td>
    </tr>
    <tr>
      <th>SS voyelles — N3 VV − N2 NI</th>
      <td>112.0</td>
      <td>52.2</td>
    </tr>
    <tr>
      <th>SS consonnes — N3 CC − N2 NI</th>
      <td>371.7</td>
      <td>299.5</td>
    </tr>
    <tr>
      <th>SS moyenne des deux catégories</th>
      <td>241.9</td>
      <td>175.8</td>
    </tr>
  </tbody>
</table>
</div>


## 12. Discussion critique du jeu de données et de l'expérience web

### Points forts

- **Les trois niveaux théoriques sont présents.** La tâche conserve la structure centrale de Posner et Mitchell : mêmes paires de lettres, réponse "pareil / différent " et profondeur de classification variable.
- **Les essais sont équilibrés en réponses attendues.** Chaque participant a 24 réponses "pareil " et 24 "différent " par bloc, ce qui limite un biais grossier lié à la fréquence des réponses.
- **Le plan est intra-participant.** Chaque personne réalise les trois niveaux ; on peut donc comparer les niveaux au sein d'un même individu et éviter de confondre entièrement l'effet du niveau avec les différences individuelles de vitesse.
- **Le nombre de participants est supérieur à celui de chaque expérience de lettres de l'article.** Le Tableau 1 de l'article indique généralement quatre participants pour les Expériences I à IV, contre douze dans notre collecte.

### Limites et différences avec le protocole original

1. **Échantillon modeste et peu diversifié.** Douze personnes constituent un effectif encore faible pour généraliser à la population. Les âges observés vont de 20 à 22 ans et les données ne contiennent pas d'autres variables sociodémographiques permettant de caractériser la diversité de l'échantillon. Le fait que l'effectif soit supérieur à celui de chaque expérience originale ne compense pas le petit nombre d'essais et l'absence de répétitions sur plusieurs jours.
2. **Beaucoup moins de répétitions et de pratique.** Le site propose six essais d'entraînement puis 48 essais principaux par niveau, en une seule passation. Dans l'article, les participants s'entraînaient plusieurs jours ; les auteurs indiquent typiquement environ 90 essais par jour et trois à sept jours de pratique avec les lettres. La pratique est importante, car elle peut modifier les temps de réaction.
3. **Les essais ne sont pas les mêmes d'un niveau à l'autre.** Le site génère une nouvelle liste aléatoire pour chaque bloc. Les différences soustractives comparent donc des catégories de stimuli, pas toujours les mêmes paires exactes. Dans l'Expérience II, l'article précise que la même liste standard était utilisée aux niveaux 1 et 2. C'est une différence majeure pour interpréter les estimations de temps entre nœuds.
4. **La composition du niveau 3 est différente.** Le générateur du site produit 12 paires de voyelles, 12 paires de consonnes et 24 paires mixtes. Les paires de voyelles et de consonnes mélangent aléatoirement identité physique, identité du nom et paires de lettres différentes. Dans l'Expérience IV, l'article indique 12 réponses "pareil " au nœud physique, 12 au nœud du nom et 24 au nœud de règle, ainsi que 36 réponses "différent ". Les fréquences et la répartition des sous-types ne sont donc pas identiques.
5. **Un seul bloc par niveau.** Le CSV comprend 48 essais principaux par niveau et par personne. Les analyses par sous-condition reposent parfois sur un nombre encore plus faible d'observations. Par exemple, au niveau 3, les sous-types `pi` et `ni` ne comptent en moyenne que quelques essais corrects par participant ; leurs moyennes individuelles sont donc instables.
6. **Conditions de passation non standardisées.** L'expérience se déroule dans un navigateur, sur des appareils et navigateurs différents. Le code accepte le clavier ou les boutons à l'écran, mais le CSV ne précise pas quel mode de réponse a été utilisé. L'appareil, la latence du navigateur, la taille de l'écran, les distractions et les conditions de passation peuvent influencer les temps.
7. **Ordre des niveaux imparfaitement équilibré dans cet échantillon.** Le code mélange l'ordre des blocs, mais, d'après les horodatages, sept participants sur douze ont effectué les niveaux dans l'ordre 1 → 2 → 3. Un effet de pratique ou de fatigue pourrait donc se confondre partiellement avec l'effet du niveau.
8. **Temps extrêmes et asymétrie.** Vingt essais dépassent 2 000 ms, dont dix-huit au niveau 3. Les moyennes sont sensibles à ces longues latences : les estimations N2–N3 diminuent sensiblement quand on utilise les médianes individuelles. Il est préférable de rapporter les deux mesures plutôt que de supprimer arbitrairement les temps élevés.
9. **Les données ne permettent pas d'identifier tous les facteurs de confusion.** Le CSV ne contient ni mesure de fatigue, ni interruption, ni changement d'onglet, ni méthode de réponse. On ne peut donc pas expliquer précisément les temps très longs ou les erreurs.

### Bilan de la critique

Le site est une bonne **opérationnalisation pédagogique** du paradigme : il rend les trois niveaux faciles à comprendre et permet d'obtenir des mesures de temps de réaction. En revanche, la collecte doit être présentée comme une **adaptation exploratoire**, et non comme une réplication directe de l'article. Les comparaisons les plus solides portent sur la direction générale des effets (ralentissement et augmentation des erreurs au niveau 3, différence entre voyelles et consonnes). Les valeurs absolues des temps et les estimations soustractives dépendent davantage du protocole, du nombre d'essais et de la composition des listes.

## 13. Conclusion générale

Les résultats du site sont globalement compatibles avec l'idée défendue par Posner et Mitchell : les réponses sont plus lentes quand la définition de "pareil " nécessite une classification plus élaborée. L'effet est surtout marqué entre l'identité du nom et l'identité de règle. Le niveau 3 produit aussi davantage d'erreurs, en particulier pour les paires de consonnes.

Pour le passage N1–N2, les trois méthodes soustractives donnent des estimations positives et relativement proches des valeurs de l'article. Pour le passage N2–N3, les estimations fondées sur les moyennes sont plus élevées ; les médianes réduisent cet écart, et l'estimation moyenne SS devient proche de celle de l'Expérience IV. Cette sensibilité souligne l'importance des longues latences et du nombre limité d'essais par condition.

La conclusion la plus prudente est donc que **les données reproduisent qualitativement une hiérarchie des coûts de classification**, mais ne permettent pas de vérifier finement les durées de traitement annoncées dans l'article. Une nouvelle collecte avec davantage de participants, plus d'essais par condition, des listes contrôlées et répétées entre niveaux, ainsi qu'un ordre de blocs strictement contrebalancé permettrait de renforcer la comparaison.

## 14. Références et ressources

- Posner, M. I., & Mitchell, R. F. (1967). Chronometric analysis of classification. *Psychological Review, 74*(5), 392–409. [https://doi.org/10.1037/h0024913](https://doi.org/10.1037/h0024913). Pages particulièrement utiles : pp. 392–393 (objectif et méthode), p. 398 (Tableau 5 : estimations N1–N2), p. 403 (Tableaux 10 et 11 : niveau 3), pp. 407–408 (conclusions et limites de l'interprétation soustractive).
- [Site de l'expérience](https://welkenburg.github.io/projet-hss-p12026/).
- Code du site : [config.js](https://github.com/welkenburg/projet-hss-p12026/blob/main/js/config.js), [utils.js](https://github.com/welkenburg/projet-hss-p12026/blob/main/js/utils.js), [script.js](https://github.com/welkenburg/projet-hss-p12026/blob/main/js/script.js), [DOM.js](https://github.com/welkenburg/projet-hss-p12026/blob/main/js/DOM.js).

---

*Fin du notebook.*
