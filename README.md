# DARK AI – Mobil başlangıç sürümü

Bu paket, Android Chrome ile açılabilen ve ana ekrana kurulabilen bir PWA arayüzüdür.

## Kurulum
1. ZIP'i çıkar.
2. `index.html` dosyasını HTTPS üzerinden yayınla (ör. GitHub Pages) veya yerel bir web sunucusunda aç.
3. Android Chrome'da sayfayı açıp menüden **Ana ekrana ekle / Uygulamayı yükle** seç.
4. Sohbet arayüzü, tarayıcı destekliyorsa sesle yazma ve yerel sohbet geçmişi çalışır.

## Önemli sınır
Bu ilk sürüm tek başına bir dil modeli içermez. Gerçek AI yanıtı için Ayarlar bölümüne OpenAI uyumlu bir `/v1/chat/completions` uç noktası, model adı ve gerekiyorsa API anahtarı girilmelidir. Ücretsiz ve sınırsız bir bulut AI API'si garanti edilemez. API anahtarını herkese açık veya güvenmediğin bir sunucuya koyma. Bazı sağlayıcılar tarayıcıdan doğrudan erişime (CORS) izin vermez; bu durumda güvenli bir ara sunucu gerekir.

Sohbet geçmişi ve ayarlar bu tarayıcının localStorage alanında saklanır. Tarayıcı verilerini silmek bunları da silebilir.
