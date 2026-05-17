# TNC Katalog - Mobil Uygulama Geliştirme Projesi

[cite_start]Bu proje, TNC Yazılım staj programı kapsamında geliştirilmiş bir "Mini Katalog Uygulaması" taslağıdır[cite: 4, 5]. [cite_start]Proje, temel mobil uygulama geliştirme prensiplerini, widget ağacı mimarisini ve veri modelleme mantığını uygulamalı olarak göstermek amacıyla hazırlanmıştır[cite: 5].

## 📌 Proje Özellikleri & Kazanımları
* [cite_start]**Müfredata Uygun Mimari:** Proje, ekstra üçüncü parti durum yönetim paketleri (Provider, Bloc vb.) kullanılmadan, tamamen temel `StatelessWidget` ve `StatefulWidget` yapıları üzerine kurulmuştur[cite: 16, 23].
* **Veri Modelleme & JSON Ayrıştırma:** Gerçek dünya senaryolarına sadık kalınarak, Fake Store API'nin orijinal 20 ürünlük veri şeması simüle edilmiş; [cite_start]`fromJson` metotları ile veri modeli (Product Model) güvenli bir şekilde oluşturulmuştur[cite: 38, 39, 72].
* [cite_start]**Navigasyon ve Veri Taşıma:** Ana ekrandaki ürün kartlarına tıklandığında `Navigator.push` mekanizması çalışmakta ve seçilen ürüne ait tüm nesne verileri `Route Arguments` mantığıyla detay ekranına taşınmaktadır[cite: 34, 36].
* [cite_start]**Arayüz Elemanları:** Tasarımda yönergede zorunlu tutulan `Container`, `Row`, `Column`, `Padding`, `Margin`, `Expanded`, `Align`, `Card` ve `ListTile` gibi temel widget'lar aktif olarak kullanılmıştır[cite: 29, 30, 31]. [cite_start]Ürünler dinamik olarak `GridView.builder` ile listelenmiştir[cite: 46].
* [cite_start]**Görsel Yönetimi:** Proje açılışında yerel `Image.asset` mimarisi (pubspec.yaml entegrasyonu ile) kullanılmış, ürün görselleri ise `Image.network` ile dinamik olarak çekilmiştir[cite: 41, 60].
* [cite_start]**Durum Güncelleme Simülasyonu:** Detay ekranında bulunan "Checkout" butonuna tıklandığında `setState` fonksiyonu tetiklenerek yerel sepet sayacının anlık güncellenmesi sağlanmıştır[cite: 48, 64].

## 🛠️ Kullanılan Teknolojiler ve Sürümler
* **Flutter SDK Sürümü:** 3.41.9
* **Dart SDK Sürümü:** 3.11.5 (Flutter SDK içerisine gömülü gelen kararlı sürüm)
* [cite_start]**Tasarım Dili:** Material Design (material.dart) [cite: 15]

## 🚀 Çalıştırma Adımları
[cite_start]Uygulamayı yerel ortamınızda ayağa kaldırmak için aşağıdaki adımları sırasıyla uygulayabilirsiniz[cite: 125]:

1. Bu depoyu bilgisayarınıza klonlayın:
   ```bash
   git clone [https://github.com/FeyziMogul/tnc_katalog.git](https://github.com/FeyziMogul/tnc_katalog.git)