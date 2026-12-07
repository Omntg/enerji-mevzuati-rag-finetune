# Türkiye Enerji Mevzuatı Asistanı

Türkçe enerji mevzuatı sorularını ilgili PDF parçalarını getirerek yanıtlayan bir RAG uygulaması. Sohbet ekranı yanıt metnini akış halinde gösterir ve kullanılan dosya, madde ve bölüm bilgilerini ayrı sunar.

**Teknolojiler** · Python · FastAPI · PyMuPDF · ChromaDB · LangChain · Gemma 3 4B · PEFT · React · Vite

## Mimari

```mermaid
flowchart LR
    pdf["Mevzuat PDF’leri"] --> chunk["Madde bazında bölümleme"]
    chunk --> db[("ChromaDB")]
    question["React · kullanıcı sorusu"] --> api["FastAPI · kaynak arama"]
    db --> api
    api --> model["Gemma 3 4B + LoRA"]
    model --> result["SSE · yanıt ve kaynaklar"]
```

Belge indeksleme toplu bir işlemdir. Soru geldiğinde API, indekslenmiş bölümlerden ilgili olanları seçer ve modelin yazdığı yanıtı akış halinde iletir. LoRA adaptörü ayrı bir Colab eğitiminde hazırlanır.

### Kodda karşılığı

- [Belge aktarımı](ingest_data.py) ve [madde bölümleyici](src/text_splitter.py) yerel indeksi hazırlar.
- [Arama ve üretim](src/chat_engine.py) Türkçe BERT embedding’leriyle kaynakları bulur ve Gemma’ya bağlam olarak aktarır.
- [FastAPI](src/api.py), `POST /chat/stream` uç noktasından metin parçalarını ve kaynakları [React arayüzüne](frontend/src/App.jsx) gönderir.

## İndeks, eğitim ve sohbet ne zaman çalışır?

| Aşama | Tetikleyici | Çıktı |
| :--- | :--- | :--- |
| Belge indeksleme | PDF seti hazırlandığında `ingest_data.py` çalıştırılır. | Kaynak dosya ve madde bilgisiyle aranabilir ChromaDB indeksi |
| Modeli ince ayarlama | Colab eğitim not defteri soru-cevap verisiyle çalıştırılır. | Gemma’ya yüklenen LoRA adaptörü |
| Soru yanıtlama | React arayüzü bir soru gönderir. | İlgili metin parçalarıyla hazırlanan yanıt ve akış sonunda gösterilen kaynaklar |

İndeksleme, kaynak metni aranabilir kılar. İnce ayar, modelin soru-cevap davranışını şekillendirir. Kullanıcı sorusu geldiğinde bu iki hazırlık, tek API akışında bir araya gelir.

## Yanıt çıktısı

[API akışı](src/api.py) yanıtı iki tür veriyle iletir. React arayüzü önce gelen metin parçalarını birleştirir, ardından getirilen mevzuat parçalarını kaynaklar olarak gösterir.

| Akış alanı | İçerik |
| --- | --- |
| `token` | Oluşturuldukça gönderilen yanıt metni parçası |
| `sources` | Kaynak dosya, madde numarası, bölüm ve getirilen metin |

[Eğitim not defteri](training/finetune_gemma_colab.ipynb) ve [ince ayar verisi](data.jsonl) ayrı olarak incelenebilir.

## Ekran görüntüleri

### Sohbet yanıtı ve kaynaklar

Asistan, yanıtın altında getirilen mevzuat maddelerini gösterir. Demoda mevzuat kapsamı dışındaki hava durumu sorusuna, yanıtın verilen metinlerde bulunmadığını bildirir.

[![Asistanın sohbet yanıtları ve altında görünen mevzuat madde numaraları](docs/screenshots/sohbet-ve-kaynaklar.png)](docs/screenshots/sohbet-ve-kaynaklar.png)

### Asistanın açılış ekranı

Sağda örnek sorular ve sohbet alanı, solda geliştirme sırasında açık olan mevzuat PDF’si ve API’nin başlangıç bilgileri yer alıyor.

[![Örnek soruların yer aldığı açılış ekranı ve yanında açık olan mevzuat PDF’si](docs/screenshots/asistan-acilis-ekrani.png)](docs/screenshots/asistan-acilis-ekrani.png)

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
