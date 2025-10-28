# AI Trading Bot - Yapay Zeka Destekli Kripto Trading Platformu

Modern web teknolojileri ve yapay zeka algoritmaları kullanılarak geliştirilmiş, gerçek zamanlı kripto para trading platformu.

## Özellikler

### Çoklu AI Stratejileri
- **Ensemble AI** - RandomForest, GradientBoost ve Logistic Regression kombinasyonu (Önerilen)
- **FinBERT** - Sentiment analizi + Teknik göstergeler
- **LSTM** - Derin öğrenme zaman serisi modeli
- **GRU** - Hızlı gerçek zamanlı predictions

### Trading Özellikleri
- Real-time fiyat takibi (Binance API)
- Otomatik trade execution
- Stop Loss & Take Profit yönetimi
- Leverage desteği (1x-10x)
- Çoklu bot yönetimi (max 3 bot demo mode)

### Risk Yönetimi
- Ayarlanabilir stop loss
- Dinamik take profit
- Position size yönetimi
- Win rate tracking
- P&L hesaplama (realized & unrealized)

### Modern UI/UX
- Real-time dashboard
- Live P&L updates (her 5 saniye)
- Bot detay sayfaları
- Trade history
- Market overview

## Teknoloji Stack

### Backend
- **FastAPI** - Modern Python web framework
- **SQLAlchemy** - ORM
- **SQLite** - Database (Render'da ephemeral)
- **Pandas & NumPy** - Data processing
- **Scikit-learn** - ML models
- **TensorFlow** - Deep learning
- **Transformers** - FinBERT model
- **python-binance** - Binance API client

### Frontend
- **React 18** - UI framework
- **Vite** - Build tool
- **Axios** - HTTP client
- **React Router** - Navigation
- **Lucide React** - Icons
- **Tailwind CSS** - Styling

### Deployment
- **Render** - Cloud hosting
- **GitHub** - Version control
- **Docker-ready** - Containerization support

