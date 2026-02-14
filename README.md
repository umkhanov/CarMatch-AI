# 🚗 CarMatch AI - Akıllı Araç Tavsiye Sistemi

**AI-Powered Car Recommendation System** | Yapay Zeka Destekli Araç Öneri Platformu

[![Python](https://img.shields.io/badge/Python-3.14-blue.svg)](https://python.org)
[![Flask](https://img.shields.io/badge/Flask-3.0.0-green.svg)](https://flask.palletsprojects.com/)
[![Google Gemini](https://img.shields.io/badge/AI-Google%20Gemini-orange.svg)](https://ai.google.dev/)

---

## 📖 Proje Hakkında

CarMatch AI, kullanıcıların doğal Türkçe ile araç arama yapmasını sağlayan, çok-ajanlı yapay zeka sistemidir. Kullanıcı "500.000 TL altı az yakan SUV istiyorum" gibi doğal bir cümle yazdığında, sistem kriterleri anlar, veritabanını filtreler, araçları skorlar ve Google Gemini AI kullanarak kişiselleştirilmiş açıklamalar üretir.

### ✨ Özellikler

- 🤖 **4 Akıllı Ajan Mimarisi** - Her ajan belirli bir görevi yerine getirir
- 🗣️ **Doğal Dil İşleme** - Türkçe sorgular otomatik analiz edilir
- 📊 **Akıllı Skorlama** - Fiyat, yakıt tüketimi ve performans dengesi
- ✨ **AI-Powered Açıklamalar** - Google Gemini ile detaylı, anlaşılır yorumlar
- 🖼️ **Modern Arayüz** - Responsive, animasyonlu web tasarımı
- 📈 **60+ Araç Veritabanı** - Güncel model ve fiyatlar

---

## 🏗️ Mimari

### Agentic AI Sistemi

```
Kullanıcı Sorgusu
       ↓
┌──────────────────┐
│  AJAN 1: Analiz  │  → Regex + Google Gemini AI
│  Kriterleri çıkar│
└────────┬─────────┘
         ↓
┌──────────────────┐
│ AJAN 2: Filtre   │  → Pandas DataFrame
│  Uygun araçlar   │
└────────┬─────────┘
         ↓
┌──────────────────┐
│ AJAN 3: Skorlama │  → Utility Score Hesaplama
│  En iyi 5 araç   │
└────────┬─────────┘
         ↓
┌──────────────────┐
│ AJAN 4: Açıklama │  → Google Gemini 2.0 Flash
│  Türkçe yorum    │
└────────┬─────────┘
         ↓
    Kullanıcıya Sonuç
```

---

## 🛠️ Teknolojiler

### Backend
- **Python 3.14** - Core language
- **Flask 3.0** - Web framework
- **Pandas** - Data processing
- **Google Gemini 2.0 API** - AI text generation
- **Python-dotenv** - Environment management

### Frontend
- **HTML5 / CSS3** - Structure & styling
- **Vanilla JavaScript** - Interactive features
- **Fetch API** - Backend communication

### Deployment
- **Render.com** - Backend hosting
- **GitHub Pages** - Frontend hosting

---

## 📂 Proje Yapısı

```
CarMatch-AI/
├── frontend/
│   ├── index.html          # Ana sayfa
│   ├── style.css           # Stil dosyası
│   ├── script.js           # Frontend mantığı
│   └── images/             # Araç görselleri
├── agents/
│   ├── query_analyzer.py   # Ajan 1: Sorgu analizi
│   ├── filter_agent.py     # Ajan 2: Filtreleme
│   ├── ranking_agent.py    # Ajan 3: Skorlama
│   └── llm_agent.py        # Ajan 4: AI açıklama
├── app.py                  # Flask API server
├── cars_database.csv       # Araç veritabanı
├── requirements.txt        # Python bağımlılıkları
└── README.md              # Bu dosya
```

---

## 🚀 Kurulum ve Çalıştırma

### Gereksinimler
- Python 3.12+
- Google Gemini API Key ([buradan alın](https://aistudio.google.com/apikey))

### Backend Kurulumu

```bash
# Depoyu klonlayın
git clone https://github.com/username/CarMatch-AI.git
cd CarMatch-AI

# Virtual environment oluşturun
python3 -m venv venv
source venv/bin/activate  # Windows: venv\Scripts\activate

# Bağımlılıkları yükleyin
pip install -r requirements.txt

# .env dosyası oluşturun
echo "GEMINI_API_KEY=your_api_key_here" > .env

# Backend'i başlatın
python app.py
```

Backend şimdi `http://localhost:5000` adresinde çalışıyor.

### Frontend Kurulumu

```bash
cd frontend

# index.html'i tarayıcıda açın
# veya live server kullanın
```

`script.js` içinde `BACKEND_URL`'i güncelleyin:
```javascript
const BACKEND_URL = 'http://localhost:5000/api/recommend';
```

---

## 💡 Kullanım

1. **Sorgu Girin:** Arama kutusuna doğal Türkçe yazın
   ```
   Örnek: "700000 TL altı az yakan aile arabası"
   ```

2. **Hızlı Filtreler:** Önceden tanımlı filtreleri kullanın
   - 💰 400K altı
   - ⛽ Az yakan
   - 🚙 SUV
   - 🔋 Hibrit

3. **Sonuçları İnceleyin:** AI tarafından oluşturulan açıklamaları ve araç detaylarını görün

---

## 🎯 Örnek Sorgular

```
✅ "500.000 TL altı az yakan sedan"
✅ "Ailem için güvenli ve ekonomik bir araç"
✅ "Lüks ve güçlü SUV istiyorum"
✅ "Şehir içi kullanım için küçük araba"
✅ "1 milyon TL altı hibrit araç"
```

---

## 🧠 Ajan Detayları

### Ajan 1: Query Analyzer
- **Görev:** Kullanıcı sorgusunu analiz etme
- **Teknoloji:** Regex + Google Gemini AI
- **Çıktı:** Kriterler (fiyat, yakıt, gövde tipi, öncelikler)

### Ajan 2: Filter Agent
- **Görev:** Veritabanını filtreleme
- **Teknoloji:** Pandas DataFrame
- **Çıktı:** Kriterlere uygun araçlar

### Ajan 3: Ranking Agent
- **Görev:** Utility score hesaplama
- **Formül:** `0.4×Fiyat + 0.3×Yakıt + 0.3×Güç`
- **Çıktı:** En iyi 5 araç

### Ajan 4: LLM Agent
- **Görev:** Doğal dil açıklama üretme
- **Teknoloji:** Google Gemini 2.0 Flash
- **Çıktı:** Türkçe, kullanıcı dostu açıklama

---

## 📊 Teknik Detaylar

### API Endpoints

**GET** `/`
```json
{
  "status": "ok",
  "message": "Araba Tavsiye Asistanı API çalışıyor!",
  "agents": ["Query Analyzer", "Filter", "Ranking", "LLM Explanation"]
}
```

**POST** `/api/recommend`

Request:
```json
{
  "query": "500000 TL altı az yakan araba"
}
```

Response:
```json
{
  "explanation": "AI tarafından oluşturulan açıklama...",
  "cars": [
    {
      "brand": "Renault",
      "model": "Clio",
      "price": 450000,
      "fuel_type": "Benzin",
      "fuel_consumption": 6.2,
      "horsepower": 90,
      "body_type": "Hatchback",
      "utility_score": 0.85
    }
  ]
}
```

---

## 🎓 Öğrenim Çıktıları

Bu proje geliştirme sürecinde:
- ✅ **Agentic AI** mimarisi tasarladık
- ✅ **Natural Language Processing** uyguladık
- ✅ **RESTful API** geliştirdik
- ✅ **Google Gemini API** entegre ettik
- ✅ **Full-stack deployment** gerçekleştirdik
- ✅ **Data processing** ile çalıştık (Pandas)

---

## 🚧 Gelecek Geliştirmeler

- [ ] Kullanıcı hesapları ve favoriler
- [ ] Araç karşılaştırma özelliği
- [ ] Gerçek zamanlı fiyat entegrasyonu
- [ ] Satıcı yönlendirmesi
- [ ] Daha fazla araç (100+)

---

## 📜 Lisans

Bu proje eğitim amaçlı geliştirilmiştir.

---

## 👤 Geliştirici

**[Magomed UMKHANOV]**
- GitHub: [@umkhanov](https://github.com/umkhanov)

**[Suhail Khaleqi]**
- GitHub: [@suhailkhaleqi](https://github.com/suhailkhaleqi)

---

## Teşekkürler

- **Google Gemini** - AI API
- **Anthropic Claude** - Geliştirme desteği
- **Render / GitHub Pages** - Hosting

---

⭐ Bu projeyi beğendiyseniz yıldız vermeyi unutmayın!
