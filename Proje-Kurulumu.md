Bu adımda projenin temel çalışma ortamı oluşturuldu ve GitHub reposu ile bağlantısı kuruldu.

### Ne yapıldı?

* Proje için GitHub reposu oluşturuldu.
* Yerel proje klasörü oluşturuldu.
* Python sanal ortamı oluşturuldu.
* Sanal ortam aktif edildi.
* İlk gerekli paketler kuruldu.
* `requirements.txt` dosyası oluşturuldu.
* `documents/` klasörü oluşturuldu.
* İlk `main.py` dosyası oluşturuldu.
* `.gitignore` dosyası eklendi.
* Yerel klasörde Git başlatıldı.
* Yerel proje GitHub reposuna bağlandı.
* İlk proje versiyonu GitHub’a gönderildi.

### Kurulan paketler

```text
foundry-local-sdk
numpy
```

### Mevcut proje yapısı

```text
foundry-local-llm/
├── documents/
├── main.py
├── requirements.txt
└── .gitignore
```

### main.py testi

Python projesinin doğru çalışıp çalışmadığını kontrol etmek için ilk test dosyası oluşturuldu.

```python
def main():
    print("Local RAG Assistant project started.")


if __name__ == "__main__":
    main()
```

Dosya şu komutla çalıştırıldı:

```bash
python main.py
```

Alınan çıktı:

```text
Local RAG Assistant project started.
```

### Git kurulumu

Yerel klasör Git reposu haline getirildi:

```bash
git init
```

GitHub reposu yerel projeye bağlandı:

```bash
git remote add origin https://github.com/reyhanmills/foundry-local-llm.git
```

Branch adı `main` olarak ayarlandı:

```bash
git branch -M main
```

İlk versiyon GitHub’a gönderildi:

```bash
git push -u origin main
```

### Sonuç

İlk Python proje kurulumu tamamlandı.
Projenin yerel çalışma ortamı hazırlandı ve GitHub bağlantısı kuruldu.

### Notlar

Bu adım önemlidir çünkü proje artık temiz ve takip edilebilir bir başlangıç noktasına sahiptir. Bundan sonraki geliştirmeler Git ile takip edilebilir ve süreç GitHub Wiki üzerinden düzenli şekilde belgelenebilir.
