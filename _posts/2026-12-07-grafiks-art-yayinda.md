---
layout: post
title: "Grafiks.art Yayında: Çizgiler, Kurallar ve Arkasındaki Algoritmalar"
date: 2026-12-07

tags: [üretken sanat, hesaplamalı geometri, algoritmalar]
---

Uzun zamandır üzerinde çalıştığım üretken / hesaplamalı sanat galerisi artık yayında: **[grafiks-art.vercel.app](https://grafiks-art.vercel.app/)**

Galeride şu an 46 eser var. Hiçbiri hazır bir resim ya da video değil; hepsi sayfayı açtığınız anda tarayıcıda, birkaç satır matematikle yeniden çiziliyor.

<img src="/img/grafiks/galeri.png" alt="Grafiks.art galerisinin ana sayfası" width="720">

## Neyi amaçlıyorum?

**Tek kural, tek eser.** Her eser tek bir basit kuraldan doğuyor: bir ızgaranın altından kayan gürültü arazisi, çivilerin etrafına gerilen bir lastik, bir çemberin içinde dönen bir çark, bir resmin koyu yerinde kalınlaşan tek bir çizgi. Bir eser iki ayrı fikre ihtiyaç duyuyorsa, o iki ayrı eserdir.

**Siyah beyaz çizgi dili.** Beyaz zemin, ince çizgi, neredeyse hiç dolgu. Bilinçli bir tercih bu: renk ve doku olmayınca dikkat kuralın kendisinde kalıyor, sadelik de güçlü bir ifadeye dönüşüyor. Çıktılar bir kalemli çiziciye (plotter) verilebilecek gibi durmalı.

**Hesaplamalı geometri kökleri.** Dışbükey zarf, teğetler, kesişimler, döşemeler, Voronoi hücreleri. Piksel efektleri yerine kesin vektör çizimleri.

**Gündelik benzetmeler.** Eserleri mümkün olduğunca elle tutulur bir şeyle anlatmaya çalışıyorum: çivilere gerilmiş paket lastiği, spirograf oyuncağı, soğan katmanları, bir kutuya sıkışmış balonlar.

**Seyirci kuralla oynasın.** Her eserin yanında bir kontrol paneli var. Açıyı, yarıçapı, sıklığı değiştirip kuralın sonucu nasıl etkilediğini görebiliyorsunuz. Bir adım birden fazla şekilde yapılabiliyorsa birini seçip ötekileri saklamıyorum; hepsi panelde bir seçenek olarak duruyor.

<video src="/img/grafiks/islamic-tiling.mp4" width="640" autoplay loop muted playsinline></video>

Yukarıdaki İslami döşemede değişen tek şey bir açı. Aynı kural, açı kaydıkça bambaşka yıldızlar veriyor.

## Sadece görsel ve animasyon değil

Bu işin benim için asıl önemli tarafı şu: galeride yalnızca sonucu göstermek istemiyorum. Eserlerin çoğunun sağ alt köşesinde **"bunun arkasındaki algoritma"** düğmesi var. Düğme, o eserin nasıl yapıldığını adım adım anlatan bir yazıya götürüyor.

Örnek olarak Gerilen Lastik:

<video src="/img/grafiks/stretching-rubber.mp4" width="640" autoplay loop muted playsinline></video>

Eserde yuvarlak blokların etrafına bir lastik geriliyor. Yazısı ise bunu parçalarına ayırıyor: önce bloklar birer çiviye indirgenir ve çivilerin dışbükey zarfı bulunur, sonra bloklar yeniden kalınlaşır ve lastik bir yarıçap kadar dışarı kayar, en son da lastiğin yoluna çıkan bloklar ele alınır.

<img src="/img/grafiks/yazi-gerilen-lastik.png" alt="Gerilen Lastik yazısından bir adım: iki bloğa teğet geçen lastik ve yarıçap kaydırıcısı" width="560">

Bu yazılarda dikkat ettiğim birkaç şey var:

* **Şekiller eserle aynı koddan çiziliyor.** Yazıdaki şekil bir ekran görüntüsü değil; eseri çizen kuralın kendisi. Bu yüzden şekil ile eser birbirinden kopamıyor.
* **Şekillerle de oynanabiliyor.** Çoğu şeklin altında bir kaydırıcı ya da düğme var. Yarıçapı büyütüp lastiğin nasıl dışarı kaydığını kendiniz görüyorsunuz; metindeki sayılar da şekille birlikte değişiyor.
* **Adım adım.** Her yazı, o adımda yeni olan tek bir fikri anlatıyor. Amaç, okuyanın aynı eseri oturup kendisinin yazabilmesi.
* **Türkçe ve İngilizce.** Sitenin tamamı, kontrol panelleri ve yazılar dahil, iki dilde. Sağ üstteki TR / EN düğmesiyle değişiyor. Gece modu da var.

Şu an 37 eserin böyle bir yazısı var; kalanlar sırayla geliyor.

## Son eklenenler: resmi çizgiye çevirmek

En yeni seri, bir resmi tek bir kuralla çizgiye çeviriyor. Merkezden dışarı dönen tek bir spiral, resmin koyu yerlerinde kalınlaşıyor:

<video src="/img/grafiks/spiral-thickness.mp4" width="520" autoplay loop muted playsinline></video>

Aynı spiralin koyu yerlerde kesildiği ve titrediği iki kardeşi daha var. Hazır portre yerine bir yazı ya da kendi resminizi de verebilirsiniz; panelden "etkileşimli" kipi seçerseniz resim, fareyi gezdirdiğiniz yerde ortaya çıkıyor.

## Bakmak isterseniz

* Galeri: [grafiks-art.vercel.app](https://grafiks-art.vercel.app/)
* Gerilen Lastik: [eser](https://grafiks-art.vercel.app/stretched-tire/basic) ve [yazısı](https://grafiks-art.vercel.app/blog/stretching-rubber)
* İslami Döşeme: [eser](https://grafiks-art.vercel.app/tiling/islamic-tiling) ve [yazısı](https://grafiks-art.vercel.app/blog/islamic-tiling)
* Kalınlaşan Spiral: [eser](https://grafiks-art.vercel.app/spiral/thickness) ve [yazısı](https://grafiks-art.vercel.app/blog/spiral-thickness)

Bir eseri açın, panelden bir kaydırıcıyı oynatın, sonra da köşedeki düğmeden nasıl yapıldığına bakın. Fikir ve eleştirilerinizi duymak isterim.
