# Başkent Üniversitesi Kampüs Etkinlik Sistemi (YBS212)

Başkent Üniversitesi **YBS212 Veri Tabanı Yönetim Sistemleri** dersi kapsamında hazırlanan **Kampüs Etkinlik Sistemi** projesinin ilerleme ve sonuç raporlarını içeren GitHub deposudur.

## Proje Özeti

Üniversite bünyesindeki etkinliklerin merkezi olarak yönetilmesi, öğrenci/personel kullanıcıların etkinlikleri görüntüleyip kayıt olabilmesi ve yöneticilerin etkinlik, duyuru, yorum ve katılımcı raporlarını kontrol edebilmesi amacıyla tasarlanmış ilişkisel veri tabanı çalışmasıdır. Analiz ve modelleme adımları tamamlanmış, şema **1NF / 2NF / 3NF** normalizasyon kurallarına göre düzenlenmiş ve **MySQL Workbench** üzerinde fiziksel olarak uygulanmıştır.

## Ekip ve Görev Dağılımı

- **Elif Kartal** (22496032) — Takım Lideri (T-1)
- **Samet Berat Gürbüz** (22399874) — Takım Üyesi (Ü-1)
- **Ahmet Vedat Tufan** (22597690) — Takım Üyesi (Ü-2)
- **Ali Kamil Serbest** (22497029) — Takım Üyesi (Ü-3)

## Kapsanan Aşamalar ve Raporlar

- **İlerleme Raporu:** İhtiyaç analizi, Fiil-İsim (Verb-Noun) analizi, UML Use Case / Activity diyagramları, Seviye-1 ve Seviye-2 Veri Akışı Diyagramları (DFD), E-R/UML modelleme ve 1NF–3NF normalizasyon adımları.
- **Sonuç Raporu (Mayıs 2025):** Kavramsal ve mantıksal modellemenin devamı, MySQL Workbench EER diyagramları, `CREATE TABLE` ile fiziksel oluşturma, `INSERT` / `SELECT` (INNER JOIN) / `UPDATE` / `DELETE` testleri ve Forward/Reverse Engineering SQL şema betikleri.

## Veri Tabanı Yapısı (MySQL / `kampusetkinlik`)

- **Temel Tablolar:** `Rol` / `Roller`, `Kullanici` / `Kullanicilar`, `Etkinlik` / `Etkinlikler`, `Kayit` / `Kayitlar`
- **Genişletilmiş Model Varlıkları:** `Duyuru`, `Yorum` (etkinlik bazlı duyuru ve yorum ilişkileri)
- **Normalizasyon:** Atomik alanlar (1NF), kısmi bağımlılıkların giderilmesi (2NF) ve rol/bölüm/fakülte ayrımıyla geçişli bağımlılıkların azaltılması (3NF).

## Depo Dosyaları

- `Başkent Üniversitesi Kampüs Etkinlik Sistemi İlerleme Raporu.pdf`
- `Başkent Üniversitesi Kampüs Etkinlik Sistemi Sonuç Raporu.pdf`
