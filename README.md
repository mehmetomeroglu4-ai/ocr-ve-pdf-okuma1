# OCR OKUMA – Web ve masaüstü uygulaması

OCR OKUMA, tarayıcıda kurulum gerektirmeden çalışan bir OCR ve PDF araçları uygulamasıdır. Electron masaüstü sürümü de aynı arayüzü kullanır.

## Web sürümü

Uygulama statik HTML olarak hazırlanmıştır; sunucuya dosya yüklemez. PDF ve görsel dosyaları tarayıcıda işlenir. OCR motoru, PDF.js ve dil modelleri ilk kullanımda internet üzerinden yüklenir; bu nedenle internet bağlantısı gerekir.

### GitHub Pages ile yayınlama

1. GitHub deposunda **Settings → Pages** bölümünü açın.
2. **Build and deployment → Source** alanında **Deploy from a branch** seçin.
3. Branch olarak **main**, klasör olarak **/(root)** seçip **Save** düğmesine basın.
4. Yayınlama tamamlandığında adres şu biçimde olur: https://mehmetomeroglu4-ai.github.io/ocr-ve-pdf-okuma1/

Web uygulamasını açmak için güncel Chrome, Firefox veya Safari kullanın. Eski tarayıcılarda WebAssembly ve PDF özellikleri sınırlı olabilir.

## Web sürümündeki işlevler

- Görsel ve PDF dosyalarından OCR ile metin çıkarma
- Türkçe + İngilizce ve diğer desteklenen diller
- Aranabilir PDF oluşturma
- Metin kopyalama ve TXT / DOC olarak indirme
- PDF sayfalarını ayırma, silme ve döndürme
- Filigran ve sayfa numarası ekleme
- PDF birleştirme ve sayfaları PNG olarak ZIP indirme

## Masaüstü uygulaması oluşturma

Mac'te Node.js kurduktan sonra:

```bash
npm install
npm start
npm run build:mac
```

Intel Mac paketi:

```bash
npm run build:mac
```

Windows portable EXE:

```bash
npm install
npm run build:win
```

## Gizlilik ve çalışma şekli

Web sürümünde seçilen dosyalar uygulamanın kendi sunucusuna gönderilmez; işlemler tarayıcı içinde yapılır. OCR kütüphanesi ve dil verileri gibi teknik bileşenler CDN üzerinden indirilebilir. Hassas belgeler için ağ trafiğini ve tarayıcı davranışını ayrıca değerlendirin.

## Teknik notlar

- Web sürümü: HTML, CSS ve JavaScript
- OCR: Tesseract.js
- PDF görüntüleme: PDF.js
- PDF düzenleme: pdf-lib
- Arşiv: JSZip
- Web sürümü kurulum gerektirmez; internet bağlantısı gerektirir.
