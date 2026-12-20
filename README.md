<div id="top" align="center">

  <img src="./assets/banner.svg" alt="Movie Recommender System Banner" width="100%" />

  <br/><br/>

  <a href="https://movie-recommeder-system-1-vztw.onrender.com">
    <img src="https://img.shields.io/badge/LIVE_DEMO-Launch_App-e11d48?style=for-the-badge&logo=render&logoColor=white" alt="Live Demo on Render" />
  </a>
  <a href="#-installation--local-setup">
    <img src="https://img.shields.io/badge/QUICK_START-Run_Locally-0284c7?style=for-the-badge&logo=streamlit&logoColor=white" alt="Run Locally" />
  </a>
  <a href="#-verified-model-outputs">
    <img src="https://img.shields.io/badge/MODEL_OUTPUTS-View_Charts-f59e0b?style=for-the-badge&logo=plotly&logoColor=white" alt="Model Outputs" />
  </a>
  <a href="https://github.com/m1shrakunal/movie-recommeder-system/stargazers">
    <img src="https://img.shields.io/github/stars/m1shrakunal/movie-recommeder-system?style=for-the-badge&color=10b981&logo=github" alt="GitHub Stars" />
  </a>

  <br/><br/>

  ![Python](https://img.shields.io/badge/Python-3.11%2B-3776AB?style=flat-square&logo=python&logoColor=white)
  ![Streamlit](https://img.shields.io/badge/Streamlit-1.59.2-FF4B4B?style=flat-square&logo=streamlit&logoColor=white)
  ![Scikit-Learn](https://img.shields.io/badge/Scikit--Learn-CountVectorizer_%26_Cosine-F7931E?style=flat-square&logo=scikitlearn&logoColor=white)
  ![Pandas](https://img.shields.io/badge/Pandas-3.0.3-150458?style=flat-square&logo=pandas&logoColor=white)
  ![NumPy](https://img.shields.io/badge/NumPy-2.5.1-013243?style=flat-square&logo=numpy&logoColor=white)
  ![NLTK](https://img.shields.io/badge/NLTK-PorterStemmer-10b981?style=flat-square)
  ![OMDb API](https://img.shields.io/badge/OMDb_API-Dynamic_Posters-f59e0b?style=flat-square)
  ![Git LFS](https://img.shields.io/badge/Git_LFS-232.74_MB-F05032?style=flat-square&logo=gitlfs&logoColor=white)
  ![Render](https://img.shields.io/badge/Hosted_on-Render-46E3B7?style=flat-square&logo=render&logoColor=0f172a)

  <br/>

  <p>
    A <b>Content-Based Movie Recommendation System</b> built using <b>Python</b>, <b>Machine Learning</b>, and <b>Streamlit</b>.<br/>
    Recommends similar movies by analyzing textual metadata — <i>genres, keywords, top 3 cast members, director, and movie overview</i> — with live poster fetching via the <b>OMDb API</b>.
  </p>

  <p>
    <a href="#-project-overview">Overview</a> &nbsp;·&nbsp;
    <a href="#-features">Features</a> &nbsp;·&nbsp;
    <a href="#-dataset--preprocessing-analytics">Analytics</a> &nbsp;·&nbsp;
    <a href="#-architecture--ml-workflow">Architecture</a> &nbsp;·&nbsp;
    <a href="#-verified-model-outputs">Model Outputs</a> &nbsp;·&nbsp;
    <a href="#-tech-stack">Tech Stack</a> &nbsp;·&nbsp;
    <a href="#-installation--local-setup">Installation</a> &nbsp;·&nbsp;
    <a href="#-roadmap--future-improvements">Roadmap</a>
  </p>

</div>

---

## 📊 At a Glance

<div align="center">

| 🎬 Movies Indexed | 🔤 Text Features | 🧮 Pairwise Scores | 🎯 Top Matches | 💾 Git LFS Assets | 🌐 Deployment |
| :---: | :---: | :---: | :---: | :---: | :---: |
| **`4,806`** | **`5,000`** | **`23,097,636`** | **`Top 5`** | **`232.74 MB`** | **[Live on Render](https://movie-recommeder-system-1-vztw.onrender.com)** |
| <sub>From `4,809` merged rows</sub> | <sub>`CountVectorizer` cap</sub> | <sub>`4,806 × 4,806` float64</sub> | <sub>Instant lookup `[1:6]`</sub> | <sub>`*.csv` & `*.pkl` (4 files)</sub> | <sub>OMDb poster API</sub> |

</div>

> [!NOTE]
> **Live Demo:** **[https://movie-recommeder-system-1-vztw.onrender.com](https://movie-recommeder-system-1-vztw.onrender.com)**
> *(Free Render instances may take a few seconds to wake up after idling.)*

---

## 📌 Project Overview

This project recommends movies based on **their content** rather than user ratings or watch history. Every movie is represented as a single rich text profile (`tags`) combining five core metadata signals:

| # | Signal | Extraction Rule | Why It Matters |
| :---: | :--- | :--- | :--- |
| `01` | **Movie Overview** | Tokenized plot summary (`overview.split()`) | Captures storyline, themes, and setting |
| `02` | **Genres** | All genre names parsed via `ast.literal_eval` | Groups films sharing mood & category |
| `03` | **Keywords** | All keyword tags parsed via `ast.literal_eval` | Matches specific tropes, eras, and concepts |
| `04` | **Top 3 Cast Members** | First `3` billed actors (`counter != 3`) | Links films starring the same leads |
| `05` | **Director** | First crew entry where `job == 'Director'` | Connects distinctive filmmaking styles |

These combined attributes are transformed into numeric text vectors using **`CountVectorizer(max_features=5000, stop_words='english')`**, and **`Cosine Similarity`** measures how closely every pair of movies aligns in 5,000-dimensional tag space. Movie posters are fetched dynamically using the **OMDb API**.

---

## ✨ Features

<table width="100%">
  <tr>
    <td width="50%" valign="top">
      <b>🎯 Content-Based Recommendation System</b><br/>
      Matches films using plot, genres, keywords, top 3 cast, and director — no user rating history required.
    </td>
    <td width="50%" valign="top">
      <b>🖼️ Dynamic Poster Fetching (OMDb API)</b><br/>
      Fetches real movie posters on demand via <code>OMDB_API_KEY</code> with a clean placeholder fallback on errors.
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <b>🖥️ Interactive Streamlit Interface</b><br/>
      Simple movie selector dropdown and instant 5-column poster showcase built with Streamlit.
    </td>
    <td width="50%" valign="top">
      <b>⚡ Fast Recommendation Generation</b><br/>
      Precomputed <code>similarity.pkl</code> matrix enables instant row lookups with zero online model training.
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <b>📐 Cosine Similarity Based Matching</b><br/>
      Compares normalized 5,000-term bag-of-words vectors across all <code>4,806</code> movies mathematically.
    </td>
    <td width="50%" valign="top">
      <b>🧼 Clean, Simple UI &amp; Cloud Deployment</b><br/>
      Minimal, distraction-free experience deployed live on <b>Render</b> with secrets managed via <code>.env</code>.
    </td>
  </tr>
</table>

---

## 📊 Dataset & Preprocessing Analytics

Built on the **TMDB 5000 Movie Dataset** (`tmdb_5000_movies.csv` + `tmdb_5000_credits.csv`), which yields **`4,809` rows × `23` columns** after merging on `title` and **`4,806` clean movies** after dropping `3` missing overviews.

<div align="center">
  <img src="./assets/pipeline_analytics.svg" alt="Dataset and Preprocessing Analytics Chart" width="100%" />
</div>

### Preprocessing Pipeline Summary

| Step | Operation | Notebook Transform | Resulting State |
| :---: | :--- | :--- | :--- |
| `1` | **Merge Datasets** | `movies.merge(credits, on='title')` | `4,809` rows × `23` cols (`864.2+ KB`) |
| `2` | **Select Columns** | Keep `movie_id`, `title`, `overview`, `genres`, `keywords`, `cast`, `crew` | `4,809` rows × `7` cols |
| `3` | **Remove Missing Values** | `movie.dropna(inplace=True)` (drops `3` null `overview` rows; `0` duplicates) | **`4,806` rows × `7` cols** |
| `4` | **Parse JSON Metadata** | Extract all `genres` & `keywords`, **Top 3 `cast`**, and **Director** from `crew` | Structured Python lists |
| `5` | **Remove Internal Spaces** | `i.replace(" ", "")` on genres, keywords, cast & crew (prevents token splitting) | Unique entity tokens (e.g. `JamesCameron`) |
| `6` | **Build `tags` Column** | `overview + genres + keywords + cast + crew` → `" ".join(x)` | `4,806` rows × `3` cols (`movie_id`, `title`, `tags`) |
| `7` | **Lowercase Text** | `new_df['tags'].apply(lambda x: x.lower())` | Case-normalized text |
| `8` | **Porter Stemming** | `PorterStemmer().stem(token)` on each word via NLTK | Normalized root stems |
| `9` | **Vectorize & Stop Words** | `CountVectorizer(max_features=5000, stop_words='english')` | **`(4,806, 5,000)`** count matrix |
| `10` | **Pairwise Similarity** | `cosine_similarity(vectors)` | **`(4,806, 4,806)`** similarity matrix |

### Raw Merged Column Completeness (`movie.info()`, `n = 4,809`)

| Column | Non-Null Count | Missing Count | Completeness | Status in Model |
| :--- | ---: | ---: | :---: | :--- |
| `18` Columns *(incl. `title`, `genres`, `keywords`, `cast`, `crew`, `movie_id`)* | `4,809` | `0` | `██████████ 100.00%` | 6 kept · 12 dropped |
| `release_date` | `4,808` | `1` | `██████████ 99.98%` | Dropped |
| `runtime` | `4,807` | `2` | `██████████ 99.96%` | Dropped |
| **`overview`** | `4,806` | **`3`** | `██████████ 99.94%` | **Kept** *(3 null rows dropped)* |
| `tagline` | `3,965` | `844` | `████████░░ 82.45%` | Dropped |
| `homepage` | `1,713` | `3,096` | `████░░░░░░ 35.62%` | Dropped |

<details>
<summary><b>🔬 See Real Row Transformation Example: <code>Avatar</code> (<code>movie_id = 19995</code>)</b></summary>

<br/>

Exact outputs captured from `Recommanded_system.ipynb`:

| Stage | Actual Value for `Avatar` |
| :--- | :--- |
| **Raw `genres`** | `'[{"id": 28, "name": "Action"}, {"id": 12, "name": "Adventure"}, {"id": 14, "name": "Fantasy"}, {"id": 878, "name": "Science Fiction"}]'` |
| **Parsed `genres`** | `['Action', 'Adventure', 'Fantasy', 'Science Fiction']` |
| **Parsed `cast` (Top 3)** | `['Sam Worthington', 'Zoe Saldana', 'Sigourney Weaver']` |
| **Parsed `crew` (Director)** | `['James Cameron']` |
| **Space-Stripped Tokens** | `genres`: `[Action, Adventure, Fantasy, ScienceFiction]` · `cast`: `[SamWorthington, ZoeSaldana, SigourneyWeaver]` · `crew`: `[JamesCameron]` |
| **Final Stemmed `tags[0]`** | `in the 22nd century, a parapleg marin is dispatch to the moon pandora on a uniqu mission, but becom torn between follow order and protect an alien civilization. action adventur fantasi sciencefict cultureclash futur spacewar spacecoloni societi spacetravel futurist romanc space alien tribe alienplanet cgi marin soldier battl loveaffair antiwar powerrel mindandsoul 3d samworthington zoesaldana sigourneyweav jamescameron` |

</details>

---

## 🧠 Architecture & ML Workflow

The system separates **offline training** (run once in `Recommanded_system.ipynb`) from **live inference** (served instantaneously by `app.py` on Render).

<div align="center">
  <img src="./assets/ml_workflow.svg" alt="End-to-End Architecture and ML Pipeline" width="100%" />
</div>

### Live Request Flow (`app.py`)

```mermaid
sequenceDiagram
    actor User
    participant UI as Streamlit UI (app.py)
    participant Matrix as Precomputed Artifacts (.pkl)
    participant OMDb as OMDb API

    User->>UI: Selects movie & clicks "Recommend"
    UI->>Matrix: Look up movie_index in movies DataFrame
    Matrix-->>UI: Row distances from similarity[movie_index]
    UI->>UI: Sort descending & slice indices [1:6] (Top 5)
    loop For each of the 5 recommended titles
        UI->>OMDb: GET /?t={title}&apikey={OMDB_API_KEY}
        alt Response == "True"
            OMDb-->>UI: Return Poster URL
        else Missing / Error
            OMDb-->>UI: Fallback 300×450 placeholder URL
        end
    end
    UI-->>User: Render 5-column layout (title + poster)
```

### How Recommendation Works

| Step | Action | Implementation Detail |
| :---: | :--- | :--- |
| `1` | **Select Movie** | User chooses a title from `st.selectbox("Select a Movie", movies['title'].values)` |
| `2` | **Vector Lookup** | Maps title to its row index in the precomputed `4,806 × 5,000` feature space |
| `3` | **Cosine Comparison** | Retrieves the precomputed similarity vector comparing the movie against all `4,806` films |
| `4` | **Top 5 Ranking** | Sorts `(index, score)` pairs descending and takes `[1:6]` to exclude the movie itself |
| `5` | **Poster Fetching** | Calls `http://www.omdbapi.com/?t={title}&apikey={api_key}` for each match |
| `6` | **Streamlit Rendering** | Displays titles and posters side-by-side across `st.columns(5)` |

<details>
<summary><b>📄 View Core Recommendation Logic (<code>app.py</code>)</b></summary>

```python
def recommend(movie):
    movie_index = movies[movies['title'] == movie].index[0]

    distances = similarity[movie_index]
    movies_list = sorted(
        list(enumerate(distances)),
        reverse=True,
        key=lambda x: x[1]
    )[1:6]

    recommended_movies = []
    recommended_movies_posters = []

    for i in movies_list:
        title = movies.iloc[i[0]].title
        recommended_movies.append(title)
        recommended_movies_posters.append(fetch_poster(title))

    return recommended_movies, recommended_movies_posters
```

</details>

---

## 🎯 Verified Model Outputs

All values below are captured **directly from the saved outputs in `Recommanded_system.ipynb`** — zero fabricated benchmarks.

<div align="center">
  <img src="./assets/similarity_results.svg" alt="Verified Model Outputs and Cosine Similarity Scores" width="100%" />
</div>

<table width="100%">
  <tr>
    <td width="50%" valign="top">
      <h4 align="center">📐 Top-5 Similarity Scores — <code>Avatar</code> (Index <code>0</code>)</h4>
      <table width="100%">
        <thead>
          <tr>
            <th align="center">Rank</th>
            <th align="left">Movie Index</th>
            <th align="right">Cosine Score</th>
          </tr>
        </thead>
        <tbody>
          <tr><td align="center">🥇</td><td><code>Index 1214</code></td><td align="right"><b><code>0.2868</code></b></td></tr>
          <tr><td align="center">🥈</td><td><code>Index 2405</code></td><td align="right"><code>0.2690</code></td></tr>
          <tr><td align="center">🥉</td><td><code>Index 3728</code></td><td align="right"><code>0.2605</code></td></tr>
          <tr><td align="center"><code>#4</code></td><td><code>Index 507</code></td><td align="right"><code>0.2556</code></td></tr>
          <tr><td align="center"><code>#5</code></td><td><code>Index 539</code></td><td align="right"><code>0.2504</code></td></tr>
        </tbody>
      </table>
      <sub><i>Source: notebook cell 53. Titles require checking out <code>movie_dict.pkl</code> via Git LFS.</i></sub>
    </td>
    <td width="50%" valign="top">
      <h4 align="center">🎬 Sample Output — <code>recommend('Batman Begins')</code></h4>
      <table width="100%">
        <thead>
          <tr>
            <th align="center">Rank</th>
            <th align="left">Recommended Title</th>
            <th align="center">Note</th>
          </tr>
        </thead>
        <tbody>
          <tr><td align="center">🥇</td><td><b>The Dark Knight</b></td><td align="center">✅ Match</td></tr>
          <tr><td align="center">🥈</td><td><b>Batman</b></td><td align="center">✅ Match</td></tr>
          <tr><td align="center">🥉</td><td><b>Batman</b></td><td align="center">⚠️ Duplicate</td></tr>
          <tr><td align="center"><code>#4</code></td><td><b>The Dark Knight Rises</b></td><td align="center">✅ Match</td></tr>
          <tr><td align="center"><code>#5</code></td><td><b>10th &amp; Wolf</b></td><td align="center">✅ Match</td></tr>
        </tbody>
      </table>
      <sub><i>Source: notebook cell 55. Duplicate <code>Batman</code> title motivates the deduplication roadmap item.</i></sub>
    </td>
  </tr>
</table>

---

## 💾 Dataset & Git LFS Storage Breakdown

Large data files (`*.csv`) and serialized model artifacts (`*.pkl`) are tracked via **Git LFS** (`.gitattributes`), totaling **`232.74 MB`** (`221.95 MiB`, `232,740,831` bytes) across 4 files.

<div align="center">
  <img src="./assets/storage_breakdown.svg" alt="Git LFS Artifact Storage Breakdown" width="100%" />
</div>

| File | Storage | Exact Size | Share Bar | Share | Role |
| :--- | :---: | ---: | :--- | ---: | :--- |
| `similarity.pkl` | `Git LFS` | `184.78 MB` | `████████████████░░░░` | `79.4%` | Precomputed `4,806 × 4,806` float64 cosine matrix |
| `tmdb_5000_credits.csv` | `Git LFS` | `40.04 MB` | `███░░░░░░░░░░░░░░░░░` | `17.2%` | Raw cast & crew JSON metadata |
| `tmdb_5000_movies.csv` | `Git LFS` | `5.70 MB` | `█░░░░░░░░░░░░░░░░░░░` | `2.4%` | Raw movie overviews, genres & keywords |
| `movie_dict.pkl` | `Git LFS` | `2.22 MB` | `░░░░░░░░░░░░░░░░░░░░` | `1.0%` | Serialized `{movie_id, title, tags}` dict |
| `Recommanded_system.ipynb` | `Git` | `68.05 KB` | — | `<0.1%` | Full preprocessing, vectorization & export notebook |
| `README.md` | `Git` | — | — | `<0.1%` | Project documentation & visual analytics |
| `app.py` | `Git` | `2.23 KB` | — | `<0.1%` | Streamlit web application & OMDb poster client |
| `requirements.txt` | `Git` | `1.70 KB` | — | `<0.1%` | Pinned runtime dependencies (`46` packages) |
| `.gitattributes` | `Git` | `84 B` | — | `<0.1%` | Git LFS tracking rules (`*.csv`, `*.pkl`) |
| `.gitignore` | `Git` | `4 B` | — | `<0.1%` | Excludes `.env` secrets |

---

## 🛠️ Tech Stack

| Category | Technologies |
| :--- | :--- |
| **Language** | ![Python](https://img.shields.io/badge/Python-3.11%2B-3776AB?style=flat-square&logo=python&logoColor=white) <sub>*(Notebook kernel: `3.13.9`)*</sub> |
| **Data & Numerics** | ![Pandas](https://img.shields.io/badge/Pandas-3.0.3-150458?style=flat-square&logo=pandas&logoColor=white) ![NumPy](https://img.shields.io/badge/NumPy-2.5.1-013243?style=flat-square&logo=numpy&logoColor=white) |
| **Machine Learning & NLP** | ![Scikit-Learn](https://img.shields.io/badge/Scikit--Learn-CountVectorizer-F7931E?style=flat-square&logo=scikitlearn&logoColor=white) ![Cosine](https://img.shields.io/badge/Metric-Cosine_Similarity-e11d48?style=flat-square) ![NLTK](https://img.shields.io/badge/NLTK-Porter_Stemmer-10b981?style=flat-square) |
| **Web App & APIs** | ![Streamlit](https://img.shields.io/badge/Streamlit-1.59.2-FF4B4B?style=flat-square&logo=streamlit&logoColor=white) ![Requests](https://img.shields.io/badge/Requests-2.34.2-2C5BB4?style=flat-square) ![OMDb](https://img.shields.io/badge/OMDb_API-Posters-f59e0b?style=flat-square) |
| **Config & Serialization** | ![Dotenv](https://img.shields.io/badge/python--dotenv-1.2.2-ECD53F?style=flat-square&logo=dotenv&logoColor=black) ![Pickle](https://img.shields.io/badge/Pickle-Model_Artifacts-64748b?style=flat-square) |
| **Deployment & VCS** | ![Render](https://img.shields.io/badge/Render-Cloud_Hosting-46E3B7?style=flat-square&logo=render&logoColor=0f172a) ![Git](https://img.shields.io/badge/Git-VCS-F05032?style=flat-square&logo=git&logoColor=white) ![Git LFS](https://img.shields.io/badge/Git_LFS-Large_Assets-334155?style=flat-square&logo=gitlfs&logoColor=white) |

> [!TIP]
> `scikit-learn` and `nltk` are used during **offline training** in `Recommanded_system.ipynb`. They are intentionally omitted from `requirements.txt`, which pins the lightweight **Streamlit runtime** environment for deployment.

<details>
<summary><b>📦 Key Pinned Versions (<code>requirements.txt</code>)</b></summary>

<br/>

| Package | Version | Purpose |
| :--- | :---: | :--- |
| `streamlit` | `1.59.2` | Interactive web UI |
| `pandas` | `3.0.3` | DataFrame loading & title lookup |
| `numpy` | `2.5.1` | Similarity array backing store |
| `requests` | `2.34.2` | OMDb API HTTP poster requests |
| `python-dotenv` | `1.2.2` | Loads `OMDB_API_KEY` from `.env` |
| `pillow` | `12.3.0` | Image rendering support |
| `pyarrow` | `24.0.0` | Fast columnar serialization |
| `altair` | `6.2.2` | Streamlit charting dependency |
| `uvicorn` / `starlette` | `0.51.0` / `1.3.1` | ASGI server stack |

*(`requirements.txt` pins `46` packages total.)*

</details>

---

## 📂 Project Structure

```text
movie-recommeder-system/
├── assets/
│   ├── banner.svg                # Cinema hero banner & vector constellation
│   ├── pipeline_analytics.svg    # Pipeline funnel & column completeness chart
│   ├── ml_workflow.svg           # Offline training + live serving architecture
│   ├── similarity_results.svg    # Verified notebook scores & sample output
│   └── storage_breakdown.svg     # Git LFS artifact sizes & matrix memory proof
├── app.py                        # Streamlit web application & OMDb poster client
├── Recommanded_system.ipynb      # Data cleaning, NLP stemming & model build notebook
├── requirements.txt              # Pinned runtime dependencies (46 packages)
├── movie_dict.pkl                # Serialized movie dictionary      [Git LFS · 2.22 MB]
├── similarity.pkl                # 4,806×4,806 similarity matrix    [Git LFS · 184.78 MB]
├── tmdb_5000_movies.csv          # Raw TMDB movies dataset          [Git LFS · 5.70 MB]
├── tmdb_5000_credits.csv         # Raw TMDB credits dataset         [Git LFS · 40.04 MB]
├── .gitattributes                # Git LFS tracking configuration
├── .gitignore                    # Ignores .env secrets
└── README.md                     # Project documentation
```

---

## ▶️ Installation & Local Setup

### 1. Clone the repository
```bash
git clone https://github.com/m1shrakunal/movie-recommeder-system.git
cd movie-recommeder-system
```

> [!IMPORTANT]
> Because `*.csv` and `*.pkl` files are stored in **Git LFS**, make sure [Git LFS](https://git-lfs.com) is installed and run `git lfs pull` if the cloned `.pkl` files appear as small pointer files (~132 bytes).

### 2. Install dependencies
```bash
pip install -r requirements.txt
```

### 3. Configure environment variables
Create a `.env` file in the project root with your [OMDb API](https://www.omdbapi.com/apikey.aspx) key:
```env
OMDB_API_KEY=YOUR_API_KEY
```

### 4. Launch the Streamlit application
```bash
streamlit run app.py
```

### 5. *(Optional)* Re-run the training notebook
If you want to regenerate `movie_dict.pkl` and `similarity.pkl` from the CSVs, install `scikit-learn`, `nltk`, and `jupyter`, then run `Recommanded_system.ipynb`.

---

## 📸 Application

The live Streamlit app allows users to:

| Feature | Description |
| :--- | :--- |
| 🔎 **Select a Movie** | Pick any of the `4,806` indexed TMDB movies from the dropdown selector |
| 🎯 **Generate Top 5 Recommendations** | Click **Recommend** to compute the closest matches instantaneously |
| 🖼️ **View Movie Posters** | Posters are fetched dynamically via the OMDb API in a clean 5-column grid |
| ⚡ **Explore Similar Movies Instantly** | Precomputed cosine matrix removes waiting time for repeat queries |

<div align="center">
  <br/>
  <a href="https://movie-recommeder-system-1-vztw.onrender.com">
    <img src="https://img.shields.io/badge/TRY_IT_LIVE-movie--recommeder--system-e11d48?style=for-the-badge&logo=render&logoColor=white" alt="Try Live App" />
  </a>
</div>

---

## 🔮 Roadmap & Future Improvements

| Status | Planned Improvement | Category | Motivation |
| :---: | :--- | :---: | :--- |
| ⬜ | **Hybrid Recommendation System** | `ML` | Combine content tags with collaborative / rating signals |
| ⬜ | **Better Poster API Integration** | `API` | Higher reliability & HD artwork (e.g. TMDB API / caching) |
| ⬜ | **Remove Duplicate Recommendations** | `Data Quality` | Prevents repeated titles like `Batman` in `Batman Begins` output |
| ⬜ | **Add Movie Ratings** | `UI / UX` | Show `vote_average` / IMDb scores alongside each recommendation |
| ⬜ | **Search Autocomplete** | `UI / UX` | Faster movie discovery across `4,806` titles |
| ⬜ | **User Authentication** | `Platform` | Personalize experience with user profiles |
| ⬜ | **Favorites / Watchlist** | `Feature` | Let users bookmark recommended films for later |

---

## 👨‍💻 Author

<div align="center">

**Kunal Mishra**

[![GitHub Profile](https://img.shields.io/badge/GitHub-m1shrakunal-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/m1shrakunal)
[![Live App](https://img.shields.io/badge/Live_Demo-Render-e11d48?style=for-the-badge&logo=render&logoColor=white)](https://movie-recommeder-system-1-vztw.onrender.com)

<br/>

### ⭐ If you like this project, don't forget to star the repository!

<sub><a href="#top">↑ Back to Top</a></sub>

</div>
