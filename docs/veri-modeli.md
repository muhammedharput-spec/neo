# STAJ360 — Veri Modeli Taslağı (12 Tablo + Kısıtlar)

Bu doküman, STAJ360 SRS Bölüm 7 veri sözlüğünü ve alınan kararları temel alır.
Django iskeleti birleştiğinde `models.py` ve ilk migration bu yapıya göre oluşturulacaktır.

## 1. Kullanicilar
- Amaç: Kullanıcı kimliği, rolü ve firma eşleşmesini tutar.
- Alanlar: `kullanici_id`, `ad`, `soyad`, `eposta`, `parola_hash`, `rol`, `firma_id`, `aktif_mi`, `olusturulma_zamani`
- FK: `firma_id` -> `Firmalar` (`FIR` için zorunlu)
- UNIQUE / Kural: `eposta` UNIQUE; tek rol (`OGR`/`FIR`/`KOM`/`KOO`/`ADM`); `aktif_mi` varsayılan `true`.

## 2. OgrenciProfilleri
- Amaç: Öğrencinin akademik profil bilgilerini saklar.
- Alanlar: `ogrenci_id`, `kullanici_id`, `ogrenci_no`, `bolum`, `program`, `sinif`, `telefon`
- FK: `kullanici_id` -> `Kullanicilar`
- UNIQUE / Kural: `kullanici_id` UNIQUE, `ogrenci_no` UNIQUE; yalnızca `OGR` rolüyle eşleşir; `sinif` öneri 1-4.

## 3. Firmalar
- Amaç: Staj yapılan kurum/işletme bilgilerini ve onay durumunu tutar.
- Alanlar: `firma_id`, `unvan`, `sektor`, `adres`, `iletisim_eposta`, `onay_durumu`
- FK: Yok
- UNIQUE / Kural: `onay_durumu` (`BEKLIYOR`/`ONAYLI`/`PASIF`); `PASIF` firma yeni ilan açamaz.

## 4. StajDonemleri
- Amaç: Dönem tarih aralıklarını ve asgari iş günü parametresini tutar.
- Alanlar: `donem_id`, `donem_adi`, `basvuru_baslangic`, `basvuru_bitis`, `staj_baslangic`, `staj_bitis`, `asgari_is_gunu`, `aktif_mi`
- FK: Yok
- UNIQUE / Kural: Başlangıç `<=` bitiş; `asgari_is_gunu` pozitif olmalı ve sabit değerle hardcode edilmez.

## 5. StajIlanlari
- Amaç: Dönem ve firmaya bağlı staj ilanlarını ve kontenjanı tutar.
- Alanlar: `ilan_id`, `firma_id`, `donem_id`, `baslik`, `aciklama`, `kontenjan`, `son_basvuru_tarihi`, `durum`
- FK: `firma_id` -> `Firmalar`, `donem_id` -> `StajDonemleri`
- UNIQUE / Kural: `kontenjan > 0`; `son_basvuru_tarihi` dönem içinde olmalı; `durum` (`TASLAK`/`AKTIF`/`KAPALI`); kontenjan tüketimi onaylarla hesaplanır.

## 6. Basvurular
- Amaç: Öğrencinin ilana yaptığı başvuruları ve başvuru durumunu tutar.
- Alanlar: `basvuru_id`, `ogrenci_id`, `ilan_id`, `basvuru_tarihi`, `durum`, `guncellenme_zamani`
- FK: `ogrenci_id` -> `OgrenciProfilleri`, `ilan_id` -> `StajIlanlari`
- UNIQUE / Kural: `UNIQUE(ogrenci_id, ilan_id)`; durum (`TASLAK`/`GÖNDERİLDİ`/`İNCELEMEDE`/`EKSİK_BELGE`/`ONAYLANDI`/`REDDEDİLDİ`/`İPTAL`); düzeltmeler yeni başvuru açmaz.

