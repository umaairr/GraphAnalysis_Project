# GraphAnalysis_Project


Dataset drive link: https://drive.google.com/drive/folders/17kwnFT-uHxlcKx_P_zbHRPxb5adwg2mO?usp=sharing

Research Question:

"Do different emotional expressions produce different body movement coordination networks?"

In simple terms:

When someone expresses happiness, sadness or anger, do their body parts work together differently?


For example:
- Does the relationship between the head and shoulders change?
- Do the arms and upper body form stronger movement relationships?
- Does the overall network become more or less interconnected?
- Do different emotions produce different network communities?


the dataset contains performed emotional expressions. 
conclusions should concern differences between these recorded expressions, not claim to detect someone's true psychological state.


Metrics we can investigate:

Metrics					What we could investigate

Density					Which emotional expression has a more connected network?
Degree centrality			Which body parts have the most direct connections?
Strength				Which body parts have the strongest overall relationships?
Thresholding				How does the network change when weak correlations are removed?
Clustering coefficient			Which body parts form tightly interconnected groups?
Betweenness centrality			Which body parts act as intermediaries?
Community detection			Which groups of body parts move together?
Weighted vs. binary networks		How does retaining correlation strength change the results?


## Repository structure

```
.
├── Graph_analysis_body_emotion_netwok_project.ipynb   # Steps 1-5: inspection, integration, zero-coordinate diagnosis
├── Steps_6-10_coordination_networks.ipynb             # Steps 6-10: networks, metrics, statistics, robustness
├── results/network/                                   # Figures and tables exported by Steps 6-10
├── requirements.txt
└── README.md
```

The data are **not** stored in the repository. They stay in the shared Google Drive folder linked above.

## How to run

1. Add a shortcut to the shared Drive folder in your own Drive so that it appears at
   `MyDrive/GraphAnalysis-M2-DigiMove/FinalProject/DataSet_researchQuestion/`.
2. Open the notebooks in Colab (badge at the top of each notebook), in order:
   - `Graph_analysis_body_emotion_netwok_project.ipynb` writes the integrated tables to `Integrated_Data/` on Drive.
   - `Steps_6-10_coordination_networks.ipynb` reads them and writes its outputs to `Network_Results/` on Drive.
3. Copy the figures and small CSV tables you want to keep from `Network_Results/` to `results/network/` and commit them.

To run outside Colab, set the environment variable `GA_ROOT` to your local copy of `DataSet_researchQuestion/` and install `requirements.txt`.

## Pipeline (Steps 6-10)

| Step | What it does |
|---|---|
| 6 | One 19×19 correlation matrix per recording: hips-relative speed of each landmark, (0,0,0) frames masked as missing (no imputation). |
| 7 | Group network per emotion (Fisher-z mean per performer, then across the 29 performers). |
| 8 | Metrics: density, degree, strength, clustering, betweenness, Louvain communities, weighted and thresholded (absolute and proportional) networks. |
| 9 | Statistics on performer-level means: Friedman across the 7 emotions, Wilcoxon post-hoc on happy / sad / angry / neutral with Holm correction. |
| 10 | Robustness: threshold sweep, weighted vs binary, skeleton adjacency, 19 vs 17 landmarks, high observer-agreement recordings only. |

Main analysis: 17 landmarks (feet excluded, as recommended by the Steps 1-5 diagnosis), 3945 usable recordings.

## Preliminary results

- Happy expressions give the least interconnected networks (density at r > 0.5: 0.35), sad, surprised and fearful the most (sad 0.49). Holds with 19 landmarks and with well-recognised recordings only.
- Head–shoulder coupling is strong for every expression (r ≈ 0.76–0.86) and differs little between happy, sad and angry.
- Arms–upper trunk coupling shows the clearest difference (happy r = 0.39, sad r = 0.51).
- The three communities (trunk + head + upper arms / hips + legs / forearms + hands) are the same for every expression.
- **Limitation:** happy recordings move the most and sad the least, so part of the connectivity difference may reflect the amount of movement. Not yet controlled.

Conclusions concern differences between performed, recorded expressions, not the performers' felt emotions.
