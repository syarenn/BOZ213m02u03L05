# BOZ213m02u03L05: 3.4.9 LAB Bir düzlem üzerindeki noktalar

## 1. Proje ne yapıyor?

Düzlem üzerindeki noktaların x ve y koordinatlarını
saklıyor ve iki nokta arasındaki mesafeyi hesaplıyor.

## 2. Proje neden faydalıdır?

Nesne tabanlı programlama, gizli özellikler,
matematiksel hesaplamalar ve nesnelerin metotlara
parametre olarak verilmesini öğrenmeyi sağlar.

## 3. Projede hangi yapılar kullanılmıştır?

- import math: Matematik modülünü programa dahil eder.
- class: Sınıf oluşturmak için kullanılır.
- self: Nesnenin kendi özelliklerine ve metotlarına erişir.
- __init__(): Nesnenin başlangıç değerlerini belirler.
- __x ve __y: Koordinatları saklayan gizli özelliklerdir.
- float(): Sayıları ondalıklı sayı türüne dönüştürür.
- getx(): Noktanın x koordinatını döndürür.
- gety(): Noktanın y koordinatını döndürür.
- math.hypot(): Dik üçgenin hipotenüs uzunluğunu hesaplar.
- distance_from_xy(): Verilen koordinatlar ile mevcut
  nokta arasındaki mesafeyi hesaplar.
- distance_from_point(): İki Point nesnesi arasındaki
  mesafeyi hesaplar.
- return: Metodun sonucunu döndürür.
- print(): Sonucu ekrana yazdırır.

## 4. Proje nasıl çalışır?

Point sınıfında x ve y koordinatları gizli özellikler
olarak tanımlanır. Varsayılan değerleri 0.0'dır.

getx() ve gety() metotları koordinatları döndürür.

distance_from_xy() metodu iki noktanın koordinatları
arasındaki farkları hesaplar ve math.hypot()
fonksiyonuyla noktalar arasındaki mesafeyi bulur.

distance_from_point() metodu başka bir Point
nesnesinin koordinatlarını alarak iki nokta
arasındaki mesafeyi hesaplar.

## 5. Proje nasıl çalıştırılır?

Python ortamında kod çalıştırılır.
Kullanıcıdan herhangi bir veri alınmaz.
math modülü Python'un standart kütüphanesinde
bulunduğundan ek kurulum gerektirmez.

Beklenen çıktı:

1.4142135623730951
1.4142135623730951

## 6. Kullanıcılar nereden yardım alabilir?

Python dokümantasyonundan ve ders materyallerinden
yardım alabilirler.

## 7. Projeyi kim geliştirdi?

Nesne Tabanlı Programlama dersi kapsamında
geliştirilmiştir.

## Lisans (License)

Bu proje MIT lisansı altında lisanslanmıştır.
