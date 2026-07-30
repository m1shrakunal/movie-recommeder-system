# 🎬 Movie Recommender System

![Python](https://img.shields.io/badge/Python-3.11-blue)
![Streamlit](https://img.shields.io/badge/Streamlit-Web_App-red)
![Scikit-Learn](https://img.shields.io/badge/Scikit--Learn-ML-orange)
![Pandas](https://img.shields.io/badge/Pandas-Data_Analysis-purple)
![Render](https://img.shields.io/badge/Deployed_on-Render-green)
![Git LFS](https://img.shields.io/badge/Git-LFS-blue)

A **Content-Based Movie Recommendation System** built using **Python**, **Machine Learning**, and **Streamlit**. The application recommends movies similar to the selected movie by analyzing textual features such as genres, keywords, cast, director, and movie overview.

---

## 🚀 Live Demo

**Application:**  
 https://movie-recommeder-system-1-vztw.onrender.com

---

## 📌 Project Overview

This project recommends movies based on their content instead of user ratings.

The recommendation engine combines multiple movie attributes including:

- Movie Overview
- Genres
- Keywords
- Top 3 Cast Members
- Director

These features are converted into text vectors using **CountVectorizer**, and **Cosine Similarity** is used to identify similar movies.

Movie posters are fetched dynamically using the **OMDb API**.

---

# ✨ Features

- Content-Based Recommendation System
- Movie Poster Fetching using OMDb API
- Interactive Streamlit Interface
- Fast Recommendation Generation
- Cosine Similarity Based Matching
- Clean and Simple UI
- Deployed on Render

---

# 🛠 Tech Stack

### Programming Language

- Python

### Libraries

- Pandas
- NumPy
- Scikit-learn
- Streamlit
- Requests
- Pickle
- NLTK
- Python-dotenv

### Machine Learning

- CountVectorizer
- Cosine Similarity

### Deployment

- Render

### Version Control

- Git
- Git LFS

---

# 📂 Project Structure

```
movie-recommeder-system/
│
├── app.py
├── Recommended_system.ipynb
├── requirements.txt
├── movie_dict.pkl
├── similarity.pkl
├── tmdb_5000_movies.csv
├── tmdb_5000_credits.csv
├── README.md
└── .gitignore
```

---

# 📊 Dataset

Dataset used:

**TMDB 5000 Movie Dataset**

Files:

- tmdb_5000_movies.csv
- tmdb_5000_credits.csv

Approximately **4800+ movies** are included in the dataset.

---

# ⚙️ Data Preprocessing

The following preprocessing steps were performed:

- Merged Movies and Credits datasets
- Removed missing values
- Selected important columns
- Extracted:
  - Genres
  - Keywords
  - Top 3 Cast Members
  - Director
- Combined all important information into a single Tags column
- Converted text to lowercase
- Applied Porter Stemming
- Removed stop words

---

# 🧠 Machine Learning Workflow

```
TMDB Dataset
        │
        ▼
Data Cleaning
        │
        ▼
Feature Engineering
        │
        ▼
Text Preprocessing
        │
        ▼
CountVectorizer
        │
        ▼
Cosine Similarity Matrix
        │
        ▼
Movie Recommendation
```

---

# ⚡ How Recommendation Works

1. User selects a movie.
2. The movie is converted into a vector representation.
3. Cosine Similarity compares it with all movies.
4. Top 5 most similar movies are selected.
5. Posters are fetched using the OMDb API.
6. Recommendations are displayed on the Streamlit interface.

---

# ▶️ Installation

Clone the repository

```bash
git clone https://github.com/m1shrakunal/movie-recommeder-system.git
```

Move into the project

```bash
cd movie-recommeder-system
```

Install dependencies

```bash
pip install -r requirements.txt
```

Create a `.env` file

```env
OMDB_API_KEY=YOUR_API_KEY
```

Run the application

```bash
streamlit run app.py
```

---

# 📸 Application

The application allows users to:

- Select a movie
- Generate Top 5 recommendations
- View movie posters
- Explore similar movies instantly

---

# 🔮 Future Improvements

- Hybrid Recommendation System
- Better Poster API Integration
- Remove Duplicate Recommendations
- Add Movie Ratings
- Search Autocomplete
- User Authentication
- Favorites / Watchlist

---

# 👨‍💻 Author

**Kunal Mishra**

GitHub:
https://github.com/m1shrakunal

---

## ⭐ If you like this project, don't forget to star the repository.
