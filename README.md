# Türkiye Enerji Mevzuatı Asistanı

| Başlık | Açıklama |
| --- | --- |
| **Projenin amacı** | Enerji mevzuatı sorularını ilgili belge ve madde metinleriyle birlikte yanıtlamak. |
| **Ne yapar?** | PDF’leri indeksler, sorguyla ilgili parçaları getirir, yanıtı akış halinde sunar ve kaynakları listeler. |
| **Kullanılan teknolojiler** | Python, FastAPI, PyMuPDF, ChromaDB, LangChain, Transformers, PEFT, Gemma 3 4B, React, Vite |

## Mimari

```mermaid
flowchart LR
    A["Mevzuat PDF’leri"] --> B["Metin çıkarma ve madde bazında bölümleme"]
    B --> C["Türkçe embedding ve ChromaDB"]
    D["Kullanıcı sorusu"] --> E["İlgili maddeleri getir"]
    C --> E
    E --> F["Gemma 3 4B ve LoRA adaptörü"]
    F --> G["Akan yanıt ve kaynaklar"]
```

- [Belge aktarımı](ingest_data.py) PDF’lerden PyMuPDF ile metin çıkarır. [Bölümleyici](src/text_splitter.py) mevzuat maddelerini ve bölüm bilgisini kaydeder, uzun metinleri belirlenen token sınırına göre parçalar.
- [Arama ve üretim](src/chat_engine.py), Türkçe BERT embedding’leriyle ilgili parçaları bulur. Gemma 3 4B’ye mevzuat soru-cevapları üzerinde eğitilen LoRA adaptörü yüklenir.
- [FastAPI](src/api.py), `POST /chat/stream` üzerinden yanıtı SSE olarak iletir. Akışın sonunda kaynak dosya, madde numarası, bölüm ve kaynak metin gelir. [React arayüzü](frontend/src/App.jsx) yanıtı ve ilgili maddeleri gösterir.

## Yanıt çıktısı

[API akışı](src/api.py) yanıtı iki tür veriyle iletir. React arayüzü önce gelen metin parçalarını birleştirir, ardından getirilen mevzuat parçalarını kaynaklar olarak gösterir.

| Akış alanı | İçerik |
| --- | --- |
| `token` | Oluşturuldukça gönderilen yanıt metni parçası |
| `sources` | Kaynak dosya, madde numarası, bölüm ve getirilen metin |

Depoda kayıtlı bir sohbet oturumu bulunmuyor. [Eğitim not defteri](training/finetune_gemma_colab.ipynb) ve [ince ayar verisi](data.jsonl) ayrı olarak incelenebilir.

## Klasör yapısı

- `src/` API, belge işleme ve model kodu
- `frontend/` React arayüzü
- `training/` ince ayar not defterleri
- `scripts/` indeks ve belge tanılama betikleri. Repo kökünden `python -m scripts.check_chunk_integrity` ile belge parçalama denetimi çalıştırılabilir.

## Yerel çalıştırma

Model dosyalarını indirebilen bir Python ortamı, Gemma modeline erişim, LoRA adaptörü ve Vite’ın desteklediği Node.js sürümü gerekir. Depoda Python bağımlılık dosyası bulunmadığı için arka uç paketlerini doğrudan yükleyin.

```bash
python -m pip install fastapi uvicorn torch transformers accelerate peft sentence-transformers chromadb pymupdf langchain-core langchain-community langchain-huggingface langchain-text-splitters
python ingest_data.py
python -m uvicorn src.api:app --host 127.0.0.1 --port 8000
```

`ingest_data.py`, [ENERJI DATA](ENERJI%20DATA/) altındaki PDF’lerden yerel `chroma_db` indeksini oluşturur. Yanıt üretimi için eğitimden çıkan adaptörü repo kökünde `fine_tuned_models/gemma3-4b-lora-final/` dizinine yerleştirin.

Ayrı bir terminalde ön yüzü başlatın ve Vite’ın gösterdiği yerel adresi açın. Depodaki kilit dosyasıyla Node.js 20.19 ve üzeri 20.x ya da 22.12 ve üzeri bir sürüm kullanın.

```bash
cd frontend
npm ci
npm run dev
```

## İnce ayar

[Colab not defteri](training/finetune_gemma_colab.ipynb), [data.jsonl](data.jsonl) içindeki soru-cevap çiftlerini kullanır. Gemma 3 4B, 4-bit kuantizasyon ve LoRA ile ince ayarlanır. Not defterindeki veri yolu Colab ortamına göre ayarlanır ve eğitim sonunda çıkan adaptör yerel API’ye taşınır.
