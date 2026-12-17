# Gerçek Zamanlı Duruş (Postür) ve Ekran Mesafesi Uyarı Sistemi

Python ve OpenCV kullanılarak geliştirilen bu proje; webcam görüntüsü üzerinden kullanıcının ekrana yaklaşma mesafesini ve dikey çökme/kambur duruşunu gerçek zamanlı analiz ederek görsel, sesli ve isteğe bağlı Telegram bildirimleriyle uyarır.

## Kullanılan Teknolojiler ve Kütüphaneler
- **Python & Jupyter Notebook**
- **OpenCV (`cv2`) & NumPy**
- **Matplotlib**
- **winsound** (Windows sesli uyarı)
- **Telegram Bot API** (isteğe bağlı anlık uyarı ve oturum özeti)

## İşleme Adımları
1. **Ön İşleme:** Görüntü yatay aynalanır (`cv2.flip`), gri tonlamaya çevrilir (`COLOR_BGR2GRAY`), `GaussianBlur` ile gürültü azaltılır ve `CLAHE` ile kontrast iyileştirilir.
2. **Yüz ve Omuz Bölgesi (ROI):** Haar Cascade (`haarcascade_frontalface_default.xml`) ile yüz tespit edilir; alt kısımda omuz bölgesine yönelik `Canny` kenar tespiti ve `MORPH_CLOSE` uygulanır.
3. **Kalibrasyon (25 Kare):** İlk 25 karede kullanıcının dik ve ideal mesafedeki referans yüz genişliği (`ref_w`) ve merkez dikey konumu (`ref_cy`) hesaplanır.
4. **Duruş ve Mesafe Analizi:** Referans değerlere göre ekrana yaklaşma (`width_ratio > 1.15`) ve dikey çökme (`vertical_drop > 0.05`) kontrol edilir; ihlal 3 saniye sürdüğünde uyarı sayacı devreye girer.
5. **Uyarı ve Raporlama:** `winsound` ile sesli uyarı verilir, isteğe bağlı Telegram üzerinden bildirim gönderilir ve oturum sonunda toplam/mesafe/duruş ihlal sayıları özetlenir.

