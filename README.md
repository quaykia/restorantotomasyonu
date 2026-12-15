# restorantotomasyonu
C# Windows Forms ve Microsoft SQL Server kullanılarak geliştirilmiş; canlı mutfak ekranı, sipariş takibi, menü yönetimi ve ciro analiz paneli sunan Restoran Satış Noktası (POS) otomasyonu.
# Restoran Satış Noktası (POS) ve Mutfak Yönetim Sistemi

Restoran, kafe ve yiyecek-içecek işletmelerinin kasa satışlarını, mutfak hazırlık süreçlerini ve günlük ciro analizlerini tek bir masaüstü uygulaması üzerinden yönetebilmesi amacıyla **C# Windows Forms** ve **Microsoft SQL Server** kullanılarak geliştirilmiş bir otomasyon sistemidir.

---

## Temel Özellikler

* **Hızlı Satış ve Sipariş Yönetimi (POS):** Kasiyer ve garsonların kategoriler arasında hızla geçiş yaparak *Masada* veya *Paket Servis* siparişleri oluşturabildiği, sepet üzerindeki ürün adetlerini anlık güncelleyebildiği dokunmatik ve fare dostu satış ekranı.
* **Canlı Mutfak Ekranı (KDS):** Kasada onaylanan siparişlerin mutfak personeline dijital sipariş kartları olarak anlık aktarılması ve hazırlığı tamamlanan siparişlerin tek dokunuşla tamamlandı olarak işaretlenmesi.
* **Dinamik Menü ve Kategori Yönetimi:** İşletme yöneticilerinin yeni ürün ve kategori ekleyebildiği, fiyat güncellemesi yapabildiği veya stokta olmayan ürünleri menüden geçici olarak pasife alabildiği yönetim arayüzü.
* **Güvenli Yönetici Girişi:** Yetkisiz erişimleri önlemek amacıyla parolaların veritabanında düz metin yerine **BCrypt** algoritması ile özetlenerek (hash) saklandığı kimlik doğrulama sistemi.
* **Yönetici Kontrol Paneli (Dashboard):** Günlük toplam ciro, bekleyen ve tamamlanan sipariş sayıları, saatlik yoğunluk dağılımı, en çok tercih edilen 3 ürün ve son 7 günlük satış trendlerini grafiklerle sunan analiz ekranı.
* **Sipariş Geçmişi ve Raporlama:** Geçmiş siparişlerin belirli tarih aralıklarına göre filtrelenebildiği, içerik ve tutar detaylarının incelenebildiği kayıt arşivi.
* **Sistem ve Hesap Ayarları:** Yönetici profillerinin düzenlenebildiği, giriş doğrulama zorunluluğunun açılıp kapatılabildiği ve günlük başlangıç sipariş numarasının belirlenebildiği yapılandırma modülü.

---

## Kullanılan Teknolojiler

* **Programlama Dili:** C# (.NET Framework 4.7.2)
* **Arayüz Teknolojisi:** Windows Forms (Özel Koyu Tema Tasarımı)
* **Veritabanı Yönetimi:** Microsoft SQL Server (LocalDB)
* **Veri Erişim Katmanı:** ADO.NET (`System.Data.SqlClient`)
* **Parola Güvenliği:** BCrypt.Net-Next
* **Geliştirme Ortamı:** Visual Studio

---

## Veritabanı Mimarisi

Uygulama arka planda ilişkisel veritabanı kurallarına uygun olarak tasarlanmış **6 temel tablo** üzerinde çalışmaktadır:

| Tablo Adı | Görevi |
| :--- | :--- |
| **Categories** | Menüde yer alan yiyecek ve içecek kategorilerini tutar. |
| **Items** | Kategorilere bağlı ürünlerin adlarını, fiyatlarını ve aktiflik durumlarını saklar. |
| **Orders** | Oluşturulan siparişlerin numarasını, türünü, tarihini, durumunu ve toplam tutarını tutar. |
| **OrderItems** | Her bir siparişin içerisinde yer alan ürün kalemlerini, adetlerini ve satır toplamlarını kaydeder. |
| **Accounts** | Yönetim paneline erişim yetkisi bulunan kullanıcı bilgilerini ve BCrypt şifre özetlerini barındırır. |
| **Settings** | Uygulama genelindeki sistem ayarlarını anahtar-değer yapısında saklar. |

---

## Kurulum ve Çalıştırma

1. **Projeyi Bilgisayarınıza İndirin:**
   ```bash
   git clone [https://github.com/KULLANICI_ADIN/REPO_ADIN.git](https://github.com/KULLANICI_ADIN/REPO_ADIN.git)
