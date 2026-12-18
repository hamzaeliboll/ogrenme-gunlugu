# OSI Modeli ve 7 Katmanı

## Nerede karşılaştım?

OSI modeliyle Bilgisayar Mühendisliğine Giriş dersinde ve Siber Vatan eğitiminde karşılaştım.

## Ne öğrendim?

OSI modeli, bilgisayarlar arasındaki ağ iletişimini yedi katmana ayıran bir referans modelidir. Her katmanın farklı bir görevi vardır.

1. Fiziksel Katman: Bitlerin fiziksel ortam üzerinden iletilmesini sağlar.
2. Veri Bağı Katmanı: Yerel ağdaki cihazlar arasında veri aktarımını sağlar.
3. Ağ Katmanı: IP adresleme ve paketlerin yönlendirilmesinden sorumludur.
4. Taşıma Katmanı: Verinin uçlar arasında taşınmasını sağlar. TCP ve UDP bu katmandadır.
5. Oturum Katmanı: İletişim oturumlarının kurulmasını ve yönetilmesini sağlar.
6. Sunum Katmanı: Veri biçimlendirme, şifreleme ve sıkıştırma işlemleriyle ilgilenir.
7. Uygulama Katmanı: HTTP ve DNS gibi uygulama protokollerini kapsar.

## Örnek

Bir bilgisayardan web sitesine giriş yapıldığında veri iletişimi OSI modeline göre şu şekilde açıklanabilir:
```
7. Uygulama: HTTP isteği oluşturulur.
6. Sunum: Veriler şifrelenir.
5. Oturum: İletişim oturumu yönetilir.
4. Taşıma: Veriler TCP segmentlerine ayrılır.
3. Ağ: IP paketleri hedefe yönlendirilir.
2. Veri Bağı: Paketler çerçeveler halinde aktarılır.
1. Fiziksel: Bitler elektriksel veya kablosuz sinyallerle iletilir.
```
Alıcı tarafta veriler ters yönde işlenerek uygulamaya ulaştırılır. Bu örnek, ağ iletişiminin OSI modeliyle nasıl açıklanabileceğini göstermektedir.

## Kaynak

[OSI Referans Modeli Nedir?](https://siberataksavunma.com/osi-referans-modeli-nedir/)
