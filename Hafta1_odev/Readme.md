# Temel SQL İşlemleri 

Bu depo, temel SQL yeteneklerini geliştirmek amacıyla hazırlanmış bir eğitim projesini içermektedir. Proje kapsamında MS SQL ve MySQL kurulumları yapılmış, MySQL Workbench arayüzü kullanılarak temel tablo oluşturma ve veri çekme işlemleri uygulanmıştır.

## 📸 Proje Görseli

![Proje Ekran Görüntüsü](gorsel_adiniz.png)

##  Proje Amacı ve İçeriği
Bu çalışmada sıfırdan bir veritabanı ayağa kaldırılarak, günlük hayatta sıkça kullanılan telefon rehberi mantığında bir **"Kişilerim"** tablosu tasarlanmıştır.

**Uygulanan temel adımlar:**
* MS SQL ve MySQL sunucularının kurulması.
* `CREATE DATABASE` ve `CREATE TABLE` komutları ile veritabanı mimarisinin oluşturulması.
* `INSERT INTO` komutu kullanılarak örnek kişilerin tabloya eklenmesi.
* `SELECT` sorgusu ile eklenen verilerin listelenmesi.

##  Kullanılan Teknolojiler
* **Veritabanı Yönetim Sistemleri:** MySQL, MS SQL Server
* **Araçlar:** MySQL Workbench
* **Sorgu Dili:** SQL

```sql
-- 1. Veritabanı oluşturma ve seçme
CREATE DATABASE Rehber;
USE Rehber;

-- 2. Kişilerim tablosunu oluşturma
CREATE TABLE kisiler (
    id INT AUTO_INCREMENT PRIMARY KEY,
    ad VARCHAR(50),
    soyad VARCHAR(50),
    sehir VARCHAR(50)
);


-- 3. Tabloya örnek veriler ekleme
INSERT INTO kisiler (ad, soyad, sehir) 
VALUES 
('muhammed yusuf', 'nahırcı', 'hatay'),
('sedat', 'avcı', 'mersin'),
('ali fatih', 'arslan', 'corum')
('enes', 'mangu', 'van');

-- 4. Tüm verileri ekrana yazdırma
SELECT * FROM Kisiler;
```
