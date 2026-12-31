# Meal Recommender v2

Pick a few dishes you like, get five you will probably like too.

<p align="center">
  <img src="docs/pick.png" alt="Fifty dishes to choose from, three of them checked" width="720">
</p>

<p align="center">
  <img src="docs/result.png" alt="Five recommended dishes" width="420">
</p>

## How it decides

It does not know what is in the food. It looks for people with your taste:

1. The dishes you picked count as a 5 star rating from you.
2. Your ratings are compared with those of 143 other users (**cosine similarity**).
3. Every dish gets a score: what the others gave it, weighted by how similar they are to you.
4. The five best ones you did not pick are your list.

This is called user-based collaborative filtering. The data is about 7,300 ratings in `Data/data.xlsx`, and the whole method is one function in the notebook.

## Run it

```bash
git clone https://github.com/enwsbayar/meal-recommender-v2.git
cd meal-recommender-v2
pip install flask pandas scikit-learn openpyxl jupyter
jupyter notebook foodRecommender.ipynb
```

Choose *Run → Run All Cells*. The browser opens http://127.0.0.1:5000.

<p align="center">
  <img src="docs/home.png" alt="Landing page" width="720">
</p>

The method is the same as in [version 1](https://github.com/enwsbayar/meal-recommender-v1). This version has a real landing page, and world dishes instead of Turkish ones.
