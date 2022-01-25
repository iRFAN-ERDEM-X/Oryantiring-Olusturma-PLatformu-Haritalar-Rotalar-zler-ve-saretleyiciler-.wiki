# Navigasyon Hesaplamaları ve Algoritmaları

# Oryantiring Oluşturma PLatformu (Haritalar, Rotalar, İzler ve İşaretleyiciler)

![](https://github.com/iRFAN-ERDEM-X/Oryantiring-Olusturma-PLatformu-Haritalar-Rotalar-zler-ve-saretleyiciler-/blob/main/Screenshot/546456546.jpg?raw=true)

**PYTHON Kurulumu**

![](https://github.com/iRFAN-ERDEM-X/Oryantiring-Olusturma-PLatformu-Haritalar-Rotalar-zler-ve-saretleyiciler-/blob/main/Screenshot/Screenshot_11.png?raw=true)

**PyCharm Community Edition Kurulumu**

![](https://github.com/iRFAN-ERDEM-X/Oryantiring-Olusturma-PLatformu-Haritalar-Rotalar-zler-ve-saretleyiciler-/blob/main/Screenshot/Screenshot_10.png?raw=true)


**Folium**

Folium , coğrafi verileri görselleştirmek için kullanılan bir Python kütüphanesidir. Kullanımı kolaydır ve yine de güçlü bir kütüphanedir. Folium, etkileşimli haritaları çizmek için önde gelen bir açık kaynaklı JavaScript kitaplığı olan Leaflet.js için bir Python sarmalayıcıdır .

![](https://cdn.analyticsvidhya.com/wp-content/uploads/2020/04/ft1.jpg)

* 
*  

Leaflet.js'nin gücüne ve Python'un sadeliğine sahiptir, bu da onu haritaları çizmek için mükemmel bir araç yapar. Folium, basitlik, performans ve kullanılabilirlik göz önünde bulundurularak tasarlanmıştır. Verimli çalışır, birçok eklentiyle genişletilebilir, güzel ve kullanımı kolay bir API'ye sahiptir.

Makinemize Folium Kurulumu
Folium, Google Colab ve Kaggle çekirdeklerinde yüklü olarak gelir. Ancak, sisteminizde varsayılan olarak Folium kurulu değilse, aşağıdaki komutu kullanarak kurabilirsiniz:

* pip install folium

![](https://github.com/iRFAN-ERDEM-X/Oryantiring-Olusturma-PLatformu-Haritalar-Rotalar-zler-ve-saretleyiciler-/blob/main/Screenshot/Screenshot_12.png?raw=true)


**GeoJSON**

Vektörleri web haritalarında görüntülemek için yaygın olarak kullanılan bir veri formatıdır. JavaScript'ten sözdizimi kullanarak veri yapılarını ifade etmek için basit ve minimalist bir format olan JavaScript nesne notasyonuna dayanır. GeoJSON'da bir vektör özelliği ve nitelikleri bir JavaScript nesnesi olarak temsil edilir ve geometri ve alanların kolayca ayrıştırılmasına olanak tanır.

## geojson.io MAP ile Koordinatların Belirlenmesi

geojson harita uygulaması ile istenilen rota harita üzerinde çizilip işaretlenerek otomatik koordinatlar belirlenir. Daha sonra oluşturulan koordinatlar istenilen formatta kaydedilir. Uygulamada kaydedilen format json olarak belirlenmiştir.

* 
* 

![](https://github.com/iRFAN-ERDEM-X/Oryantiring-Olusturma-PLatformu-Haritalar-Rotalar-zler-ve-saretleyiciler-/blob/main/Screenshot/Screenshot_6.png?raw=true)

![](https://github.com/iRFAN-ERDEM-X/Oryantiring-Olusturma-PLatformu-Haritalar-Rotalar-zler-ve-saretleyiciler-/blob/main/Screenshot/Screenshot_9.png?raw=true)


* 
* 

Daha sonra harita üzerine çizdirilen rota üzerinde python kodunda gerekli işlemler yapılarak istenilen koordinat noktalarına işaretler ve izler konulur. Kullanıcı bu ikonların yani harita üzerinde belirlenen işaretlerin üzerine gelip tıklayarak bu işaret ile alakalı görsel ve yazılı bilgilere ulaşabilir. Bu sayade oryantiring platformu ile bir bölgenin veya bölgelrein suç oranları, eğitim seviyeleri, belirlenen koordinat yerlerine ait bilgiler veya turizm amaçlı güvenilir önceden belirlenmiş rotaya uygun geziler, yön bulma, yerleşim yerine yakın bulunan alışveriş, yeme-içme, gezme yerlerinin belirlenmesi ve işaretlenmesi, koordinat çizilmesi, görsel ve yazılı bilgilerin oluşturulması gibi bir çok amaç için tasarlanıp kullanılabilir.
Ayrıca harita üzerinde çizdirilen yolların kalınlıkları ve renkleri, harita üzerine aktarılan ikonların yani işaretçi yerlerin renk ve görselleri python kodunda yapılacak değişikliklerle değiştirilebilmektedir.

* 
* 

![](https://github.com/iRFAN-ERDEM-X/Oryantiring-Olusturma-PLatformu-Haritalar-Rotalar-zler-ve-saretleyiciler-/blob/main/Screenshot/Screenshot_1.png?raw=true)

![](https://github.com/iRFAN-ERDEM-X/Oryantiring-Olusturma-PLatformu-Haritalar-Rotalar-zler-ve-saretleyiciler-/blob/main/Screenshot/Screenshot_2.png?raw=true)

# **Bir Koordinat Sisteminde Mesafe**
## **2B Koordinat Düzleminde Mesafe:**

![](https://github.com/iRFAN-ERDEM-X/Oryantiring-Olusturma-PLatformu-Haritalar-Rotalar-zler-ve-saretleyiciler-/blob/main/Screenshot/Screenshot_15.png?raw=true)

## **3B Koordinat Uzayındaki Mesafe:**

![](https://github.com/iRFAN-ERDEM-X/Oryantiring-Olusturma-PLatformu-Haritalar-Rotalar-zler-ve-saretleyiciler-/blob/main/Screenshot/Screenshot_16.png?raw=true)

## **Dünya Yüzeyindeki İki Nokta Arasındaki Mesafe**

Dünya yüzeyindeki iki nokta arasındaki mesafeyi bulmanın birkaç yolu vardır. Aşağıdakiler iki yaygın formüldür.

### **Haversine Formülü:**

![](https://github.com/iRFAN-ERDEM-X/Oryantiring-Olusturma-PLatformu-Haritalar-Rotalar-zler-ve-saretleyiciler-/blob/main/Screenshot/Screenshot_17.png?raw=true)

### **Lambert'in Formülü:**

![](https://github.com/iRFAN-ERDEM-X/Oryantiring-Olusturma-PLatformu-Haritalar-Rotalar-zler-ve-saretleyiciler-/blob/main/Screenshot/Screenshot_18.png?raw=true)

* 
* 

Gerçekleştirilen uygulama ile belirlenen iki koordinat noktası arasında python da yazılan kodlar ile kuş uçuşu rota çizimi yapılmakta ve bu iki rota arasındaki mesafe hesaplanmaktadır.

* 
* 

![](https://github.com/iRFAN-ERDEM-X/Oryantiring-Olusturma-PLatformu-Haritalar-Rotalar-zler-ve-saretleyiciler-/blob/main/Screenshot/Screenshot_3.png?raw=true)

![](https://github.com/iRFAN-ERDEM-X/Oryantiring-Olusturma-PLatformu-Haritalar-Rotalar-zler-ve-saretleyiciler-/blob/main/Screenshot/Screenshot_4.png?raw=true)

## Index.html

index.html sayfası, bir ziyaretçi siteyi istediğinde başka bir sayfa belirtilmemişse, bir web sitesinde gösterilen varsayılan sayfa için kullanılan en yaygın addır. Diğer bir deyişle index.html, web sitesinin ana sayfası için kullanılan isimdir.

## Site Mimarisi ve Index.html

Web siteleri, bir web sunucusundaki dizinlerin içinde oluşturulur. Web siteniz için her web sayfasını ayrı bir dosya olarak kaydetmelisiniz. Örneğin, "Hakkımızda" sayfanız about.html olarak kaydedilebilir ve "Bize Ulaşın" sayfanız contact.html olarak kaydedilebilir . Siteniz bu .html belgelerinden oluşacaktır. Bazen biri web sitesini ziyaret ettiğinde, URL için kullandıkları adreste bu belirli dosyalardan birini belirtmeden bunu yaparlar. 

## Tüm Dizinlerinizde index.html Sayfanız Olmalıdır

Web sitenizde bir dizininiz olduğunda, buna karşılık gelen bir index.html sayfasına sahip olmak en iyi uygulamadır. Belirli dizinlerin dizin sayfalarında herhangi bir gerçek sayfa bağlantısıyla içerik görüntülemeyi planlamıyor olsanız bile, dosyanın yerinde olması akıllı bir kullanıcı deneyimi hareketi ve bir güvenlik özelliğidir.

## İndex.html Gibi Varsayılan Bir Dosya Adı Kullanmak Aynı zamanda bir Güvenlik Özelliğidir

Çoğu web sunucusu, birisi varsayılan bir dosya olmadan bir dizine geldiğinde görünen dizin yapısıyla başlar. Bu görünüm, onlara, dizinler ve o klasördeki diğer dosyalar gibi, aksi takdirde gizlenecek olan web sitesi hakkındaki bilgileri gösterir. Bu şeffaflık bir sitenin geliştirilmesi sırasında yardımcı olabilir, ancak bir site yayına girdikten sonra dizin görüntülemeye izin vermek bir güvenlik açığı olabilir.

Bir dizine bir index.html dosyası koymazsanız, varsayılan olarak çoğu web sunucusu o dizindeki tüm dosyaların bir dosya listesini görüntüler. Bu davranış sunucu düzeyinde devre dışı bırakılabilse de, çalışması için sunucu yöneticisini dahil etmeniz gerektiği anlamına gelir.

## .HTML Dosyalarını Kullanmayan Siteler

Bir içerik yönetim sistemi tarafından desteklenen veya PHP veya ASP gibi daha sağlam programlama dilleri kullananlar gibi bazı web siteleri, yapılarında .html sayfaları kullanmayabilir. Bu siteler için, yine de bir varsayılan sayfanın belirtildiğinden emin olmak istersiniz ve bu sitedeki belirli dizinler için, açıklanan nedenlerle bir index.html (veya index.php, index.asp, vb.) sayfasına sahip olmak hala arzu edilir. üstünde.

![](https://github.com/iRFAN-ERDEM-X/Oryantiring-Olusturma-PLatformu-Haritalar-Rotalar-zler-ve-saretleyiciler-/blob/main/Screenshot/Screenshot_13.png?raw=true)

![](https://github.com/iRFAN-ERDEM-X/Oryantiring-Olusturma-PLatformu-Haritalar-Rotalar-zler-ve-saretleyiciler-/blob/main/Screenshot/Screenshot_14.png?raw=true)

* 
* 

Ayrıca tasarlanan uygulama Harita Genel Müdürlüğü Atlas Harita platformuna aktarılabilmektedir.

* 
* 

![](https://github.com/iRFAN-ERDEM-X/Oryantiring-Olusturma-PLatformu-Haritalar-Rotalar-zler-ve-saretleyiciler-/blob/main/Screenshot/Screenshot_5.png?raw=true)

![](https://github.com/iRFAN-ERDEM-X/Oryantiring-Olusturma-PLatformu-Haritalar-Rotalar-zler-ve-saretleyiciler-/blob/main/Screenshot/Screenshot_7.png?raw=true)

![](https://github.com/iRFAN-ERDEM-X/Oryantiring-Olusturma-PLatformu-Haritalar-Rotalar-zler-ve-saretleyiciler-/blob/main/Screenshot/Screenshot_8.png?raw=true)



