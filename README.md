# Démo en ligne — recommandation multimodale de produits Chanel

Version légère de la plateforme du projet M2 Big Data (Université Paris 8), hébergée
gratuitement sur Streamlit Community Cloud. Une photo, un texte (allemand, français ou anglais)
ou les deux → les 10 produits les plus proches du catalogue Chanel Allemagne (1 428 produits).

Cette démo utilise un seul modèle, **SigLIP 2**, pour l'image, le texte et la recherche combinée,
afin de tenir dans la mémoire offerte. La version complète (Qwen3-VL pour le texte et le mode
combiné, toutes les méthodes comparées) se trouve dans le dépôt principal :
https://github.com/MerouaneRH/chanel-recommandation-multimodale

| Mode | Modèle de la démo | P@10 sous-catégorie |
|---|---|---|
| Image | SigLIP 2 | 0,708 |
| Texte | SigLIP 2 texte | 0,751 (Qwen3-VL dans la version complète : 0,767) |
| Image + texte | fusion SigLIP 2 image + texte | — |

La première requête après une mise en veille prend une à deux minutes (chargement du modèle),
les suivantes quelques secondes.

Lancer en local :

```bash
pip install -r requirements.txt
streamlit run app/app.py
```
