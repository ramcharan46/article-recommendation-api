# Article Recommendation API — PRO-C142

Serves articles, collects like or dislike feedback, and produces popularity and content-based recommendations. The content model uses bag-of-words features and cosine similarity.

## Setup and usage

Use Python 3 and run commands from the repository root. A virtual environment keeps the project dependencies isolated.

Try `GET /get-article`, `/popular-articles` and `/recommended-articles`, plus `POST /liked-article` and `/unliked-article`. The local CSV seeds the catalog and feedback is held in memory.

```sh
python -m pip install flask pandas numpy scikit-learn
python main.py
```

## Repository contents

- [articles.csv](articles.csv)
- [content_filtering.py](content_filtering.py)
- [demographic_filtering.py](demographic_filtering.py)
- [main.py](main.py)
- [storage.py](storage.py)
