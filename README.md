# Semantic-Recipe-Search-Engine
Find recipes by flavor profile and cooking style — not just ingredients — using Sentence Transformers and cosine similarity
# 🍳 Find Recipes by How They Taste, Not Just What's In Them
### Semantic Recipe Recommendation Engine using SentenceTransformers

> *Type "something warm and comforting with garlic" — and actually get it.*

**Author:** Tariro Kureva | BAN 629-21

---

## 💡 The Problem with Ingredient-Based Search
Food Network's current recommendation system matches recipes by main ingredient. Search "chicken" and you get every chicken recipe — whether it's a Thai curry or a plain roast. The system has no idea what *kind* of chicken dish you're in the mood for.

This project builds a smarter system that understands **flavor profiles, preparation styles and culinary context** — not just ingredient lists.

---

## 💥 Key Stats

| Stat | Value |
|------|-------|
| 📦 Dataset | RecipeNLG (Kaggle) |
| 🍽️ Recipes analyzed | 1,000 (sampled) |
| 🧠 Model | SentenceTransformer `all-MiniLM-L6-v2` |
| 🔤 Text combined | Title + Ingredients + Directions |
| 📐 Similarity metric | Cosine similarity |
| 🎯 Use case | Food Network recipe recommendation engine |
| 🔍 Search type | Natural language query → Top 5 recipes |

---

## 🔍 How It Works

```
User types: "something warm and comforting with garlic and herbs"
        ↓
Query converted to embedding (SentenceTransformer)
        ↓
Cosine similarity calculated against 1,000 recipe embeddings
        ↓
Top 5 most semantically similar recipes returned
        ↓
Ingredient overlap analysis on top result
(finds recipes sharing the most core components)
```

---

## 🛠️ Full Pipeline

```
RecipeNLG Dataset (Kaggle)
        ↓
Load & Clean
(drop nulls, sample 1,000 rows)
        ↓
Text Combination
Title + Ingredients + Directions → single text block
        ↓
Text Cleaning
(lowercase, remove URLs, normalize whitespace)
        ↓
Embedding Generation
SentenceTransformer('all-MiniLM-L6-v2')
→ each recipe becomes a high-dimensional vector
        ↓
Query Input
User types a natural language description
        ↓
Query Embedding
Same model encodes the user's query
        ↓
Cosine Similarity
Query vector vs all 1,000 recipe vectors
        ↓
Top 5 Results
Most semantically similar recipes returned
        ↓
Ingredient Overlap Analysis
Finds recipes sharing core ingredients with top result
```

---

## 🔑 Key Findings

### 1. Semantic search beats keyword search for recipes
By encoding the full recipe context (title + ingredients + directions) into a single embedding, the system captures flavor profiles and cooking styles that keyword matching completely misses.

### 2. Ingredient overlap adds a complementary recommendation layer
Beyond semantic similarity, analyzing ingredient overlap between the top-ranked recipe and the rest of the dataset provides an alternative discovery path — useful for "what can I make with what I already have?"

### 3. The system is query-flexible
Users can search by:
- Ingredient: *"pasta with tomato and basil"*
- Style: *"something quick and Asian-inspired"*
- Mood: *"comfort food for a cold evening"*
- Occasion: *"impressive dinner party dessert"*

---

## 🏢 Business Implications for Food Network

**More relevant recommendations** → longer time on site → higher ad revenue

**Content discovery** → users find recipes they wouldn't have searched for directly

**Personalization foundation** → embeddings can be combined with user history for fully personalized feeds

---

## 💡 Recommendations

**1. 🧪 A/B test against current engine**
Deploy alongside the existing ingredient-matching system and measure session duration, recipe views and click-through rates. Quantify the engagement lift.

**2. 📈 Scale to full dataset**
Process the complete RecipeNLG dataset or Food Network's proprietary recipe library for production-grade coverage.

**3. 🎛️ Add user preference filters**
Let users refine results by dietary preference (vegan, gluten-free), cuisine type, or prep time — layered on top of the semantic search.

**4. 🤖 Fine-tune on culinary text**
A model fine-tuned specifically on recipe and food writing would capture domain-specific nuance better than the general-purpose `all-MiniLM-L6-v2`.

---

## ⚠️ Limitations
- 1,000 recipe sample — production requires full dataset
- General-purpose embedding model — culinary fine-tuning would improve precision
- No user interaction data — ratings and viewing history would enable true personalization
- Flavor subjectivity — embeddings capture semantic similarity, not guaranteed taste match

---

## 🔧 Tools & Libraries
- Python
- Pandas / NumPy
- SentenceTransformers (`all-MiniLM-L6-v2`)
- Scikit-learn (cosine_similarity)
- PyTorch
- RecipeNLG Dataset (Kaggle)

---

## 📁 Files
| File | Description |
|------|-------------|
| `BAN_629_21_Demo.ipynb` | Full Jupyter notebook — pipeline, search engine, ingredient overlap analysis |

---

## 🔗 Related Projects
👉 [Movie Plot Narrative Similarity — SentenceTransformers](https://github.com/Tariro-Kureva/Movie-Plot-Narrative-Similarity)
👉 [MovieLens Rating Analysis — Collaborative Filtering](https://github.com/Tariro-Kureva/MovieLens-Rating-Analysis)
👉 [IMDB Sentiment Analysis — NLP & Machine Learning](https://github.com/Tariro-Kureva/IMDB-Sentiment-Analysis-NLP)
👉 [Wine Quality Chemistry Analysis — PCA](https://github.com/Tariro-Kureva/Wine-Quality-Chemistry-Analysis)
👉 [Credit Default Risk Prediction — Logistic Regression](https://github.com/Tariro-Kureva/Credit-Default-Risk-Prediction)
👉 [Seattle Crime Pattern Analysis — XGBoost](https://github.com/Tariro-Kureva/Seattle-Crime-Pattern-Analysis)
👉 [IBM HR Analytics — K-Means Clustering](https://github.com/Tariro-Kureva/IBM-HR-Analytics-Clustering)
👉 [Extreme Disaster Events in Southern Africa — Power BI](https://github.com/Tariro-Kureva/Extreme-disaster-events-Southern-Africa)

---

*Last updated: April 2026*

