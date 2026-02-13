# 🍽️ Swiggy's Restaurant Recommendation System

A personalized restaurant recommendation system built with Python and Streamlit that leverages machine learning to suggest restaurants based on user preferences. It processes a large Swiggy dataset, performs data cleaning, encoding, dimensionality reduction (PCA), clustering (KMeans), and enables intelligent, real-time recommendations through a sleek web UI. Users can filter restaurants based on city, cuisine, rating, reviews, cost, and distance metric (Euclidean/Cosine).

## 🚀 Features

- **Smart Filtering**: City, cuisine, rating, reviews, and cost-based filtering
- **ML-Powered**: Uses KMeans clustering and PCA for intelligent recommendations
- **Distance Metrics**: Choose between Euclidean or Cosine similarity
- **Interactive UI**: Clean Streamlit interface with Google Maps integration
- **Real-time Results**: Fast recommendations from 148K+ restaurants

## 📊 Tech Stack

- **Language**: Python 3.12
- **Libraries**: pandas, numpy, scikit-learn, streamlit, pickle
- **ML Techniques**: KMeans Clustering, PCA, One-Hot Encoding, StandardScaler
- **Interface**: Streamlit

## 🔧 Installation

1. Clone the repository
```bash
git clone <your-repo-url>
cd swiggy-recommendation
```

2. Install dependencies
```bash
pip install -r requirements.txt
```

3. Run the application
```bash
streamlit run swiggy.py
```

## 📂 Project Structure
```
swiggy-recommendation/
├── swiggy.ipynb                   # Jupyter notebook application
├── swiggy.py                      # Main Streamlit application 
├── swiggy.jpg                     # App logo/image
├── cleaned_data.csv               # Preprocessed dataset
├── pca_encoded_data.csv           # PCA-transformed features
├── city_encoder.pkl               # City encoder model
├── cuisine_encoder.pkl            # Cuisine encoder model
├── scaler.pkl                     # Feature scaler
├── pca_model.pkl                  # PCA model
├── kmeans_model.pkl               # KMeans clustering model
├── pca_input_columns.pkl          # PCA input column names
├── requirements.txt               # Python dependencies
└── README.md                      # Project documentation
```

## 🧠 Problem Statement
Build an intelligent recommendation system that suggests restaurants based on user preferences like:

City
Cuisine
Rating
Rating Count
Cost
The system must:
Be fast and scalable using clustering
Have an interactive Streamlit front-end
Allow distance-based filtering (Euclidean or Cosine)

## 📂 Dataset Overview
       ## File                                        ## Description 
swiggy.csv	                                   Raw dataset
cleaned_data.csv	                             Cleaned dataset with necessary columns
encoded_data.csv	                             One-hot encoded & scaled version
pca_encoded_data.csv	                         PCA-reduced features
city_columns.csv, cuisine_columns.csv	        Encoded column references
.pkl files	                                   Encoders, PCA, Scaler, and KMeans models

## 🔍 Columns Explained
id: Unique restaurant ID
name: Restaurant name
city: Restaurant location
rating: Average user rating (cleaned from "--")
rating_count: Number of user ratings (e.g. "1.2K" → 1200)
cost: Average cost for two (₹ removed)
cuisine: Multi-cuisine information
Dropped: lic_no, link, address, menu

## 🎯 How It Works

1. **Data Preprocessing**: Cleaned 148K+ restaurant records, handled missing values, normalized ratings
2. **Feature Engineering**: One-hot encoded cities/cuisines, scaled numerical features
3. **Dimensionality Reduction**: Applied PCA to reduce features to 30 components
4. **Clustering**: KMeans with 10 clusters for grouping similar restaurants
5. **Recommendation**: Filters by cluster, city, and cuisine; ranks using distance metrics

## 🧠 ML Pipeline
```
User Input → Encoding → Scaling → PCA → Cluster Prediction → 
Filtering (City + Cuisine) → Distance Ranking → Top 10 Results
```

## 📊 Dataset Details

- **Original Size**: 148,541 records
- **After Cleaning**: 148,299 records
- **Key Columns**: name, city, rating, rating_count, cost, cuisine
- **Preprocessing**: 
  - Replaced `--` ratings with `4.0`
  - Converted `1.2K` → `1200`, `50+` → `50`
  - Removed `₹` from cost values

## 🎨 UI Features

- **Home Page**: 
  - Welcome screen with app overview

- **Recommendations Page**: 
  - Dynamic sidebar filters
  - Colored restaurant cards
  - Google Maps integration
  - Direct ordering links

## 🔍 Use Cases

- Personalized restaurant discovery
- Food delivery platform optimization
- Market trend analysis (popular cuisines, pricing)
- Location-based dining suggestions

## 📈 Performance

- Handles 148K+ restaurants efficiently
- Real-time recommendations using clustering
- Accurate results with dual distance metrics
- Memory-optimized with pickle serialization

## 🤝 Contributing

Contributions welcome! Please open an issue or submit a pull request.

## 👨‍💻 Author

**MohamedImranBasha**  
[GitHub](https://github.com/MohamedImranBasha) | [LinkedIn](https://www.linkedin.com/in/imran-adam-950b34a1/)


---
