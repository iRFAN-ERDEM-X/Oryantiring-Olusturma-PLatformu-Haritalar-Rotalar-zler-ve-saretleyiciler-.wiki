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



