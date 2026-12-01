 Akıllı Ev Cihaz Yönetim Sistemi

Proje Açıklaması

Bu proje, C# programlama dili kullanılarak geliştirilen konsol tabanlı bir akıllı ev cihaz yönetim sistemidir. Projede lambalar, klimalar ve güvenlik sistemleri ortak bir cihaz yapısı üzerinden yönetilmektedir.

Projenin amacı; nesne yönelimli programlama (OOP) prensiplerini kullanarak cihaz ekleme, listeleme, açma, kapatma ve cihaz türlerine özel ayarlama işlemlerini gerçekleştirmektir.

 Proje Gereksinimleri

 1. Mevcut Özelliklerin Korunması

Birinci haftadaki projeden devam edilmelidir. Aşağıdaki özellikler çalışmaya devam etmelidir:

- Cihaz listeleme
- Cihaz ekleme
- Cihaz açma
- Cihaz kapatma
2. Soyut Cihaz Sınıfı

Birinci haftada kullanılan `Cihaz` sınıfı, bütün cihazların ortak özelliklerini taşıyan soyut (`abstract`) bir sınıfa dönüştürülmelidir.

Bu sınıfta aşağıdaki bilgiler tutulmalıdır:

- `Kimlik`
- `Ad`
- `AcikMi`
 3. Cihaz Sınıflarının Oluşturulması

Aşağıdaki sınıflar oluşturulmalı ve `Cihaz` sınıfından türetilmelidir:

- `Lamba`
- `Klima`
- `GuvenlikSistemi`
 4. Başlangıç Durumu

Yeni oluşturulan bütün cihazlar, birinci haftadaki projede olduğu gibi kapalı durumda başlamalıdır.

 5. Lamba Özellikleri

Lambaya `Parlaklik` özelliği eklenmelidir.

- Başlangıç değeri 50 olmalıdır.
- Yalnızca 1-100 arasındaki değerler kabul edilmelidir.
6. Klima Özellikleri

Klimaya `HedefSicaklik` özelliği eklenmelidir.

- Başlangıç değeri 24 °C olmalıdır.
- Yalnızca 16-30 °C arasındaki değerler kabul edilmelidir.

### 7. Ayarlanabilir Cihaz Arayüzü

Lamba ve klimanın ortak olarak ayarlanabilir cihazlar olduğunu ifade etmek için `IAyarlanabilir` adında bir interface oluşturulmalıdır.

Güvenlik sistemi bu interface'i kullanmamalıdır.

### 8. Cihaz Ayarlama Menüsü

Birinci haftadaki menüye **Cihaz Ayarla** seçeneği eklenmelidir.

### 9. Cihaz Ayarlama İşlemi

Cihaz ayarlama işleminde aşağıdaki kurallar uygulanmalıdır:

- Kullanıcıdan cihaz kimliği alınmalıdır.
- Cihaz bulunamazsa kullanıcı bilgilendirilmelidir.
- Kapalı durumdaki bir lamba veya klima ayarlanmamalıdır.
- Lamba seçildiğinde parlaklık değeri değiştirilmelidir.
- Klima seçildiğinde hedef sıcaklık değiştirilmelidir.
- Güvenlik sistemi seçildiğinde cihazın ayarlanabilir olmadığı belirtilmelidir.
 10. Geçersiz Değer Kontrolü

Geçersiz bir parlaklık veya sıcaklık değeri girildiğinde mevcut değer değiştirilmemelidir.
 11. Cihazların Listelenmesi

Cihazlar listelenirken cihaz türüne özel bilgiler de gösterilmelidir:

- **Lamba:** Parlaklık değeri
- **Klima:** Hedef sıcaklık değeri
- **Güvenlik Sistemi:** Açık/kapalı durumu

 Kullanılan OOP Prensipleri

- **Encapsulation (Kapsülleme):** Cihaz özelliklerinin kontrollü şekilde değiştirilmesi.
- **Inheritance (Kalıtım):** Lamba, Klima ve GuvenlikSistemi sınıflarının Cihaz sınıfından türetilmesi.
- **Abstraction (Soyutlama):** Ortak cihaz özelliklerinin abstract sınıfta toplanması.
- **Polymorphism (Çok Biçimlilik):** Farklı cihazların ortak metotlar üzerinden yönetilmesi.
- **Interface:** Ayarlanabilir cihazların ortak davranışının `IAyarlanabilir` arayüzüyle tanımlanması.

 Projenin Amacı

Bu proje ile C# dilinde sınıflar, nesneler, kalıtım, soyutlama, kapsülleme, çok biçimlilik ve interface kullanımı gibi temel nesne yönelimli programlama kavramlarının uygulanması amaçlanmaktadır.
