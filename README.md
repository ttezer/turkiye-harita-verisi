<div align="center">

<img src="./assets/turk-bayragi.svg" alt="Türk bayrağı" width="132">

# Türkiye Harita Verisi

**Tüm Türkiye'nin bölge, il, ilçe ve mahalle haritaları. 18 formatta, doğrudan tarayıcıdan.**

[![Canlı site](https://img.shields.io/badge/Canl%C4%B1_site-A%C3%A7-1768f0?style=for-the-badge)](https://ttezer.github.io/turkiye-harita-verisi/) [![Yıldız](https://img.shields.io/github/stars/ttezer/turkiye-harita-verisi?style=for-the-badge&label=Y%C4%B1ld%C4%B1z&color=f5b301)](https://github.com/ttezer/turkiye-harita-verisi/stargazers) [![Kod lisansı](https://img.shields.io/badge/Kod-MIT-16a34a?style=for-the-badge)](./LICENSE.md) ![Format](https://img.shields.io/badge/Format-18-e11d48?style=for-the-badge)

[![Türkiye Harita Verisi ekran görüntüsü](./assets/onizleme.jpg)](https://ttezer.github.io/turkiye-harita-verisi/)

| 7 | 81 | 973 | 50.723 | 18 |
| :---: | :---: | :---: | :---: | :---: |
| **Bölge** | **İl** | **İlçe** | **Mahalle, köy ve OSB** | **Format** |

</div>

## 🚀 Nasıl kullanılır?

1. **[Siteyi aç](https://ttezer.github.io/turkiye-harita-verisi/)**; kurulum ve üyelik yok.
2. **Kapsamı ve detayı seç:** Türkiye, bölge veya il; istersen tek bir ilçe.
3. **Formatı seç**, dosyada olacak alanları işaretle.
4. **İndir.** Dosya tarayıcında hazırlanır.

## 📦 Formatlar

| Kullanım | Formatlar |
| --- | --- |
| 🌍 **Web haritası** | GeoJSON · TopoJSON · JSON · React Component |
| 🧭 **CBS / GIS** | Shapefile · GeoPackage · GML · KML · KMZ · OSM XML |
| 📐 **CAD** | DXF (Netcad uyumlu alanlarla) |
| 📊 **Tablo ve veritabanı** | CSV · XLSX · SQL · WKT |
| 🎨 **Görsel ve baskı** | SVG · PNG · PDF |

## 💻 Kodla kullan

Dosyaları indirmeden, doğrudan bağlantıyla da okuyabilirsin:

```js
const url = 'https://ttezer.github.io/turkiye-harita-verisi/dist/geojson/mahalle-geometrileri-by-district-v2/TR-D-35-005.geojson';
const mahalleler = await fetch(url).then((yanit) => yanit.json());

console.log(mahalleler.features.length); // 139 (İzmir, Bergama)
```

| Veri | Dosya |
| --- | --- |
| Bölgeler | [`dist/geojson/regions.geojson`](./dist/geojson/regions.geojson) |
| İller | [`dist/geojson/provinces.geojson`](./dist/geojson/provinces.geojson) |
| İlçeler | [`dist/geojson/districts.geojson`](./dist/geojson/districts.geojson) |
| Mahalleler, ilçe başına bir dosya | [`dist/geojson/mahalle-geometrileri-by-district-v2/`](./dist/geojson/mahalle-geometrileri-by-district-v2) |

İlçe kodları (`TR-D-35-005` gibi) [`dist/json/districts.json`](./dist/json/districts.json) içinde.

## 🧬 Veri yapısı

Mahalle dosyalarındaki her kayıtta aynı 8 alan bulunur:

```json
{
  "id": "TR-Y-35-005-M-0011",
  "name": "Atatürk",
  "type": "mahalle",
  "district_id": "TR-D-35-005",
  "district_name": "Bergama",
  "province_id": "TR-P-35",
  "province_name": "İzmir",
  "source": "Manuel Kaynak"
}
```

`type` alanı üç değer alır: `mahalle` (32.345), `koy` (18.204) ve `osb` (174).

## 📍 Kapsam

**Tüm Türkiye, her formatta:**

| Katman | Kapsam | Oran |
| --- | ---: | ---: |
| İl | 81 / 81 | **%100** |
| İlçe | 973 / 973 | **%100** |
| Mahalle verisi bulunan ilçe | 973 / 973 | **%100** |

<details>
<summary><b>İl il ilçe ve kayıt sayıları</b></summary>

| İl | İlçe | Kayıt | İl | İlçe | Kayıt | İl | İlçe | Kayıt |
| --- | ---: | ---: | --- | ---: | ---: | --- | ---: | ---: |
| Adana | 15 | 833 | Edirne | 9 | 352 | Malatya | 13 | 722 |
| Adıyaman | 9 | 631 | Elazığ | 11 | 706 | Manisa | 17 | 1.093 |
| Afyonkarahisar | 18 | 856 | Erzurum | 20 | 1.187 | Mardin | 10 | 706 |
| Ağrı | 8 | 664 | Erzincan | 9 | 683 | Mersin | 13 | 811 |
| Aksaray | 8 | 335 | Eskişehir | 14 | 542 | Muğla | 13 | 574 |
| Amasya | 7 | 480 | Gaziantep | 9 | 783 | Muş | 6 | 494 |
| Ankara | 25 | 1.434 | Giresun | 16 | 762 | Nevşehir | 8 | 278 |
| Antalya | 19 | 917 | Gümüşhane | 6 | 396 | Niğde | 6 | 240 |
| Ardahan | 6 | 266 | Hakkari | 5 | 199 | Ordu | 19 | 771 |
| Artvin | 9 | 366 | Hatay | 15 | 601 | Osmaniye | 7 | 295 |
| Aydın | 17 | 674 | Iğdır | 4 | 200 | Rize | 12 | 559 |
| Balıkesir | 20 | 1.134 | Isparta | 13 | 423 | Sakarya | 16 | 674 |
| Bartın | 4 | 313 | İstanbul | 39 | 974 | Samsun | 17 | 1.258 |
| Batman | 6 | 432 | İzmir | 30 | 1.317 | Siirt | 7 | 346 |
| Bayburt | 3 | 199 | Kahramanmaraş | 11 | 724 | Sinop | 9 | 517 |
| Bilecik | 8 | 310 | Karabük | 6 | 358 | Sivas | 17 | 1.495 |
| Bingöl | 8 | 394 | Karaman | 6 | 292 | Şanlıurfa | 13 | 1.469 |
| Bitlis | 7 | 479 | Kars | 8 | 441 | Şırnak | 7 | 340 |
| Bolu | 9 | 581 | Kastamonu | 20 | 1.228 | Tekirdağ | 11 | 388 |
| Burdur | 11 | 324 | Kayseri | 16 | 711 | Tokat | 12 | 943 |
| Bursa | 17 | 1.074 | Kırıkkale | 9 | 270 | Trabzon | 18 | 716 |
| Çanakkale | 12 | 658 | Kırklareli | 8 | 287 | Tunceli | 8 | 410 |
| Çankırı | 12 | 474 | Kırşehir | 7 | 320 | Uşak | 6 | 321 |
| Çorum | 14 | 886 | Kilis | 4 | 230 | Van | 13 | 697 |
| Denizli | 19 | 617 | Kocaeli | 12 | 472 | Yalova | 6 | 94 |
| Diyarbakır | 17 | 1.057 | Konya | 31 | 1.143 | Yozgat | 14 | 792 |
| Düzce | 8 | 394 | Kütahya | 13 | 774 | Zonguldak | 8 | 563 |

</details>

<details>
<summary><b>81 il ve 973 ilçenin tam listesi</b></summary>

- **Adana:** Aladağ, Ceyhan, Çukurova, Feke, İmamoğlu, Karaisalı, Karataş, Kozan, Pozantı, Saimbeyli, Sarıçam, Seyhan, Tufanbeyli, Yumurtalık, Yüreğir
- **Adıyaman:** Adıyaman, Besni, Çelikhan, Gerger, Gölbaşı, Kâhta, Samsat, Sincik, Tut
- **Afyonkarahisar:** Afyonkarahisar, Başmakçı, Bayat, Bolvadin, Çay, Çobanlar, Dazkırı, Dinar, Emirdağ, Evciler, Hocalar, İhsaniye, İscehisar, Kızılören, Sandıklı, Sinanpaşa, Sultandağı, Şuhut
- **Ağrı:** Ağrı, Diyadin, Doğubayazıt, Eleşkirt, Hamur, Patnos, Taşlıçay, Tutak
- **Aksaray:** Ağaçören, Aksaray, Eskil, Gülağaç, Güzelyurt, Ortaköy, Sarıyahşi, Sultanhanı
- **Amasya:** Amasya, Göynücek, Gümüşhacıköy, Hamamözü, Merzifon, Suluova, Taşova
- **Ankara:** Akyurt, Altındağ, Ayaş, Bala, Beypazarı, Çamlıdere, Çankaya, Çubuk, Elmadağ, Etimesgut, Evren, Gölbaşı, Güdül, Haymana, Kahramankazan, Kalecik, Keçiören, Kızılcahamam, Mamak, Nallıhan, Polatlı, Pursaklar, Sincan, Şereflikoçhisar, Yenimahalle
- **Antalya:** Akseki, Aksu, Alanya, Demre, Döşemealtı, Elmalı, Finike, Gazipaşa, Gündoğmuş, İbradı, Kaş, Kemer, Kepez, Konyaaltı, Korkuteli, Kumluca, Manavgat, Muratpaşa, Serik
- **Ardahan:** Ardahan, Çıldır, Damal, Göle, Hanak, Posof
- **Artvin:** Ardanuç, Arhavi, Artvin, Borçka, Hopa, Kemalpaşa, Murgul, Şavşat, Yusufeli
- **Aydın:** Bozdoğan, Buharkent, Çine, Didim, Efeler, Germencik, İncirliova, Karacasu, Karpuzlu, Koçarlı, Köşk, Kuşadası, Kuyucak, Nazilli, Söke, Sultanhisar, Yenipazar
- **Balıkesir:** Altıeylül, Ayvalık, Balya, Bandırma, Bigadiç, Burhaniye, Dursunbey, Edremit, Erdek, Gömeç, Gönen, Havran, İvrindi, Karesi, Kepsut, Manyas, Marmara, Savaştepe, Sındırgı, Susurluk
- **Bartın:** Amasra, Bartın, Kurucaşile, Ulus
- **Batman:** Batman, Beşiri, Gercüş, Hasankeyf, Kozluk, Sason
- **Bayburt:** Aydıntepe, Bayburt, Demirözü
- **Bilecik:** Bilecik, Bozüyük, Gölpazarı, İnhisar, Osmaneli, Pazaryeri, Söğüt, Yenipazar
- **Bingöl:** Adaklı, Bingöl, Genç, Karlıova, Kiğı, Solhan, Yayladere, Yedisu
- **Bitlis:** Adilcevaz, Ahlat, Bitlis, Güroymak, Hizan, Mutki, Tatvan
- **Bolu:** Bolu, Dörtdivan, Gerede, Göynük, Kıbrıscık, Mengen, Mudurnu, Seben, Yeniçağa
- **Burdur:** Ağlasun, Altınyayla, Bucak, Burdur, Çavdır, Çeltikçi, Gölhisar, Karamanlı, Kemer, Tefenni, Yeşilova
- **Bursa:** Büyükorhan, Gemlik, Gürsu, Harmancık, İnegöl, İznik, Karacabey, Keles, Kestel, Mudanya, Mustafakemalpaşa, Nilüfer, Orhaneli, Orhangazi, Osmangazi, Yenişehir, Yıldırım
- **Çanakkale:** Ayvacık, Bayramiç, Biga, Bozcaada, Çan, Çanakkale, Eceabat, Ezine, Gelibolu, Gökçeada, Lâpseki, Yenice
- **Çankırı:** Atkaracalar, Bayramören, Çankırı, Çerkeş, Eldivan, Ilgaz, Kızılırmak, Korgun, Kurşunlu, Orta, Şabanözü, Yapraklı
- **Çorum:** Alaca, Bayat, Boğazkale, Çorum, Dodurga, İskilip, Kargı, Lâçin, Mecitözü, Oğuzlar, Ortaköy, Osmancık, Sungurlu, Uğurludağ
- **Denizli:** Acıpayam, Babadağ, Baklan, Bekilli, Beyağaç, Bozkurt, Buldan, Çal, Çameli, Çardak, Çivril, Güney, Honaz, Kale, Merkezefendi, Pamukkale, Sarayköy, Serinhisar, Tavas
- **Diyarbakır:** Bağlar, Bismil, Çermik, Çınar, Çüngüş, Dicle, Eğil, Ergani, Hani, Hazro, Kayapınar, Kocaköy, Kulp, Lice, Silvan, Sur, Yenişehir
- **Düzce:** Akçakoca, Cumayeri, Çilimli, Düzce, Gölyaka, Gümüşova, Kaynaşlı, Yığılca
- **Edirne:** Edirne, Enez, Havsa, İpsala, Keşan, Lalapaşa, Meriç, Süloğlu, Uzunköprü
- **Elazığ:** Ağın, Alacakaya, Arıcak, Baskil, Elazığ, Karakoçan, Keban, Kovancılar, Maden, Palu, Sivrice
- **Erzincan:** Çayırlı, Erzincan, İliç, Kemah, Kemaliye, Otlukbeli, Refahiye, Tercan, Üzümlü
- **Erzurum:** Aşkale, Aziziye, Çat, Hınıs, Horasan, İspir, Karaçoban, Karayazı, Köprüköy, Narman, Oltu, Olur, Palandöken, Pasinler, Pazaryolu, Şenkaya, Tekman, Tortum, Uzundere, Yakutiye
- **Eskişehir:** Alpu, Beylikova, Çifteler, Günyüzü, Han, İnönü, Mahmudiye, Mihalgazi, Mihalıççık, Odunpazarı, Sarıcakaya, Seyitgazi, Sivrihisar, Tepebaşı
- **Gaziantep:** Araban, İslahiye, Karkamış, Nizip, Nurdağı, Oğuzeli, Şahinbey, Şehitkamil, Yavuzeli
- **Giresun:** Alucra, Bulancak, Çamoluk, Çanakçı, Dereli, Doğankent, Espiye, Eynesil, Giresun, Görele, Güce, Keşap, Piraziz, Şebinkarahisar, Tirebolu, Yağlıdere
- **Gümüşhane:** Gümüşhane, Kelkit, Köse, Kürtün, Şiran, Torul
- **Hakkari:** Çukurca, Derecik, Hakkari, Şemdinli, Yüksekova
- **Hatay:** Altınözü, Antakya, Arsuz, Belen, Defne, Dörtyol, Erzin, Hassa, İskenderun, Kırıkhan, Kumlu, Payas, Reyhanlı, Samandağ, Yayladağı
- **Iğdır:** Aralık, Iğdır, Karakoyunlu, Tuzluca
- **Isparta:** Aksu, Atabey, Eğirdir, Gelendost, Gönen, Isparta, Keçiborlu, Senirkent, Sütçüler, Şarkikaraağaç, Uluborlu, Yalvaç, Yenişarbademli
- **İstanbul:** Adalar, Arnavutköy, Ataşehir, Avcılar, Bağcılar, Bahçelievler, Bakırköy, Başakşehir, Bayrampaşa, Beşiktaş, Beykoz, Beylikdüzü, Beyoğlu, Büyükçekmece, Çatalca, Çekmeköy, Esenler, Esenyurt, Eyüpsultan, Fatih, Gazi Osmanpaşa, Güngören, Kadıköy, Kağıthane, Kartal, Küçükçekmece, Maltepe, Pendik, Sancaktepe, Sarıyer, Silivri, Sultanbeyli, Sultangazi, Şile, Şişli, Tuzla, Ümraniye, Üsküdar, Zeytinburnu
- **İzmir:** Aliağa, Balçova, Bayındır, Bayraklı, Bergama, Beydağ, Bornova, Buca, Çeşme, Çiğli, Dikili, Foça, Gaziemir, Güzelbahçe, Karabağlar, Karaburun, Karşıyaka, Kemalpaşa, Kınık, Kiraz, Konak, Menderes, Menemen, Narlıdere, Ödemiş, Seferihisar, Selçuk, Tire, Torbalı, Urla
- **Kahramanmaraş:** Afşin, Andırın, Çağlayancerit, Dulkadiroğlu, Ekinözü, Elbistan, Göksun, Nurhak, Oniki Şubat, Pazarcık, Türkoğlu
- **Karabük:** Eflani, Eskipazar, Karabük, Ovacık, Safranbolu, Yenice
- **Karaman:** Ayrancı, Başyayla, Ermenek, Karaman, Kazımkarabekir, Sarıveliler
- **Kars:** Akyaka, Arpaçay, Digor, Kağızman, Kars, Sarıkamış, Selim, Susuz
- **Kastamonu:** Abana, Ağlı, Araç, Azdavay, Bozkurt, Cide, Çatalzeytin, Daday, Devrekâni, Doğanyurt, Hanönü, İhsangazi, İnebolu, Kastamonu, Küre, Pınarbaşı, Seydiler, Şenpazar, Taşköprü, Tosya
- **Kayseri:** Akkışla, Bünyan, Develi, Felahiye, Hacılar, İncesu, Kocasinan, Melikgazi, Özvatan, Pınarbaşı, Sarıoğlan, Sarız, Talas, Tomarza, Yahyalı, Yeşilhisar
- **Kırıkkale:** Bahşili, Balışeyh, Çelebi, Delice, Karakeçili, Keskin, Kırıkkale, Sulakyurt, Yahşihan
- **Kırklareli:** Babaeski, Demirköy, Kırklareli, Kofçaz, Lüleburgaz, Pehlivanköy, Pınarhisar, Vize
- **Kırşehir:** Akçakent, Akpınar, Boztepe, Çiçekdağı, Kaman, Kırşehir, Mucur
- **Kilis:** Elbeyli, Kilis, Musabeyli, Polateli
- **Kocaeli:** Başiskele, Çayırova, Darıca, Derince, Dilovası, Gebze, Gölcük, İzmit, Kandıra, Karamürsel, Kartepe, Körfez
- **Konya:** Ahırlı, Akören, Akşehir, Altınekin, Beyşehir, Bozkır, Cihanbeyli, Çeltik, Çumra, Derbent, Derebucak, Doğanhisar, Emirgazi, Ereğli, Güneysınır, Hadim, Halkapınar, Hüyük, Ilgın, Kadınhanı, Karapınar, Karatay, Kulu, Meram, Sarayönü, Selçuklu, Seydişehir, Taşkent, Tuzlukçu, Yalıhüyük, Yunak
- **Kütahya:** Altıntaş, Aslanapa, Çavdarhisar, Domaniç, Dumlupınar, Emet, Gediz, Hisarcık, Kütahya, Pazarlar, Simav, Şaphane, Tavşanlı
- **Malatya:** Akçadağ, Arapgir, Arguvan, Battalgazi, Darende, Doğanşehir, Doğanyol, Hekimhan, Kale, Kuluncak, Pütürge, Yazıhan, Yeşilyurt
- **Manisa:** Ahmetli, Akhisar, Alaşehir, Demirci, Gölmarmara, Gördes, Kırkağaç, Köprübaşı, Kula, Salihli, Sarıgöl, Saruhanlı, Selendi, Soma, Şehzadeler, Turgutlu, Yunusemre
- **Mardin:** Artuklu, Dargeçit, Derik, Kızıltepe, Mazıdağı, Midyat, Nusaybin, Ömerli, Savur, Yeşilli
- **Mersin:** Akdeniz, Anamur, Aydıncık, Bozyazı, Çamlıyayla, Erdemli, Gülnar, Mezitli, Mut, Silifke, Tarsus, Toroslar, Yenişehir
- **Muğla:** Bodrum, Dalaman, Datça, Fethiye, Kavaklıdere, Köyceğiz, Marmaris, Menteşe, Milas, Ortaca, Seydikemer, Ula, Yatağan
- **Muş:** Bulanık, Hasköy, Korkut, Malazgirt, Muş, Varto
- **Nevşehir:** Acıgöl, Avanos, Derinkuyu, Gülşehir, Hacıbektaş, Kozaklı, Nevşehir, Ürgüp
- **Niğde:** Altunhisar, Bor, Çamardı, Çiftlik, Niğde, Ulukışla
- **Ordu:** Akkuş, Altınordu, Aybastı, Çamaş, Çatalpınar, Çaybaşı, Fatsa, Gölköy, Gülyalı, Gürgentepe, İkizce, Kabadüz, Kabataş, Korgan, Kumru, Mesudiye, Perşembe, Ulubey, Ünye
- **Osmaniye:** Bahçe, Düziçi, Hasanbeyli, Kadirli, Osmaniye, Sumbas, Toprakkale
- **Rize:** Ardeşen, Çamlıhemşin, Çayeli, Derepazarı, Fındıklı, Güneysu, Hemşin, İkizdere, İyidere, Kalkandere, Pazar, Rize
- **Sakarya:** Adapazarı, Akyazı, Arifiye, Erenler, Ferizli, Geyve, Hendek, Karapürçek, Karasu, Kaynarca, Kocaali, Pamukova, Sapanca, Serdivan, Söğütlü, Taraklı
- **Samsun:** 19 Mayıs, Alaçam, Asarcık, Atakum, Ayvacık, Bafra, Canik, Çarşamba, Havza, İlkadım, Kavak, Ladik, Salıpazarı, Tekkeköy, Terme, Vezirköprü, Yakakent
- **Siirt:** Baykan, Eruh, Kurtalan, Pervari, Siirt, Şirvan, Tillo
- **Sinop:** Ayancık, Boyabat, Dikmen, Durağan, Erfelek, Gerze, Saraydüzü, Sinop, Türkeli
- **Sivas:** Akıncılar, Altınyayla, Divriği, Doğanşar, Gemerek, Gölova, Gürün, Hafik, İmranlı, Kangal, Koyulhisar, Sivas, Suşehri, Şarkışla, Ulaş, Yıldızeli, Zara
- **Şanlıurfa:** Akçakale, Birecik, Bozova, Ceylanpınar, Eyyübiye, Halfeti, Haliliye, Harran, Hilvan, Karaköprü, Siverek, Suruç, Viranşehir
- **Şırnak:** Beytüşşebap, Cizre, Güçlükonak, İdil, Silopi, Şırnak, Uludere
- **Tekirdağ:** Çerkezköy, Çorlu, Ergene, Hayrabolu, Kapaklı, Malkara, Marmara Ereğlisi, Muratlı, Saray, Süleymanpaşa, Şarköy
- **Tokat:** Almus, Artova, Başçiftlik, Erbaa, Niksar, Pazar, Reşadiye, Sulusaray, Tokat, Turhal, Yeşilyurt, Zile
- **Trabzon:** Akçaabat, Araklı, Arsin, Beşikdüzü, Çarşıbaşı, Çaykara, Dernekpazarı, Düzköy, Hayrat, Köprübaşı, Maçka, Of, Ortahisar, Sürmene, Şalpazarı, Tonya, Vakfıkebir, Yomra
- **Tunceli:** Çemişgezek, Hozat, Mazgirt, Nazımiye, Ovacık, Pertek, Pülümür, Tunceli
- **Uşak:** Banaz, Eşme, Karahallı, Sivaslı, Ulubey, Uşak
- **Van:** Bahçesaray, Başkale, Çaldıran, Çatak, Edremit, Erciş, Gevaş, Gürpınar, İpekyolu, Muradiye, Özalp, Saray, Tuşba
- **Yalova:** Altınova, Armutlu, Çınarcık, Çiftlikköy, Termal, Yalova
- **Yozgat:** Akdağmadeni, Aydıncık, Boğazlıyan, Çandır, Çayıralan, Çekerek, Kadışehri, Saraykent, Sarıkaya, Sorgun, Şefaatli, Yenifakılı, Yerköy, Yozgat
- **Zonguldak:** Alaplı, Çaycuma, Devrek, Ereğli, Gökçebey, Kilimli, Kozlu, Zonguldak

</details>

## ⚖️ Kaynaklar ve lisans

- **Kod:** MIT.
- **İl ve ilçe sınırları:** HDX / OCHA, CC BY-IGO. Kullanırken kaynağa atıf gerekir.
- **Mahalle verisi:** 9 ilde belediyelerin açık verisi, 72 ilde manuel kaynak. MIT lisansı harita verisini kapsamaz.

Kaynakların tam listesi ve koşulları [LICENSE.md](./LICENSE.md) dosyasında.

> [!IMPORTANT]
> Bu proje **resmî kaynak değildir**. Verinin doğruluğu, güncelliği ve tamlığı garanti edilmez. Resmî işlemlerde yetkili kurumların güncel verisini kullanın.

---

<div align="center">

**Her şey Vatan İçin** <img src="./assets/turk-bayragi.svg" alt="Türk bayrağı" height="14">

İşine yaradıysa ⭐ bırakmayı unutma.

</div>
