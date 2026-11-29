# Staj ve İş İlanı Panosu

- **Ad Soyad:** İlayda Çakar
- **Canlı Site (GitHub Pages):** https://ilaydacakar.github.io/webtek-ilan-panosu/

## Adım Adım Yapılanlar

- **Adım 0:** GitHub'da `webtek-ilan-panosu` deposunu açtım, bilgisayarıma klonladım ve GitHub Pages yayınını başlattım.
- **Adım 1:** `header`, `main`, `section` ve `footer` gibi anlamsal HTML etiketleriyle sayfanın ana iskeletini ve başvuru formunu kurdum.
- **Adım 2:** Form alanlarına HTML doğrulama kuralları ekledim ve `form.js` ile form gönderimini test ettim.
- **Adım 3:** Öğrenci numaramın son üç hanesinden bulduğum ton değerini CSS'te `--ton` değişkenine atayıp sayfanın renk temasını ayarladım.
- **Adım 4:** İlan kartlarının farklı ekran boyutlarında düzenli görünmesi için CSS Grid ile duyarlı bir ızgara yapısı yaptım.
- **Adım 5:** İlanları `ilanlar.json` dosyasına taşıdım, `fetch` ile sayfaya çektim ve listeye iki yeni hayali ilan ekledim.
- **Adım 6:** İlanları alana ve pozisyon/firma adına göre anlık filtreleyip arayabileceğim süzgeç kutularını ekledim.
- **Adım 7:** Kartlara "Listeme ekle / Listemden çıkar" düğmeleri ve üst kısma sayaç koydum; seçilen ilanları `localStorage` ile kalıcı hale getirdim.
- **Adım 8:** Veri çekme kodunu `veri.js` modülüne ayırdım, `app.js` içine `import` ile bağladım ve betiği `type="module"` yaptım.

## Yapay Zekâ Kullanımı

Adımları ilerletirken kodların mantığını kavramak, takıldığım yerlerde hata ayıklamak ve CSS/JavaScript yazımında destek almak için yapay zekâdan yararlandım. Önerilen kodları tek tek bilgisayarımda deneyip tarayıcının geliştirici araçlarıyla (DevTools) kontrol ederek projeye ekledim.