## 7. Belgeler
- Amaç: Başvuruya yüklenen belgeleri, sürümleri ve inceleme durumunu tutar.
- Alanlar: `belge_id`, `basvuru_id`, `belge_turu`, `dosya_yolu`, `versiyon`, `kontrol_durumu`, `kontrol_eden_id`, `yuklenme_zamani`
- FK: `basvuru_id` -> `Basvurular`, `kontrol_eden_id` -> `Kullanicilar`
- UNIQUE / Kural: `UNIQUE(basvuru_id, belge_turu, versiyon)`; `versiyon >= 1`; `kontrol_durumu` (`BEKLIYOR`/`UYGUN`/`EKSIK`/`RED`); herkese açık dosya URL'si yok.

## 8. StajKayitlari
- Amaç: Ön onayı tamamlanan başvurudan açılan staj kaydını ve durumunu tutar.
- Alanlar: `staj_id`, `basvuru_id`, `plan_baslangic`, `plan_bitis`, `gercek_baslangic`, `gercek_bitis`, `durum`
- FK: `basvuru_id` -> `Basvurular`
- UNIQUE / Kural: `basvuru_id` UNIQUE (başvuru başına tek staj); plan tarihleri sıralı; `durum` (`PLANLANDI`/`DEVAM_EDİYOR`/`SON_INCELEME`/`BAŞARILI`/`BAŞARISIZ`); yalnız onaylı başvurudan açılır.

## 9. StajGunlukleri
- Amaç: Stajyerin gün bazlı faaliyet açıklamalarını ve inceleme durumunu tutar.
- Alanlar: `gunluk_id`, `staj_id`, `tarih`, `aciklama`, `inceleme_durumu`
- FK: `staj_id` -> `StajKayitlari`
- UNIQUE / Kural: `UNIQUE(staj_id, tarih)`; `tarih` staj aralığında olmalı; `inceleme_durumu` (`BEKLIYOR`/`INCELENDI`); günlük ve devam ayrı tutulur.

## 10. DevamKayitlari
- Amaç: Günlük devam/izleme kayıtlarını ve firma doğrulamasını tutar.
- Alanlar: `devam_id`, `staj_id`, `tarih`, `durum`, `dogrulayan_id`, `aciklama`
- FK: `staj_id` -> `StajKayitlari`, `dogrulayan_id` -> `Kullanicilar` (`FIR`)
- UNIQUE / Kural: `UNIQUE(staj_id, tarih)`; `tarih` staj aralığında; `durum` (`ONAYLI`/`DEVAMSIZ`/`BEKLIYOR`); geçerli gün yalnız `ONAYLI` kayıtla artar.

## 11. FirmaDegerlendirmeleri
- Amaç: Firma yetkilisinin stajyer için verdiği tekil puan ve görüşü tutar.
- Alanlar: `degerlendirme_id`, `staj_id`, `firma_yetkilisi_id`, `puan`, `yorum`, `degerlendirme_tarihi`
- FK: `staj_id` -> `StajKayitlari`, `firma_yetkilisi_id` -> `Kullanicilar` (`FIR`)
- UNIQUE / Kural: `staj_id` UNIQUE (staj başına tek değerlendirme); `puan` 0-100 arası; değerlendiren kullanıcı ilanın firmasıyla eşleşmeli.

## 12. KomisyonKararlari
- Amaç: Ön ve nihai aşamadaki komisyon kararlarını gerekçe ve tarihle geçmiş olarak tutar.
- Alanlar: `karar_id`, `basvuru_id`, `karar_veren_id`, `asama`, `karar`, `gerekce`, `karar_zamani`
- FK: `basvuru_id` -> `Basvurular`, `karar_veren_id` -> `Kullanicilar` (`KOM`)
- UNIQUE / Kural: `asama` (`ON_BASVURU`/`NIHAI`); `karar` (`ONAY`/`RET`/`EKSIK`/`BAŞARILI`/`BAŞARISIZ`); geçmiş kararlar silinmez.

## Notlar ve Açık Noktalar
- Kontenjan rezervasyonu (BR-03) için veri modelinde ayrı rezervasyon karşılığı netleştirilecek.
- Komisyon-dönem eşleşmesi için tablo/kural netleştirilecek.
- Zorunlu belge türleri ve ön onay / nihai karar ayrımı netleştirilecek.
