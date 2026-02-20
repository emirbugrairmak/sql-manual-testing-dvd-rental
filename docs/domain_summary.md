# Domain Özeti - DVD Kiralama Sistemi

## Genel Bakış
Bu veritabanı bir **film kiralama** işini temsil ediyor.

## Ana Bileşenler

### 1. Film Kataloğu
- **film**: Film bilgileri (title, language_id, rental_duration, rental_rate, vb.)
- **category**: Film kategorileri
- **actor**: Oyuncu bilgileri
- **film_actor**: Film-oyuncu ilişki tablosu (many-to-many)
- **film_category**: Film-kategori ilişki tablosu (many-to-many)

### 2. Stok Yönetimi (Kopya Bazlı)
- **inventory**: Her kayıt bir fiziksel film kopyasını temsil eder
  - `inventory_id`: Benzersiz kopya kimliği
  - `film_id`: Hangi film
  - `store_id`: Hangi mağazada

### 3. Müşteri Yönetimi
- **customer**: Müşteri bilgileri
  - Adres bilgisi hiyerarşisi: `customer → address → city → country`
  - `activebool` ve `active`: Müşteri aktiflik durumu
  - `email`: İletişim bilgisi

### 4. Kiralama İşlemleri
- **rental**: Kiralama kayıtları
  - `inventory_id`: Hangi kopya kiralandı
  - `customer_id`: Kim kiraladı
  - `staff_id`: Hangi çalışan işlemi yaptı
  - `rental_date`: Kiralama tarihi
  - `return_date`: İade tarihi (NULL = henüz iade edilmemiş)

### 5. Ödeme Yönetimi
- **payment**: Ödeme kayıtları
  - `rental_id`: Hangi kiralama için
  - `customer_id`: Kim ödedi
  - `staff_id`: Hangi çalışan tahsil etti
  - `amount`: Ödeme tutarı
  - `payment_date`: Ödeme tarihi

### 6. Mağaza ve Personel
- **store**: Mağaza bilgileri
  - `manager_staff_id`: Mağaza müdürü
  - `address_id`: Mağaza adresi

- **staff**: Çalışan bilgileri
  - `store_id`: Hangi mağazada çalışıyor
  - `active`: Aktiflik durumu
  - `username`: Kullanıcı adı

## Veri Akışı
```
Film Kataloğu → Inventory (Stok) → Rental (Kiralama) → Payment (Ödeme)
                    ↓                    ↓                    ↓
                  Store              Customer             Staff
```

## Adres Hiyerarşisi
```
customer/store → address → city → country
```

## Teknik Notlar
- **Veritabanı**: PostgreSQL
- **Constraints**: Foreign Key ve Primary Key kısıtlamaları aktif
- **Test Data**: Non-existing ID'ler smallint sınırı içinde (max: 30000)