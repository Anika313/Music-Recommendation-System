🎵 Music Recommendation System (Spotify)
Hybrid ML/DL: Content-based + K-Means + KNN + Autoencoder + NCF → 89K songs, 9 audio features

🎯 Key Results
✅ Autoencoder: 9→4D embeddings (loss 0.0060), t-SNE visualization

✅ K-Means: 10 optimal clusters via Elbow method (18.6% largest cluster)

✅ Hybrid: Content(40%) + Autoencoder(40%) + KNN(20%) ensemble

✅ NCF: Simulated 50K user-song interactions (1K users)

✅ Key correlations: Energy↔Loudness(0.76), Energy↔Acousticness(-0.73)

📊 Live Demo
Click music_recommendation.ipynb to see:

Audio feature distributions + genre analysis (113 genres)

Cluster heatmaps + t-SNE embeddings (5K songs)

Interactive recommender (pick song → get 10 recs)

All 6 methods compared side-by-side

💼 Production Ready
text
🎧 Content-based: Similar songs by danceability/energy
👥 K-Means: Genre/mood discovery  
🤖 Autoencoder: Learned 4D embeddings
🎯 Hybrid: Best of all worlds
🛠️ Tech Stack
text
🐍 Python | 📚 Pandas/NumPy | 🌲 K-Means/KNN | 🧠 TensorFlow/Keras Autoencoder
🤖 Neural Collaborative Filtering | 📈 t-SNE | 📊 Seaborn/Plotly
🚀 Run Locally
bash
pip install -r requirements.txt
jupyter notebook music_recommendation.ipynb