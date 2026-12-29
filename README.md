# Masal Atlası – Türk Masalları

## Proje Hakkında

Masal Atlası, Türk masallarını dijital ortamda keşfetmeyi ve metin analizi yoluyla incelemeyi amaçlayan bir web sitesidir. Programlamaya Giriş dersi kapsamında hazırlanan vize projesi, final aşamasında Python ile veri analizi, veri görselleştirme ve API entegrasyonu kullanılarak geliştirilmiştir.

## Projenin Amacı

Türk masallarını dijital ortamda erişilebilir hale getirmek, masalların kelime dünyasını incelemek ve kullanıcıya etkileşimli bir keşif deneyimi sunmaktır.

## Kullanılan Teknolojiler

- HTML
- CSS
- JavaScript
- Python
- Google Colab
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn
- WordCloud
- Open Library API
- GitHub Pages

## Vize Projesinin Özellikleri

- 10 Türk masalı
- Masal arama ve filtreleme
- Etkileşimli masal okuma alanı
- Masallara özel görsel tasarımlar

## Final Projesinde Eklenen Özellikler

- Kelime sıklığı analizi
- Masalların kelime sayılarının karşılaştırılması
- TF-IDF yöntemiyle anahtar kelime çıkarımı
- Kosinüs benzerliği ile metinlerin karşılaştırılması
- Kelime bulutu oluşturulması
- JSON verilerinin web sitesine aktarılması
- Open Library API ile canlı kitap arama

## Analiz Sonuçları

İncelenen 10 masalda toplam 1.768 kelime bulunmaktadır. Masalların ortalama uzunluğu 176,8 kelimedir.

En uzun masal 196 kelimeyle Bıyık Balta ve Şehzade, en kısa masal ise 163 kelimeyle Mitişik Kız'dır.

Farklı masallar arasındaki en yüksek kelime benzerliği, yaklaşık %20,7 ile Balıkçının Oğlu ve Bıyık Balta ve Şehzade arasında görülmüştür.

Analizde Türkçe kelimelerin ekleri ayrılmamıştır. Benzerlik sonuçları olay örgüsünü değil, kelime kullanımını temel almaktadır.

## API Entegrasyonu

Open Library API kullanılarak kullanıcıların kitap ve konu araması yapabilmesi sağlanmıştır. Kitap adları, yazar bilgileri, kapak görselleri ve ilk yayın tarihleri katalogdan alınarak web sitesinde gösterilmektedir.

## Dosya Yapısı

- index.html — Web sitesinin yapısı
- style.css — Görsel tasarım
- script.js — Etkileşimler ve API bağlantısı
- grafikler/ — Analiz grafikleri, CSV ve JSON verileri
- Masal_Atlasi_Metin_Analizi.ipynb — Python analiz kodları

## Web Sitesi

https://cerennazsimsek6.github.io/masal-atlasi-final/

## Hazırlayan

Ceren Naz Şimşek

İstanbul Medipol Üniversitesi  
Görsel İletişim Tasarımı  
Programlamaya Giriş – Final Projesi
