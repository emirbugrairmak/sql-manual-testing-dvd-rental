# business-requirements.md

# İş Gereksinimleri (10 adet)

## BR-01 — Rental kayıtları geçerli müşteri/stok/çalışan referansı ile oluşturulmalı
**Priority:** P1  
**Risk/Impact:** Kiralama kayıtları bozulursa gelir/kiralama geçmişi ve envanter takibi çöker.  
**Açıklama:** Her rental kaydı geçerli customer, inventory ve staff ile ilişkili olmalı.  
**Acceptance Criteria:**
- rental.customer_id -> customer.customer_id mevcut olmalı
- rental.inventory_id -> inventory.inventory_id mevcut olmalı
- rental.staff_id -> staff.staff_id mevcut olmalı
- rental.rental_date NULL olmamalı  
**Related tables:** rental, customer, inventory, staff

## BR-02 — İade kuralı: return_date NULL olabilir ama rental_date’ten önce olamaz
**Priority:** P1  
**Risk/Impact:** İade tarihleri hatalıysa ceza/borç ve raporlama yanlış olur.  
**Açıklama:** return_date, iade edilmediyse NULL; iade edildiyse rental_date’e eşit veya ondan büyük olmalı.  
**Acceptance Criteria:**
- return_date IS NULL OR return_date >= rental_date  
**Related tables:** rental

## BR-03 — Ödeme kuralı: payment referansları geçerli olmalı ve amount > 0 olmalı
**Priority:** P1  
**Risk/Impact:** Ödeme hataları doğrudan finansal raporlama ve tahsilatı etkiler.  
**Açıklama:** payment kaydı geçerli rental/customer/staff’e bağlı olmalı. amount 0 olamaz.  
**Acceptance Criteria:**
- payment.customer_id -> customer.customer_id mevcut
- payment.staff_id -> staff.staff_id mevcut
- payment.rental_id -> rental.rental_id mevcut
- payment.amount > 0
- payment.payment_date >= rental.rental_date  
**Related tables:** payment, rental, customer, staff

## BR-04 — Müşteri aktiflik durumu tutarlı olmalı (activebool vs active)
**Priority:** P2  
**Risk/Impact:** Aktif/pasif müşteri yanlış görünür; kampanya/engelleme süreçleri bozulur.  
**Açıklama:** activebool ve active alanları çelişmemeli.  
**Acceptance Criteria:**
- activebool = true  => active = 1
- activebool = false => active = 0 (veya NULL)  
**Related tables:** customer

## BR-05 — Her film tam olarak 1 kategoriye bağlı olmalı
**Priority:** P2  
**Risk/Impact:** Kategori raporları ve “kategoriye göre listeleme” bozulur.  
**Açıklama:** film_category her film için 1 satır barındırmalı.  
**Acceptance Criteria:**
- Her film için film_category kaydı sayısı = 1
- film_category.category_id geçerli category.category_id olmalı  
**Related tables:** film, film_category, category

## BR-06 — Her film en az 1 aktöre bağlı olmalı
**Priority:** P2  
**Risk/Impact:** Film detay sayfası/arama ve içerik kalitesi düşer.  
**Açıklama:** film_actor ile her film en az 1 aktörle ilişkilendirilmeli.  
**Acceptance Criteria:**
- Her film için film_actor kaydı sayısı >= 1  
**Related tables:** film, film_actor, actor

## BR-07 — Email’i olan müşterilerde email benzersiz olmalı
**Priority:** P3  
**Risk/Impact:** İletişim / üyelik / bildirim süreçlerinde karışıklık olur.  
**Açıklama:** Email NULL olabilir; fakat dolu ise tekrarlı olmamalı.  
**Acceptance Criteria:**
- email IS NOT NULL olan kayıtlarda aynı email 2 kez geçmemeli  
**Related tables:** customer

## BR-08 — Inventory kayıtları geçerli film ve store’a bağlı olmalı
**Priority:** P3  
**Risk/Impact:** Stok yanlışsa kiralama/raporlar yanlış çıkar.  
**Açıklama:** inventory.film_id ve inventory.store_id referansları geçerli olmalı.  
**Acceptance Criteria:**
- inventory.film_id -> film.film_id mevcut
- inventory.store_id -> store.store_id mevcut  
**Related tables:** inventory, film, store

## BR-09 — Store manager kuralı: manager_staff_id store ile uyumlu ve benzersiz olmalı
**Priority:** P4  
**Risk/Impact:** Yönetici ataması ve yetki/raporlama tutarsız olur.  
**Açıklama:** Bir staff yalnızca 1 store’un yöneticisi olabilir; yönetici aynı store’da çalışmalı.  
**Acceptance Criteria:**
- store.manager_staff_id benzersiz olmalı
- store.store_id = staff.store_id (manager için)  
**Related tables:** store, staff

## BR-10 — Audit kuralı: customer güncellemesinde last_update otomatik güncellenmeli
**Priority:** P4  
**Risk/Impact:** “Son güncelleme” izlenemez; audit ve debug zorlaşır.  
**Açıklama:** customer tablosunda update olunca last_update değişmeli (trigger).  
**Acceptance Criteria:**
- UPDATE sonrası customer.last_update değişmiş olmalı  
**Related tables:** customer
