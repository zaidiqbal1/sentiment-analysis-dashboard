# Sentiment Analysis Dashboard

An interactive Streamlit dashboard for analyzing the sentiment of movie reviews using [TextBlob](https://textblob.readthedocs.io/).  
The app visualizes sentiment distribution, generates word clouds, and allows users to analyze their own reviews in real time.

---

## Features
- 📊 **Sentiment Distribution** bar chart
- 📝 **Interactive Input** for real-time review analysis
- ☁️ **Word Clouds** for positive, negative, and neutral reviews
- 🖥️ **User-Friendly Dashboard** built with Streamlit

---

## Dataset
The app expects a CSV file (`movie_reviews.csv`) with at least one column:
- `review` – text of the movie review.

Update the dataset path in the code:
```python
df = pd.read_csv('path/to/movie_reviews.csv')
