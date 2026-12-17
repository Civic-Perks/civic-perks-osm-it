# Italy — OpenStreetMap places and cities

The named places and the cities of **Italy** (IT), cut so
a map can read one part at a time. Every row is `[id, lat, lon, name, kind]`: the OSM id,
the point, the name and the tag pair that draws it.

- 2,875,074 places in 218 part(s) of this repository
- 203,607 cities, towns, villages and hamlets in 16 file(s) under `cities/`
- 188,252 transport stops and 11,385 route relations under `transport/` (stops `[id, lat, lon, name, kind, mode, routeIds[]]`; routes `[routeId, mode, ref, name, from, to, operator, colour, destinations[], stops[]]`)
- source: OpenStreetMap, Geofabrik extract
- licence: ODbL-1.0 — data © OpenStreetMap contributors

`index.json` lists every part with its count, its size and the latitude band it covers
(`south`/`north`), so a reader picks the band a street falls in. The dataset is built from the
country's OpenStreetMap extract by `mirror/country_jobs/` in the Civic Perks repository.

## Cities

The cities and towns this repository names — **101 cities**, **1,227 towns** and 202,279 smaller settlements, 203,607 rows in all:

| City | Kind | Latitude | Longitude |
| --- | --- | ---: | ---: |
| Agrigento | city | 37.3123 | 13.5747 |
| Alessandria | city | 44.9130 | 8.6155 |
| Ancona | city | 43.6170 | 13.5171 |
| Andria | city | 41.2276 | 16.2955 |
| Aosta - Aoste | city | 45.7373 | 7.3204 |
| Arezzo | city | 43.4629 | 11.8782 |
| Ascoli Piceno | city | 42.8546 | 13.5755 |
| Asti | city | 44.9005 | 8.2069 |
| Avellino | city | 40.9142 | 14.7889 |
| Bari | city | 41.1258 | 16.8620 |
| Barletta | city | 41.3215 | 16.2869 |
| Benevento | city | 41.1296 | 14.7825 |
| Bergamo | city | 45.6945 | 9.6699 |
| Biella | city | 45.5664 | 8.0543 |
| Bologna | city | 44.4938 | 11.3426 |
| Bolzano - Bozen | city | 46.4985 | 11.3547 |
| Brescia | city | 45.5398 | 10.2200 |
| Brindisi | city | 40.6375 | 17.9455 |
| Busto Arsizio | city | 45.6119 | 8.8518 |
| Caltanissetta | city | 37.4903 | 14.0633 |
| Campobasso | city | 41.5598 | 14.6603 |
| Caserta | city | 41.0720 | 14.3313 |
| Casteddu/Cagliari | city | 39.2172 | 9.1133 |
| Catania | city | 37.5024 | 15.0874 |
| Catanzaro | city | 38.9076 | 16.5961 |
| Cesena | city | 44.1364 | 12.2422 |
| Chieti | city | 42.3447 | 14.1660 |
| Como | city | 45.8116 | 9.0830 |
| Cosenza | city | 39.3100 | 16.2502 |
| Cremona | city | 45.1335 | 10.0249 |
| Crotone | city | 39.0806 | 17.1272 |
| Cuneo | city | 44.3896 | 7.5479 |
| Ferrara | city | 44.8373 | 11.6187 |
| Firenze | city | 43.7698 | 11.2556 |
| Foggia | city | 41.4620 | 15.5433 |
| Forlì | city | 44.2227 | 12.0413 |
| Frosinone | city | 41.6407 | 13.3509 |
| Genova | city | 44.4073 | 8.9339 |
| Giugliano in Campania | city | 40.9283 | 14.2011 |
| Gorizia | city | 45.9441 | 13.6252 |
| Grosseto | city | 42.7597 | 11.1137 |
| Imperia | city | 43.8862 | 8.0286 |
| L'Aquila | city | 42.3489 | 13.3980 |
| La Spezia | city | 44.1034 | 9.8217 |
| Latina | city | 41.4673 | 12.9038 |
| Lecce | city | 40.3570 | 18.1718 |
| Lecco | city | 45.8554 | 9.3896 |
| Livorno | city | 43.5507 | 10.3091 |
| Lodi | city | 45.3138 | 9.5024 |
| Lucca | city | 43.8428 | 10.5029 |
| Mantova | city | 45.1567 | 10.7917 |
| Massa | city | 44.0359 | 10.1395 |
| Matera | city | 40.6670 | 16.6063 |
| Messina | city | 38.1938 | 15.5542 |
| Milano | city | 45.4642 | 9.1896 |
| Modena | city | 44.6459 | 10.9256 |
| Monza | city | 45.5845 | 9.2749 |
| Napoli | city | 40.8359 | 14.2488 |
| Novara | city | 45.4464 | 8.6197 |
| Padova | city | 45.4077 | 11.8735 |
| Palermo | city | 38.1112 | 13.3524 |
| Parma | city | 44.8015 | 10.3280 |
| Pavia | city | 45.1860 | 9.1546 |
| Perugia | city | 43.1120 | 12.3890 |
| Pesaro | city | 43.9098 | 12.9131 |
| Pescara | city | 42.4696 | 14.2059 |
| Piacenza | city | 45.0535 | 9.6948 |
| Pisa | city | 43.7159 | 10.4019 |
| Pistoia | city | 43.9336 | 10.9174 |
| Pordenone | city | 45.9562 | 12.6597 |
| Potenza | city | 40.6384 | 15.8022 |
| Prato | city | 43.8806 | 11.0969 |
| Ragusa | city | 36.9257 | 14.7308 |
| Ravenna | city | 44.4161 | 12.2018 |
| Reggio di Calabria | city | 38.1035 | 15.6398 |
| Reggio Emilia | city | 44.6978 | 10.6305 |
| Rieti | city | 42.4025 | 12.8605 |
| Rimini | city | 44.0594 | 12.5684 |
| Roma | city | 41.8933 | 12.4829 |
| Rovigo | city | 45.0698 | 11.7888 |
| Salerno | city | 40.6804 | 14.7594 |
| Savona | city | 44.3080 | 8.4810 |
| Siena | city | 43.3186 | 11.3316 |
| Siracusa | city | 37.0646 | 15.2907 |
| Taranto | city | 40.4712 | 17.2432 |
| Teramo | city | 42.6613 | 13.6983 |
| Terni | city | 42.5641 | 12.6405 |
| Torino | city | 45.0678 | 7.6825 |
| Trani | city | 41.2782 | 16.4186 |
| Trapani | city | 38.0174 | 12.5160 |
| Trento | city | 46.0664 | 11.1258 |
| Treviso | city | 45.6658 | 12.2455 |
| Trieste | city | 45.6497 | 13.7773 |
| Tàttari/Sassari | city | 40.7235 | 8.5613 |
| Udine | city | 46.0635 | 13.2358 |
| Varese | city | 45.8175 | 8.8263 |
| Venezia | city | 45.4372 | 12.3346 |
| Vercelli | city | 45.3252 | 8.4228 |
| Verona | city | 45.4385 | 10.9924 |
| Vicenza | city | 45.5488 | 11.5479 |
| Viterbo | city | 42.4168 | 12.1051 |
| Abano Terme | town | 45.3603 | 11.7898 |
| Abbadia San Salvatore | town | 42.8810 | 11.6724 |
| Abbiategrasso | town | 45.3987 | 8.9162 |
| Acate | town | 37.0250 | 14.4930 |
| Acerra | town | 40.9460 | 14.3750 |
| Aci Castello | town | 37.5542 | 15.1486 |
| Aci Catena | town | 37.6026 | 15.1420 |
| Aci Sant'Antonio | town | 37.6064 | 15.1269 |
| Acilia | town | 41.7827 | 12.3653 |
| Acireale | town | 37.6128 | 15.1659 |
| Acquapendente | town | 42.7440 | 11.8650 |
| Acquaviva delle Fonti | town | 40.8978 | 16.8425 |
| Acqui Terme | town | 44.6743 | 8.4685 |
| Acri | town | 39.4930 | 16.3849 |
| Adelfia | town | 41.0043 | 16.8716 |
| Adrano | town | 37.6618 | 14.8331 |
| Adria | town | 45.0531 | 12.0572 |
| Afragola | town | 40.9260 | 14.3108 |
| Agliana | town | 43.9038 | 11.0034 |
| Agnone | town | 41.8096 | 14.3771 |
| Agordo | town | 46.2822 | 12.0350 |
| Agrate Brianza | town | 45.5762 | 9.3509 |
| Agropoli | town | 40.3469 | 14.9965 |
| Alano di Piave | town | 45.9078 | 11.9081 |
| Alassio | town | 44.0080 | 8.1730 |
| Alatri | town | 41.7266 | 13.3423 |
| Alba | town | 44.7007 | 8.0358 |
| Alba Adriatica | town | 42.8343 | 13.9278 |
| Albano Laziale | town | 41.7289 | 12.6583 |
| Albenga | town | 44.0493 | 8.2131 |
| Alberobello | town | 40.7841 | 17.2377 |
| Albignasego | town | 45.3475 | 11.8672 |
| Albino | town | 45.7607 | 9.7970 |
| Albisola Superiore | town | 44.3398 | 8.5093 |
| Alcamo | town | 37.9766 | 12.9627 |
| Alfonsine | town | 44.5055 | 12.0410 |
| Alpignano | town | 45.0957 | 7.5254 |
| Altamura | town | 40.8286 | 16.5527 |
| Altavilla Vicentina | town | 45.5084 | 11.4707 |
| Altopascio | town | 43.8150 | 10.6744 |
| Alzachèna/Arzachena | town | 41.0799 | 9.3876 |
| Alzano Lombardo | town | 45.7336 | 9.7305 |
| Amandola | town | 42.9800 | 13.3561 |
| Amantea | town | 39.1332 | 16.0746 |
| Amatrice | town | 42.6292 | 13.2892 |
| Amelia | town | 42.5535 | 12.4168 |
| Anagni | town | 41.7447 | 13.1526 |
| Angera | town | 45.7722 | 8.5751 |
| Angri | town | 40.7377 | 14.5723 |
| Anguillara Sabazia | town | 42.0837 | 12.2830 |
| Anzio | town | 41.4471 | 12.6286 |
| Anzola dell'Emilia | town | 44.5467 | 11.1933 |
| Appiano Gentile | town | 45.7346 | 8.9791 |
| Apricena | town | 41.7839 | 15.4437 |
| Aprilia | town | 41.5942 | 12.6486 |
| Arco | town | 45.9181 | 10.8861 |
| Arcola | town | 44.1144 | 9.9060 |
| Arcore | town | 45.6265 | 9.3215 |
| Ardea | town | 41.6087 | 12.5194 |
| Arenzano | town | 44.4025 | 8.6831 |
| Arese | town | 45.5499 | 9.0783 |
| Argenta | town | 44.6144 | 11.8367 |
| Ariano Irpino | town | 41.1527 | 15.0886 |
| Ariccia | town | 41.7207 | 12.6714 |
| Aristanis/Oristano | town | 39.9059 | 8.5916 |
| Arluno | town | 45.5051 | 8.9415 |
| Arona | town | 45.7598 | 8.5604 |
| Artena | town | 41.7419 | 12.9122 |
| Arzano | town | 40.9160 | 14.2680 |
| Arzignano | town | 45.5193 | 11.3386 |
| Asola | town | 45.2212 | 10.4129 |
| Asolo | town | 45.8007 | 11.9142 |
| Assisi | town | 43.0712 | 12.6147 |
| Assèmini/Assemini | town | 39.2915 | 9.0015 |
| Atessa | town | 42.0718 | 14.4489 |
| Atri | town | 42.5798 | 13.9754 |
| Atripalda | town | 40.9208 | 14.8335 |
| Augusta | town | 37.2369 | 15.2197 |
| Aulla | town | 44.2146 | 9.9678 |
| Aurisina / Nabrežina | town | 45.7504 | 13.6709 |
| Auronzo di Cadore | town | 46.5512 | 12.4430 |
| Aversa | town | 40.9732 | 14.2049 |
| Avezzano | town | 42.0348 | 13.4265 |
| Avigliana | town | 45.0779 | 7.3984 |
| Avigliano | town | 40.7314 | 15.7174 |
| Avola | town | 36.9095 | 15.1350 |
| Azzano Decimo | town | 45.8814 | 12.7143 |
| Bacoli | town | 40.7966 | 14.0778 |
| Badia Polesine | town | 45.0941 | 11.4935 |
| Bagheria | town | 38.0793 | 13.5093 |
| Bagnacavallo | town | 44.4162 | 11.9765 |
| Bagnara Calabra | town | 38.2885 | 15.8078 |
| Bagno a Ripoli | town | 43.7522 | 11.3200 |
| Bagnolo Mella | town | 45.4291 | 10.1844 |
| Bagnoregio | town | 42.6271 | 12.0908 |
| Ballabio | town | 45.8961 | 9.4240 |
| Barano d'Ischia | town | 40.7090 | 13.9186 |
| Baranzate | town | 45.5267 | 9.1170 |
| Barberino di Mugello | town | 44.0005 | 11.2384 |
| Barcellona Pozzo di Gotto | town | 38.1483 | 15.2175 |
| Bareggio | town | 45.4777 | 8.9960 |
| Baronissi | town | 40.7469 | 14.7700 |
| Barrafranca | town | 37.3728 | 14.2033 |
| Bassano del Grappa | town | 45.7669 | 11.7343 |
| Bastia Umbra | town | 43.0678 | 12.5496 |
| Battipaglia | town | 40.6093 | 14.9821 |
| Bedizzole | town | 45.5106 | 10.4230 |
| Beinasco | town | 45.0221 | 7.5794 |
| Bellaria-Igea Marina | town | 44.1421 | 12.4697 |
| Bellizzi | town | 40.6202 | 14.9484 |
| Belluno | town | 46.1375 | 12.2182 |
| Belmonte Mezzagno | town | 38.0485 | 13.3911 |
| Belpasso | town | 37.5892 | 14.9782 |
| Bernalda | town | 40.4129 | 16.6911 |
| Bertinoro | town | 44.1487 | 12.1342 |
| Besana in Brianza | town | 45.7025 | 9.2895 |
| Biancavilla | town | 37.6463 | 14.8614 |
| Biassono | town | 45.6310 | 9.2751 |
| Bibbiena | town | 43.6955 | 11.8173 |
| Biddacidru/Villacidro | town | 39.4570 | 8.7367 |
| Binasco | town | 45.3320 | 9.1000 |
| Bisceglie | town | 41.2408 | 16.5019 |
| Bisignano | town | 39.5130 | 16.2858 |
| Bitetto | town | 41.0414 | 16.7487 |
| Bitonto | town | 41.1085 | 16.6915 |
| Bitritto | town | 41.0425 | 16.8267 |
| Bobbio | town | 44.7693 | 9.3863 |
| Bojano | town | 41.4826 | 14.4723 |
| Bollate | town | 45.5427 | 9.1176 |
| Bomporto | town | 44.7298 | 11.0384 |
| Bondeno | town | 44.8862 | 11.4108 |
| Bordighera | town | 43.7803 | 7.6733 |
| Borgaro Torinese | town | 45.1521 | 7.6580 |
| Borgo San Dalmazzo | town | 44.3287 | 7.4875 |
| Borgo San Lorenzo | town | 43.9543 | 11.3865 |
| Borgo Val di Taro | town | 44.4871 | 9.7658 |
| Borgo Valsugana | town | 46.0534 | 11.4566 |
| Borgomanero | town | 45.6989 | 8.4624 |
| Borgosesia | town | 45.7167 | 8.2769 |
| Bormio | town | 46.4677 | 10.3775 |
| Boscoreale | town | 40.7740 | 14.4774 |
| Boscotrecase | town | 40.7743 | 14.4620 |
| Botticino | town | 45.5360 | 10.3010 |
| Bovisio Masciago | town | 45.6101 | 9.1490 |
| Bovolone | town | 45.2578 | 11.1204 |
| Bra | town | 44.6977 | 7.8543 |
| Bracciano | town | 42.1011 | 12.1739 |
| Bresso | town | 45.5372 | 9.1890 |
| Brixen - Bressanone | town | 46.7164 | 11.6578 |
| Bronte | town | 37.7872 | 14.8338 |
| Brugherio | town | 45.5508 | 9.3012 |
| Bruneck - Brunico | town | 46.7963 | 11.9355 |
| Brusciano | town | 40.9232 | 14.4239 |
| Buccinasco | town | 45.4223 | 9.1083 |
| Budrio | town | 44.5379 | 11.5355 |
| Busca | town | 44.5181 | 7.4743 |
| Bussolengo | town | 45.4741 | 10.8462 |
| Busto Garolfo | town | 45.5456 | 8.8833 |
| Cabuderra/Capoterra | town | 39.1753 | 8.9719 |
| Cairo Montenotte | town | 44.3993 | 8.2746 |
| Caivano | town | 40.9566 | 14.3017 |
| Calcinato | town | 45.4572 | 10.4136 |
| Calderara di Reno | town | 44.5630 | 11.2717 |
| Caldogno | town | 45.6118 | 11.5076 |
| Calenzano | town | 43.8653 | 11.1674 |
| Calolziocorte | town | 45.8015 | 9.4330 |
| Caltagirone | town | 37.2372 | 14.5132 |
| Calvizzano | town | 40.9057 | 14.1933 |
| Camaiore | town | 43.9381 | 10.3040 |
| Cameri | town | 45.4997 | 8.6605 |
| Camerino | town | 43.1358 | 13.0683 |
| Camisano Vicentino | town | 45.5220 | 11.7135 |
| Camogli | town | 44.3511 | 9.1525 |
| Campagna | town | 40.6647 | 15.1072 |
| Campagnano di Roma | town | 42.1411 | 12.3837 |
| Campi Bisenzio | town | 43.8216 | 11.1367 |
| Campi Salentina | town | 40.3985 | 18.0183 |
| Campiglia Marittima | town | 43.0606 | 10.6155 |
| Campobello di Mazara | town | 37.6358 | 12.7443 |
| Campodarsego | town | 45.5029 | 11.9075 |
| Campolongo Maggiore | town | 45.3305 | 12.0483 |
| Campomarino | town | 41.9563 | 15.0343 |
| Camponogara | town | 45.3848 | 12.0724 |
| Camporosso | town | 43.8151 | 7.6284 |
| Camposampiero | town | 45.5718 | 11.9319 |
| Canelli | town | 44.7193 | 8.2871 |
| Canicattì | town | 37.3589 | 13.8504 |
| Canosa di Puglia | town | 41.2196 | 16.0675 |
| Cantù | town | 45.7395 | 9.1291 |
| Caorle | town | 45.5979 | 12.8876 |
| Capaci | town | 38.1707 | 13.2392 |
| Capannori | town | 43.8420 | 10.5735 |
| Capena | town | 42.1401 | 12.5402 |
| Capo d'Orlando | town | 38.1596 | 14.7451 |
| Capua | town | 41.1080 | 14.2097 |
| Capurso | town | 41.0477 | 16.9205 |
| Carate Brianza | town | 45.6765 | 9.2372 |
| Caravaggio | town | 45.4973 | 9.6437 |
| Carbonia | town | 39.1653 | 8.5278 |
| Cardano al Campo | town | 45.6457 | 8.7725 |
| Cardito | town | 40.9420 | 14.2994 |
| Carini | town | 38.1312 | 13.1819 |
| Carlentini | town | 37.2759 | 15.0150 |
| Carmagnola | town | 44.8456 | 7.7193 |
| Carmiano | town | 40.3448 | 18.0430 |
| Carmignano | town | 43.8141 | 11.0190 |
| Caronno Pertusella | town | 45.5971 | 9.0509 |
| Carovigno | town | 40.7072 | 17.6568 |
| Carpenedolo | town | 45.3646 | 10.4294 |
| Carpi | town | 44.7836 | 10.8855 |
| Carrara | town | 44.0797 | 10.0977 |
| Carsoli | town | 42.0989 | 13.0849 |
| Carugate | town | 45.5498 | 9.3438 |
| Casa Santa | town | 38.0198 | 12.5494 |
| Casagiove | town | 41.0747 | 14.3077 |
| Casal di Principe | town | 41.0114 | 14.1248 |
| Casalbordino | town | 42.1506 | 14.5848 |
| Casale Monferrato | town | 45.1363 | 8.4498 |
| Casale sul Sile | town | 45.5978 | 12.3257 |
| Casalecchio di Reno | town | 44.4760 | 11.2757 |
| Casalgrande | town | 44.5880 | 10.7373 |
| Casalmaggiore | town | 44.9864 | 10.4154 |
| Casalnuovo di Napoli | town | 40.9045 | 14.3511 |
| Casalpusterlengo | town | 45.1793 | 9.6483 |
| Casaluce | town | 41.0019 | 14.1980 |
| Casamassima | town | 40.9571 | 16.9204 |
| Casandrino | town | 40.9359 | 14.2488 |
| Casarano | town | 40.0108 | 18.1618 |
| Casavatore | town | 40.8992 | 14.2766 |
| Cascina | town | 43.6767 | 10.5492 |
| Caselle Torinese | town | 45.1775 | 7.6464 |
| Casoli | town | 42.1147 | 14.2907 |
| Casorate Primo | town | 45.3124 | 9.0180 |
| Casoria | town | 40.9046 | 14.2901 |
| Cassano all'Ionio | town | 39.7841 | 16.3166 |
| Cassano d'Adda | town | 45.5263 | 9.5215 |
| Cassano delle Murge | town | 40.8910 | 16.7686 |
| Cassano Magnago | town | 45.6752 | 8.8256 |
| Cassina de' Pecchi | town | 45.5189 | 9.3626 |
| Cassino | town | 41.4926 | 13.8305 |
| Cassola | town | 45.7328 | 11.7984 |
| Castano Primo | town | 45.5516 | 8.7776 |
| Casteggio | town | 45.0143 | 9.1233 |
| Castel d'Azzano | town | 45.3559 | 10.9530 |
| Castel di Sangro | town | 41.7843 | 14.1081 |
| Castel Goffredo | town | 45.2953 | 10.4730 |
| Castel Maggiore | town | 44.5757 | 11.3648 |
| Castel Mella | town | 45.4996 | 10.1450 |
| Castel San Giorgio | town | 40.7844 | 14.6994 |
| Castel San Giovanni | town | 45.0591 | 9.4342 |
| Castel San Pietro Terme | town | 44.4013 | 11.5855 |
| Castel Volturno | town | 41.0343 | 13.9408 |
| Casteldaccia | town | 38.0541 | 13.5302 |
| Castelfidardo | town | 43.4646 | 13.5467 |
| Castelfiorentino | town | 43.6056 | 10.9712 |
| Castelfranco di Sotto | town | 43.6997 | 10.7452 |
| Castelfranco Emilia | town | 44.5949 | 11.0529 |
| Castelfranco Veneto | town | 45.6713 | 11.9261 |
| Castellammare del Golfo | town | 38.0189 | 12.8858 |
| Castellammare di Stabia | town | 40.6943 | 14.4805 |
| Castellamonte | town | 45.3820 | 7.7121 |
| Castellana Grotte | town | 40.8868 | 17.1661 |
| Castellaneta | town | 40.6304 | 16.9347 |
| Castellanza | town | 45.6116 | 8.8997 |
| Castellarano | town | 44.5103 | 10.7286 |
| Castelleone | town | 45.2938 | 9.7643 |
| Castelnovo ne' Monti | town | 44.4356 | 10.4033 |
| Castelnuovo Magra | town | 44.0994 | 10.0173 |
| Castelnuovo Rangone | town | 44.5492 | 10.9395 |
| Castelvetrano | town | 37.6829 | 12.7955 |
| Castenaso | town | 44.5089 | 11.4698 |
| Castenedolo | town | 45.4716 | 10.2983 |
| Castiglion Fiorentino | town | 43.3417 | 11.9238 |
| Castiglione del Lago | town | 43.1272 | 12.0452 |
| Castiglione delle Stiviere | town | 45.3897 | 10.4889 |
| Castiglione Olona | town | 45.7555 | 8.8659 |
| Castrovillari | town | 39.8119 | 16.2026 |
| Catanzaro Lido | town | 38.8217 | 16.6163 |
| Cattolica | town | 43.9640 | 12.7441 |
| Cava de' Tirreni | town | 40.7005 | 14.7063 |
| Cavallino | town | 40.3125 | 18.2004 |
| Cavarzere | town | 45.1361 | 12.0813 |
| Cave | town | 41.8179 | 12.9284 |
| Ceccano | town | 41.5677 | 13.3333 |
| Cecchina | town | 41.6958 | 12.6496 |
| Cecina | town | 43.3113 | 10.5173 |
| Cefalù | town | 38.0350 | 14.0245 |
| Ceglie Messapica | town | 40.6460 | 17.5171 |
| Celano | town | 42.0843 | 13.5462 |
| Cento | town | 44.7274 | 11.2903 |
| Cepagatti | town | 42.3643 | 14.0718 |
| Ceraxus/Selargius | town | 39.2570 | 9.1676 |
| Cercola | town | 40.8600 | 14.3590 |
| Cerea | town | 45.1920 | 11.2129 |
| Cerignola | town | 41.2648 | 15.8997 |
| Cernobbio | town | 45.8414 | 9.0759 |
| Cernusco sul Naviglio | town | 45.5248 | 9.3306 |
| Cerreto Guidi | town | 43.7589 | 10.8790 |
| Cerro Maggiore | town | 45.5930 | 8.9514 |
| Certaldo | town | 43.5477 | 11.0410 |
| Cerveteri | town | 41.9983 | 12.0991 |
| Cervia | town | 44.2610 | 12.3496 |
| Cervignano del Friuli | town | 45.8228 | 13.3364 |
| Cesano Boscone | town | 45.4475 | 9.0934 |
| Cesano Maderno | town | 45.6284 | 9.1468 |
| Cesate | town | 45.5964 | 9.0780 |
| Cesenatico | town | 44.1999 | 12.3970 |
| Cetraro | town | 39.5166 | 15.9407 |
| Chiampo | town | 45.5446 | 11.2809 |
| Chiaravalle | town | 43.6021 | 13.3254 |
| Chiari | town | 45.5365 | 9.9289 |
| Chiavari | town | 44.3176 | 9.3245 |
| Chiavenna | town | 46.3201 | 9.4007 |
| Chieri | town | 45.0139 | 7.8224 |
| Chioggia | town | 45.2189 | 12.2786 |
| Chiugiana | town | 43.1053 | 12.3092 |
| Chiusi | town | 43.0165 | 11.9477 |
| Chivasso | town | 45.1898 | 7.8860 |
| Ciampino | town | 41.8003 | 12.6005 |
| Cicciano | town | 40.9647 | 14.5389 |
| Cingoli | town | 43.3738 | 13.2163 |
| Cinisello Balsamo | town | 45.5587 | 9.2142 |
| Cinisi | town | 38.1549 | 13.1098 |
| Ciriè | town | 45.2353 | 7.6003 |
| Cirò Marina | town | 39.3691 | 17.1329 |
| Cisterna di Latina | town | 41.5906 | 12.8291 |
| Cisternino | town | 40.7430 | 17.4258 |
| Cittadella | town | 45.6488 | 11.7836 |
| Cittaducale | town | 42.3868 | 12.9483 |
| Cittanova | town | 38.3539 | 16.0806 |
| Città di Castello | town | 43.4574 | 12.2403 |
| Città di San Marino | town | 43.9364 | 12.4467 |
| Città Sant'Angelo | town | 42.5181 | 14.0592 |
| Cividale del Friuli | town | 46.0936 | 13.4303 |
| Civita Castellana | town | 42.2952 | 12.4092 |
| Civitanova Marche | town | 43.3055 | 13.7229 |
| Civitavecchia | town | 42.0938 | 11.7922 |
| Civitella del Tronto | town | 42.7734 | 13.6723 |
| Clusone | town | 45.8871 | 9.9497 |
| Codogno | town | 45.1601 | 9.7044 |
| Codroipo | town | 45.9611 | 12.9789 |
| Colico | town | 46.1363 | 9.3738 |
| Colle di Val d'Elsa | town | 43.4226 | 11.1264 |
| Collecchio | town | 44.7520 | 10.2167 |
| Colleferro | town | 41.7270 | 13.0042 |
| Collegno | town | 45.0776 | 7.5724 |
| Collesalvetti | town | 43.5889 | 10.4763 |
| Cologna Veneta | town | 45.3103 | 11.3844 |
| Cologno al Serio | town | 45.5798 | 9.7078 |
| Cologno Monzese | town | 45.5286 | 9.2782 |
| Comacchio | town | 44.6959 | 12.1813 |
| Comiso | town | 36.9507 | 14.6075 |
| Concesio | town | 45.6052 | 10.2170 |
| Concorezzo | town | 45.5897 | 9.3360 |
| Conegliano | town | 45.8862 | 12.2978 |
| Conselve | town | 45.2337 | 11.8740 |
| Conversano | town | 40.9685 | 17.1150 |
| Copertino | town | 40.2717 | 18.0502 |
| Copparo | town | 44.8942 | 11.8279 |
| Corato | town | 41.1528 | 16.4115 |
| Corbetta | town | 45.4659 | 8.9201 |
| Cordenons | town | 45.9882 | 12.7068 |
| Cori | town | 41.6431 | 12.9159 |
| Corigliano Scalo | town | 39.6266 | 16.5120 |
| Corleone | town | 37.8121 | 13.3015 |
| Cormano | town | 45.5440 | 9.1708 |
| Cornaredo | town | 45.5017 | 9.0258 |
| Cornedo Vicentino | town | 45.6111 | 11.3434 |
| Correggio | town | 44.7706 | 10.7798 |
| Corridonia | town | 43.2485 | 13.5092 |
| Corsico | town | 45.4316 | 9.1097 |
| Cortina d'Ampezzo | town | 46.5383 | 12.1373 |
| Cortona | town | 43.2753 | 11.9851 |
| Cossato | town | 45.5699 | 8.1800 |
| Crabas/Cabras | town | 39.9303 | 8.5320 |
| Creazzo | town | 45.5320 | 11.4786 |
| Crema | town | 45.3629 | 9.6874 |
| Crevalcore | town | 44.7206 | 11.1498 |
| Crispano | town | 40.9525 | 14.2899 |
| Crispiano | town | 40.6052 | 17.2313 |
| Cuartu Sant'Aleni/Quartu Sant'Elena | town | 39.2400 | 9.1881 |
| Cuartùciu/Quartucciu | town | 39.2541 | 9.1789 |
| Cuorgnè | town | 45.3897 | 7.6498 |
| Cusano Milanino | town | 45.5513 | 9.1820 |
| Cutro | town | 39.0354 | 16.9793 |
| Dalmine | town | 45.6472 | 9.6019 |
| Darfo Boario Terme | town | 45.8835 | 10.1807 |
| Desenzano del Garda | town | 45.4695 | 10.5389 |
| Desio | town | 45.6183 | 9.2081 |
| Diano Marina | town | 43.9099 | 8.0821 |
| Dolo | town | 45.4234 | 12.0743 |
| Domodossola | town | 46.1153 | 8.2920 |
| Dorno | town | 45.1549 | 8.9515 |
| Dronero | town | 44.4659 | 7.3673 |
| Dueville | town | 45.6355 | 11.5486 |
| Eboli | town | 40.6175 | 15.0569 |
| Edolo | town | 46.1806 | 10.3333 |
| Empoli | town | 43.7195 | 10.9459 |
| Enna | town | 37.5668 | 14.2807 |
| Eraclea | town | 45.5763 | 12.6729 |
| Erba | town | 45.8097 | 9.2167 |
| Ercolano | town | 40.8063 | 14.3609 |
| Erice | town | 38.0382 | 12.5872 |
| Este | town | 45.2240 | 11.6598 |
| Fabriano | town | 43.3358 | 12.9046 |
| Faenza | town | 44.2856 | 11.8832 |
| Fagnano Olona | town | 45.6690 | 8.8728 |
| Falconara Marittima | town | 43.6294 | 13.3967 |
| Fano | town | 43.8424 | 13.0147 |
| Fara in Sabina | town | 42.2096 | 12.7292 |
| Fasano | town | 40.8344 | 17.3584 |
| Favara | town | 37.3162 | 13.6624 |
| Favaro Veneto | town | 45.5046 | 12.2820 |
| Feltre | town | 46.0164 | 11.9062 |
| Ferentino | town | 41.6922 | 13.2534 |
| Fermo | town | 43.1616 | 13.7182 |
| Fiano Romano | town | 42.1719 | 12.5927 |
| Ficarazzi | town | 38.0885 | 13.4638 |
| Fidenza | town | 44.8665 | 10.0612 |
| Fiesole | town | 43.8067 | 11.2931 |
| Figline Valdarno | town | 43.6183 | 11.4719 |
| Finale Emilia | town | 44.8346 | 11.2939 |
| Finale Ligure | town | 44.1692 | 8.3436 |
| Fiorano Modenese | town | 44.5391 | 10.8118 |
| Fiorenzuola d'Arda | town | 44.9281 | 9.9107 |
| Fisciano | town | 40.7728 | 14.7994 |
| Fiuggi | town | 41.7986 | 13.2205 |
| Fiume Veneto | town | 45.9279 | 12.7322 |
| Fiumicino | town | 41.7712 | 12.2279 |
| Fivizzano | town | 44.2383 | 10.1260 |
| Floridia | town | 37.0820 | 15.1523 |
| Foligno | town | 42.9560 | 12.7035 |
| Follonica | town | 42.9263 | 10.7616 |
| Fondi | town | 41.3573 | 13.4300 |
| Fontanafredda | town | 45.9734 | 12.5691 |
| Fonte Nuova | town | 41.9963 | 12.6236 |
| Forio | town | 40.7368 | 13.8581 |
| Forlimpopoli | town | 44.1873 | 12.1259 |
| Formello | town | 42.0825 | 12.4003 |
| Formia | town | 41.2593 | 13.6080 |
| Formia | town | 41.2599 | 13.6287 |
| Formigine | town | 44.5751 | 10.8470 |
| Fossacesia | town | 42.2446 | 14.4829 |
| Fossano | town | 44.5493 | 7.7250 |
| Francavilla al Mare | town | 42.4168 | 14.2915 |
| Francavilla Fontana | town | 40.5302 | 17.5827 |
| Francofonte | town | 37.2307 | 14.8803 |
| Frascati | town | 41.8083 | 12.6804 |
| Frattamaggiore | town | 40.9414 | 14.2722 |
| Frattaminore | town | 40.9557 | 14.2709 |
| Fucecchio | town | 43.7292 | 10.8082 |
| Gaeta | town | 41.2183 | 13.5628 |
| Galatina | town | 40.1743 | 18.1678 |
| Galatone | town | 40.1429 | 18.0704 |
| Gallarate | town | 45.6599 | 8.7932 |
| Galliate | town | 45.4783 | 8.6969 |
| Gallipoli | town | 40.0547 | 17.9758 |
| Gambettola | town | 44.1170 | 12.3388 |
| Gambolò | town | 45.2590 | 8.8591 |
| Gandino | town | 45.8115 | 9.9031 |
| Garbagnate Milanese | town | 45.5772 | 9.0800 |
| Gardone Val Trompia | town | 45.6887 | 10.1830 |
| Garlasco | town | 45.1962 | 8.9227 |
| Gattinara | town | 45.6142 | 8.3711 |
| Gavardo | town | 45.5846 | 10.4382 |
| Gela | town | 37.0664 | 14.2502 |
| Gemona del Friuli | town | 46.2770 | 13.1401 |
| Genzano di Roma | town | 41.7068 | 12.6898 |
| Ghedi | town | 45.4014 | 10.2771 |
| Giarre | town | 37.7269 | 15.1877 |
| Giaveno | town | 45.0420 | 7.3520 |
| Giffoni Valle Piana | town | 40.7181 | 14.9423 |
| Ginosa | town | 40.5797 | 16.7562 |
| Gioia del Colle | town | 40.7967 | 16.9236 |
| Gioia Tauro | town | 38.4240 | 15.8990 |
| Giovinazzo | town | 41.1875 | 16.6717 |
| Girifalco | town | 38.8234 | 16.4264 |
| Gissi | town | 42.0212 | 14.5457 |
| Giulianova | town | 42.7536 | 13.9668 |
| Giussano | town | 45.6994 | 9.2097 |
| Glurns - Glorenza | town | 46.6715 | 10.5539 |
| Goito | town | 45.2545 | 10.6729 |
| Gorgonzola | town | 45.5316 | 9.4047 |
| Grado | town | 45.6781 | 13.3979 |
| Gragnano | town | 40.6900 | 14.5211 |
| Grammichele | town | 37.2147 | 14.6365 |
| Granarolo dell'Emilia | town | 44.5532 | 11.4432 |
| Gravina di Catania | town | 37.5604 | 15.0618 |
| Gravina in Puglia | town | 40.8197 | 16.4228 |
| Grezzana | town | 45.5185 | 11.0162 |
| Gricignano di Aversa | town | 40.9801 | 14.2337 |
| Gropello Cairoli | town | 45.1771 | 8.9919 |
| Grottaferrata | town | 41.7886 | 12.6667 |
| Grottaglie | town | 40.5362 | 17.4342 |
| Grottammare | town | 42.9905 | 13.8688 |
| Grugliasco | town | 45.0680 | 7.5776 |
| Grumo Appula | town | 41.0135 | 16.7085 |
| Grumo Nevano | town | 40.9382 | 14.2593 |
| Gualdo Tadino | town | 43.2317 | 12.7810 |
| Guardiagrele | town | 42.1955 | 14.2197 |
| Guastalla | town | 44.9213 | 10.6542 |
| Gubbio | town | 43.3518 | 12.5773 |
| Guglionesi | town | 41.9139 | 14.9136 |
| Guidonia | town | 41.9972 | 12.7263 |
| Gussago | town | 45.5927 | 10.1534 |
| Gùspini/Guspini | town | 39.5413 | 8.6331 |
| Igrèsias / Iglesias | town | 39.3125 | 8.5341 |
| Imola | town | 44.3535 | 11.7141 |
| Impruneta | town | 43.6853 | 11.2547 |
| Induno Olona | town | 45.8524 | 8.8396 |
| Innichen - San Candido | town | 46.7328 | 12.2820 |
| Inzago | town | 45.5405 | 9.4820 |
| Ischia | town | 40.7342 | 13.9471 |
| Iseo | town | 45.6598 | 10.0488 |
| Isernia | town | 41.6002 | 14.2383 |
| Isola del Liri | town | 41.6793 | 13.5731 |
| Isola della Scala | town | 45.2731 | 11.0069 |
| Isola di Capo Rizzuto | town | 38.9600 | 17.0933 |
| Isola Vicentina | town | 45.6287 | 11.4431 |
| Ispica | town | 36.7859 | 14.9076 |
| Ispra | town | 45.8155 | 8.6101 |
| Itri | town | 41.2911 | 13.5304 |
| Ivrea | town | 45.4674 | 7.8748 |
| Jesi | town | 43.5228 | 13.2438 |
| Jesolo | town | 45.5367 | 12.6383 |
| Klausen - Chiusa | town | 46.6399 | 11.5663 |
| Lacchiarella | town | 45.3216 | 9.1373 |
| Ladispoli | town | 41.9537 | 12.0735 |
| Lagonegro | town | 40.1239 | 15.7666 |
| Lainate | town | 45.5709 | 9.0271 |
| Laives - Leifers | town | 46.4228 | 11.3348 |
| Lamezia Terme | town | 38.9645 | 16.3022 |
| Lanciano | town | 42.2305 | 14.3908 |
| Langhirano | town | 44.6131 | 10.2661 |
| Lanuvio | town | 41.6745 | 12.6972 |
| Lariano | town | 41.7251 | 12.8313 |
| Larino | town | 41.8006 | 14.9107 |
| Lastra a Signa | town | 43.7710 | 11.1072 |
| Laterza | town | 40.6295 | 16.7997 |
| Latiano | town | 40.5538 | 17.7182 |
| Latisana | town | 45.7777 | 12.9967 |
| Lauria | town | 40.0473 | 15.8354 |
| Lavagna | town | 44.3085 | 9.3461 |
| Lavello | town | 41.0456 | 15.7908 |
| Legnago | town | 45.1925 | 11.3111 |
| Legnano | town | 45.5947 | 8.9182 |
| Leini | town | 45.1846 | 7.7133 |
| Lendinara | town | 45.0833 | 11.6042 |
| Leno | town | 45.3670 | 10.2185 |
| Lentate sul Seveso | town | 45.6784 | 9.1182 |
| Lentini | town | 37.2847 | 14.9988 |
| Leonforte | town | 37.6392 | 14.3924 |
| Lerici | town | 44.0736 | 9.9099 |
| Lesmo | town | 45.6489 | 9.3057 |
| Leverano | town | 40.2894 | 17.9994 |
| Levico Terme | town | 46.0091 | 11.3018 |
| Licata | town | 37.1016 | 13.9377 |
| Lido | town | 45.4165 | 12.3706 |
| Lido di Ostia | town | 41.7319 | 12.2780 |
| Limbiate | town | 45.5984 | 9.1194 |
| Lipari | town | 38.4693 | 14.9565 |
| Lissone | town | 45.6108 | 9.2408 |
| Livigno | town | 46.5382 | 10.1360 |
| Lizzanello | town | 40.3041 | 18.2225 |
| Lizzano | town | 40.3910 | 17.4476 |
| Loano | town | 44.1288 | 8.2600 |
| Locorotondo | town | 40.7552 | 17.3265 |
| Locri | town | 38.2385 | 16.2655 |
| Lodi Vecchio | town | 45.3011 | 9.4166 |
| Lomazzo | town | 45.6985 | 9.0364 |
| Lonate Pozzolo | town | 45.5968 | 8.7547 |
| Lonato del Garda | town | 45.4611 | 10.4845 |
| Lonigo | town | 45.3881 | 11.3880 |
| Loreto | town | 43.4395 | 13.6070 |
| Loreto Aprutino | town | 42.4346 | 13.9832 |
| Lucera | town | 41.5083 | 15.3377 |
| Lugo | town | 44.4203 | 11.9114 |
| Luino | town | 45.9989 | 8.7399 |
| Lumezzane | town | 45.6499 | 10.2615 |
| Luni | town | 44.0850 | 10.0425 |
| Lurate Caccivio | town | 45.7670 | 9.0014 |
| Lusciano | town | 40.9695 | 14.1917 |
| Macerata | town | 43.3009 | 13.4535 |
| Macerata Campania | town | 41.0633 | 14.2737 |
| Macumere/Macomèr | town | 40.2652 | 8.7814 |
| Madalena/La Maddalena | town | 41.2128 | 9.4055 |
| Maddaloni | town | 41.0399 | 14.3792 |
| Maderno | town | 45.6406 | 10.6067 |
| Magenta | town | 45.4654 | 8.8838 |
| Magione | town | 43.1427 | 12.2035 |
| Maglie | town | 40.1185 | 18.2989 |
| Malnate | town | 45.8001 | 8.8782 |
| Malo | town | 45.6603 | 11.4075 |
| Mandello del Lario | town | 45.9192 | 9.3193 |
| Manduria | town | 40.4018 | 17.6335 |
| Manerbio | town | 45.3561 | 10.1379 |
| Manfredonia | town | 41.6255 | 15.9096 |
| Maniago | town | 46.1710 | 12.7074 |
| Maranello | town | 44.5255 | 10.8664 |
| Marano di Napoli | town | 40.8976 | 14.1905 |
| Maratea | town | 39.9931 | 15.7231 |
| Marcianise | town | 41.0330 | 14.2984 |
| Marcon | town | 45.5543 | 12.2993 |
| Marghera | town | 45.4758 | 12.2248 |
| Margherita di Savoia | town | 41.3742 | 16.1502 |
| Mariano Comense | town | 45.6971 | 9.1784 |
| Marigliano | town | 40.9249 | 14.4569 |
| Marino | town | 41.7698 | 12.6586 |
| Marostica | town | 45.7454 | 11.6569 |
| Marsala | town | 37.7979 | 12.4342 |
| Marsciano | town | 42.9105 | 12.3377 |
| Martellago | town | 45.5466 | 12.1577 |
| Martina Franca | town | 40.7042 | 17.3400 |
| Martinengo | town | 45.5704 | 9.7674 |
| Martinsicuro | town | 42.8851 | 13.9155 |
| Mascali | town | 37.7603 | 15.1974 |
| Mascalucia | town | 37.5736 | 15.0517 |
| Massa Lombarda | town | 44.4474 | 11.8261 |
| Massa Lubrense | town | 40.6117 | 14.3434 |
| Massa Marittima | town | 43.0500 | 10.8880 |
| Massafra | town | 40.5885 | 17.1121 |
| Massarosa | town | 43.8676 | 10.3397 |
| Matino | town | 40.0325 | 18.1338 |
| Mattinata | town | 41.7101 | 16.0516 |
| Mazara del Vallo | town | 37.6537 | 12.5887 |
| Mazzano | town | 45.5044 | 10.3576 |
| Mazzarino | town | 37.3050 | 14.2141 |
| Meda | town | 45.6625 | 9.1568 |
| Mede | town | 45.0965 | 8.7363 |
| Medicina | town | 44.4766 | 11.6384 |
| Melegnano | town | 45.3588 | 9.3240 |
| Melfi | town | 40.9961 | 15.6556 |
| Melilli | town | 37.1783 | 15.1266 |
| Melito di Napoli | town | 40.9205 | 14.2300 |
| Melito di Porto Salvo | town | 37.9204 | 15.7779 |
| Melzo | town | 45.4986 | 9.4243 |
| Menfi | town | 37.6066 | 12.9678 |
| Mentana | town | 42.0350 | 12.6423 |
| Merano - Meran | town | 46.6713 | 11.1646 |
| Merate | town | 45.6981 | 9.4173 |
| Mercato San Severino | town | 40.7831 | 14.7557 |
| Mercogliano | town | 40.9202 | 14.7386 |
| Mesagne | town | 40.5598 | 17.8086 |
| Mestre | town | 45.4943 | 12.2418 |
| Mestrino | town | 45.4428 | 11.7583 |
| Meta | town | 40.6392 | 14.4182 |
| Milazzo | town | 38.2208 | 15.2415 |
| Minturno | town | 41.2630 | 13.7465 |
| Mira | town | 45.4340 | 12.1290 |
| Mirandola | town | 44.8872 | 11.0661 |
| Mirano | town | 45.4930 | 12.1094 |
| Misano Adriatico | town | 43.9775 | 12.6987 |
| Misilmeri | town | 38.0352 | 13.4514 |
| Misterbianco | town | 37.5192 | 15.0079 |
| Modica | town | 36.8589 | 14.7613 |
| Modugno | town | 41.0826 | 16.7806 |
| Mogliano Veneto | town | 45.5613 | 12.2377 |
| Mola di Bari | town | 41.0613 | 17.0917 |
| Molfetta | town | 41.1992 | 16.5968 |
| Molinella | town | 44.6208 | 11.6702 |
| Moncalieri | town | 45.0005 | 7.6848 |
| Mondolfo | town | 43.7505 | 13.0993 |
| Mondovì | town | 44.3900 | 7.8205 |
| Mondragone | town | 41.1141 | 13.8935 |
| Monfalcone | town | 45.8049 | 13.5331 |
| Monopoli | town | 40.9522 | 17.2999 |
| Monreale | town | 38.0826 | 13.2920 |
| Monselice | town | 45.2418 | 11.7508 |
| Monsummano Terme | town | 43.8707 | 10.8140 |
| Montagnana | town | 45.2333 | 11.4658 |
| Montalcino | town | 43.0576 | 11.4903 |
| Montale | town | 43.9352 | 11.0159 |
| Montalto Uffugo | town | 39.4048 | 16.1580 |
| Monte Compatri | town | 41.8089 | 12.7378 |
| Monte di Procida | town | 40.8009 | 14.0518 |
| Monte San Giovanni Campano | town | 41.6406 | 13.5137 |
| Monte Sant'Angelo | town | 41.7054 | 15.9677 |
| Montebelluna | town | 45.7763 | 12.0453 |
| Montecatini Terme | town | 43.8832 | 10.7709 |
| Montecchio Emilia | town | 44.7004 | 10.4464 |
| Montecchio Maggiore | town | 45.5051 | 11.4084 |
| Montecorvino Rovella | town | 40.6959 | 14.9761 |
| Montefiascone | town | 42.5379 | 12.0310 |
| Monteforte Irpino | town | 40.8919 | 14.7139 |
| Montegranaro | town | 43.2325 | 13.6316 |
| Montegrotto Terme | town | 45.3315 | 11.7912 |
| Montelupo Fiorentino | town | 43.7332 | 11.0209 |
| Montemurlo | town | 43.9269 | 11.0367 |
| Montenero di Bisaccia | town | 41.9573 | 14.7809 |
| Montepulciano | town | 43.0945 | 11.7827 |
| Monteroni d'Arbia | town | 43.2311 | 11.4215 |
| Monteroni di Lecce | town | 40.3244 | 18.0976 |
| Monterotondo | town | 42.0518 | 12.6184 |
| Montesarchio | town | 41.0639 | 14.6398 |
| Montesilvano | town | 42.5136 | 14.1516 |
| Montevarchi | town | 43.5235 | 11.5676 |
| Montichiari | town | 45.4152 | 10.3907 |
| Montignoso | town | 44.0193 | 10.1764 |
| Montopoli in Val d'Arno | town | 43.6703 | 10.7608 |
| Montorio al Vomano | town | 42.5827 | 13.6325 |
| Morbegno | town | 46.1313 | 9.5697 |
| Morrovalle | town | 43.3145 | 13.5795 |
| Mortara | town | 45.2518 | 8.7377 |
| Mosciano Sant'Angelo | town | 42.7493 | 13.8880 |
| Motta di Livenza | town | 45.7766 | 12.6105 |
| Motta Sant'Anastasia | town | 37.5134 | 14.9671 |
| Motta Visconti | town | 45.2882 | 8.9925 |
| Mottola | town | 40.6332 | 17.0372 |
| Mozzate | town | 45.6752 | 8.9558 |
| Muggia / Milje | town | 45.5986 | 13.7711 |
| Muggiò | town | 45.5932 | 9.2271 |
| Mugnano di Napoli | town | 40.9093 | 14.2068 |
| Musile di Piave | town | 45.6174 | 12.5619 |
| Mussomeli | town | 37.5802 | 13.7538 |
| Nardò | town | 40.1763 | 18.0306 |
| Narni | town | 42.5196 | 12.5152 |
| Nave | town | 45.5860 | 10.2879 |
| Negrar di Valpolicella | town | 45.5297 | 10.9400 |
| Nembro | town | 45.7440 | 9.7593 |
| Nereto | town | 42.8190 | 13.8161 |
| Nervesa della Battaglia | town | 45.8254 | 12.2092 |
| Nerviano | town | 45.5536 | 8.9707 |
| Nettuno | town | 41.4575 | 12.6614 |
| Nichelino | town | 44.9955 | 7.6466 |
| Nicosia | town | 37.7481 | 14.3983 |
| Nicotera | town | 38.5533 | 15.9387 |
| Niscemi | town | 37.1465 | 14.3942 |
| Nizza Monferrato | town | 44.7733 | 8.3537 |
| Noale | town | 45.5502 | 12.0720 |
| Nocera Inferiore | town | 40.7472 | 14.6433 |
| Nocera Superiore | town | 40.7416 | 14.6715 |
| Noceto | town | 44.8099 | 10.1773 |
| Noci | town | 40.7947 | 17.1236 |
| Noicattaro | town | 41.0323 | 16.9877 |
| Nola | town | 40.9211 | 14.5327 |
| Nonantola | town | 44.6776 | 11.0436 |
| Norcia | town | 42.7924 | 13.0929 |
| Noto | town | 36.8909 | 15.0707 |
| Nova Milanese | town | 45.5893 | 9.2004 |
| Novate Milanese | town | 45.5316 | 9.1407 |
| Novellara | town | 44.8447 | 10.7299 |
| Noventa Padovana | town | 45.4142 | 11.9508 |
| Noventa Vicentina | town | 45.2906 | 11.5399 |
| Novi di Modena | town | 44.8934 | 10.9012 |
| Novi Ligure | town | 44.7608 | 8.7896 |
| Nùgoro/Nuoro | town | 40.3211 | 9.3297 |
| Occhiobello | town | 44.9213 | 11.5814 |
| Oderzo | town | 45.7834 | 12.4938 |
| Oggiono | town | 45.7913 | 9.3451 |
| Oleggio | town | 45.5972 | 8.6371 |
| Olgiate Comasco | town | 45.7853 | 8.9678 |
| Olgiate Olona | town | 45.6310 | 8.8898 |
| Omegna | town | 45.8798 | 8.4080 |
| Opera | town | 45.3773 | 9.2097 |
| Opicina / Opčine | town | 45.6878 | 13.7886 |
| Orbassano | town | 45.0073 | 7.5369 |
| Orbetello | town | 42.4381 | 11.2107 |
| Oria | town | 40.4973 | 17.6413 |
| Orta di Atella | town | 40.9665 | 14.2680 |
| Orta Nova | town | 41.3299 | 15.7107 |
| Ortona | town | 42.3496 | 14.4039 |
| Orvieto | town | 42.7186 | 12.1088 |
| Orzinuovi | town | 45.4020 | 9.9243 |
| Osimo | town | 43.4861 | 13.4824 |
| Osio Sotto | town | 45.6161 | 9.5891 |
| Ospitaletto | town | 45.5552 | 10.0739 |
| Ostuni | town | 40.7278 | 17.5797 |
| Otieri/Ozieri | town | 40.5859 | 9.0010 |
| Otranto | town | 40.1457 | 18.4908 |
| Ottaviano | town | 40.8498 | 14.4901 |
| Ovada | town | 44.6384 | 8.6453 |
| Ozzano dell'Emilia | town | 44.4450 | 11.4761 |
| Paceco | town | 37.9812 | 12.5574 |
| Pachino | town | 36.7152 | 15.0914 |
| Paderno Dugnano | town | 45.5719 | 9.1692 |
| Paese | town | 45.6727 | 12.1536 |
| Pagani | town | 40.7499 | 14.6133 |
| Palagiano | town | 40.5782 | 17.0374 |
| Palagonia | town | 37.3282 | 14.7462 |
| Palazzolo sull'Oglio | town | 45.5991 | 9.8850 |
| Palestrina | town | 41.8390 | 12.8912 |
| Palma Campania | town | 40.8674 | 14.5500 |
| Palma di Montechiaro | town | 37.1917 | 13.7637 |
| Palmanova | town | 45.9055 | 13.3099 |
| Palmi | town | 38.3575 | 15.8466 |
| Palo del Colle | town | 41.0575 | 16.7008 |
| Palombara Sabina | town | 42.0666 | 12.7658 |
| Pandino | town | 45.4049 | 9.5517 |
| Paola | town | 39.3599 | 16.0396 |
| Parabiago | town | 45.5586 | 8.9480 |
| Parete | town | 40.9589 | 14.1619 |
| Partinico | town | 38.0439 | 13.1198 |
| Paternò | town | 37.5671 | 14.9054 |
| Patti | town | 38.1389 | 14.9648 |
| Pauli/Monserrato | town | 39.2539 | 9.1432 |
| Paullo | town | 45.4170 | 9.3992 |
| Pavullo nel Frignano | town | 44.3397 | 10.8341 |
| Pedara | town | 37.6168 | 15.0602 |
| Pellaro | town | 38.0246 | 15.6510 |
| Pellezzano | town | 40.7252 | 14.7574 |
| Penne | town | 42.4582 | 13.9273 |
| Pergine Valsugana | town | 46.0605 | 11.2407 |
| Pero | town | 45.5102 | 9.0894 |
| Pescantina | town | 45.4834 | 10.8691 |
| Pescasseroli | town | 41.8084 | 13.7893 |
| Peschiera Borromeo | town | 45.4318 | 9.3115 |
| Peschiera del Garda | town | 45.4389 | 10.6920 |
| Pescia | town | 43.9017 | 10.6898 |
| Pianella | town | 42.3960 | 14.0463 |
| Pianezza | town | 45.1058 | 7.5434 |
| Piano di Sorrento | town | 40.6330 | 14.4113 |
| Pianoro | town | 44.3856 | 11.3435 |
| Piazza Armerina | town | 37.3860 | 14.3672 |
| Piedimonte Matese | town | 41.3594 | 14.3766 |
| Pietrasanta | town | 43.9589 | 10.2332 |
| Pieve di Cadore | town | 46.4287 | 12.3753 |
| Pieve di Soligo | town | 45.8998 | 12.1731 |
| Pieve Emanuele | town | 45.3559 | 9.2021 |
| Pinerolo | town | 44.8873 | 7.3319 |
| Pineto | town | 42.6078 | 14.0671 |
| Pioltello | town | 45.5010 | 9.3263 |
| Piombino | town | 42.9232 | 10.5268 |
| Piombino Dese | town | 45.6075 | 11.9994 |
| Piossasco | town | 44.9909 | 7.4629 |
| Piove di Sacco | town | 45.2962 | 12.0356 |
| Pisticci | town | 40.3905 | 16.5567 |
| Pizzighettone | town | 45.1872 | 9.7834 |
| Poggibonsi | town | 43.4677 | 11.1488 |
| Poggio a Caiano | town | 43.8161 | 11.0547 |
| Poggiomarino | town | 40.8031 | 14.5390 |
| Poirino | town | 44.9208 | 7.8469 |
| Policoro | town | 40.2105 | 16.6764 |
| Polignano a Mare | town | 40.9945 | 17.2225 |
| Polistena | town | 38.4065 | 16.0774 |
| Pollena Trocchia | town | 40.8549 | 14.3794 |
| Pomezia | town | 41.6675 | 12.5048 |
| Pomigliano d'Arco | town | 40.9079 | 14.3862 |
| Pompei | town | 40.7491 | 14.5006 |
| Ponsacco | town | 43.6207 | 10.6308 |
| Pontassieve | town | 43.7738 | 11.4346 |
| Ponte Buggianese | town | 43.8409 | 10.7476 |
| Ponte San Giovanni | town | 43.0907 | 12.4391 |
| Ponte San Nicolò | town | 45.3652 | 11.9373 |
| Ponte San Pietro | town | 45.6978 | 9.5875 |
| Pontecagnano Faiano | town | 40.6409 | 14.8819 |
| Pontecorvo | town | 41.4616 | 13.6667 |
| Pontedera | town | 43.6634 | 10.6355 |
| Pontinia | town | 41.4085 | 13.0443 |
| Pontremoli | town | 44.3772 | 9.8830 |
| Ponzano | town | 45.7108 | 12.2238 |
| Popoli Terme | town | 42.1713 | 13.8328 |
| Porcia | town | 45.9595 | 12.6134 |
| Portici | town | 40.8190 | 14.3387 |
| Porto Empedocle | town | 37.2883 | 13.5275 |
| Porto Recanati | town | 43.4351 | 13.6630 |
| Porto San Giorgio | town | 43.1827 | 13.7934 |
| Porto Sant'Elpidio | town | 43.2587 | 13.7584 |
| Porto Viro | town | 45.0253 | 12.2252 |
| Portoferraio | town | 42.8141 | 10.3310 |
| Portogruaro | town | 45.7756 | 12.8375 |
| Portomaggiore | town | 44.6993 | 11.8041 |
| Posthudorra/Porto Torres | town | 40.8370 | 8.4013 |
| Potenza Picena | town | 43.3664 | 13.6207 |
| Pozzallo | town | 36.7265 | 14.8466 |
| Pozzuoli | town | 40.8226 | 14.1219 |
| Praia a Mare | town | 39.9009 | 15.7793 |
| Pratola Peligna | town | 42.0983 | 13.8740 |
| Priolo Gargallo | town | 37.1579 | 15.1860 |
| Priverno | town | 41.4726 | 13.1798 |
| Procida | town | 40.7650 | 14.0239 |
| Prosecco / Prosek | town | 45.7084 | 13.7336 |
| Pulsano | town | 40.3847 | 17.3557 |
| Putignano | town | 40.8492 | 17.1226 |
| Qualiano | town | 40.9188 | 14.1536 |
| Quarrata | town | 43.8475 | 10.9777 |
| Quarto | town | 40.8772 | 14.1402 |
| Quero | town | 45.9210 | 11.9306 |
| Quiliano | town | 44.2925 | 8.4126 |
| Racale | town | 39.9631 | 18.0938 |
| Racconigi | town | 44.7698 | 7.6789 |
| Raffadali | town | 37.4040 | 13.5321 |
| Ramacca | town | 37.3880 | 14.6927 |
| Randazzo | town | 37.8779 | 14.9462 |
| Rapallo | town | 44.3492 | 9.2316 |
| Ravanusa | town | 37.2682 | 13.9731 |
| Recanati | town | 43.4035 | 13.5486 |
| Recco | town | 44.3618 | 9.1433 |
| Reggello | town | 43.6831 | 11.5369 |
| Rende | town | 39.3320 | 16.1844 |
| Rescaldina | town | 45.6160 | 8.9489 |
| Rezzato | town | 45.5142 | 10.3169 |
| Rho | town | 45.5289 | 9.0416 |
| Riano | town | 42.1001 | 12.5057 |
| Ribera | town | 37.5028 | 13.2662 |
| Riccia | town | 41.4840 | 14.8351 |
| Riccione | town | 43.9983 | 12.6474 |
| Riesi | town | 37.2820 | 14.0824 |
| Rignano Flaminio | town | 42.2100 | 12.4811 |
| Rionero in Vulture | town | 40.9262 | 15.6694 |
| Riposto | town | 37.7319 | 15.2042 |
| Riva del Garda | town | 45.8848 | 10.8397 |
| Rivalta di Torino | town | 45.0340 | 7.5184 |
| Rivarolo Canavese | town | 45.3320 | 7.7230 |
| Rivoli | town | 45.0697 | 7.5177 |
| Rivolta d'Adda | town | 45.4707 | 9.5125 |
| Robbio | town | 45.2900 | 8.5933 |
| Rocca di Papa | town | 41.7608 | 12.7096 |
| Rocca Priora | town | 41.7911 | 12.7620 |
| Roccadaspide | town | 40.4254 | 15.1918 |
| Romano d'Ezzelino | town | 45.7962 | 11.7584 |
| Romano di Lombardia | town | 45.5202 | 9.7553 |
| Ronchi dei Legionari | town | 45.8278 | 13.5018 |
| Rosarno | town | 38.4873 | 15.9765 |
| Roseto degli Abruzzi | town | 42.6776 | 14.0145 |
| Rosignano Solvay | town | 43.3960 | 10.4340 |
| Rosolini | town | 36.8203 | 14.9536 |
| Rossano | town | 39.5750 | 16.6333 |
| Rossano Stazione | town | 39.5995 | 16.6330 |
| Rosà | town | 45.7244 | 11.7627 |
| Rovato | town | 45.5670 | 9.9986 |
| Rovereto | town | 45.8865 | 11.0452 |
| Rozzano | town | 45.3830 | 9.1545 |
| Rubano | town | 45.4287 | 11.7883 |
| Rubiera | town | 44.6532 | 10.7811 |
| Russi | town | 44.3719 | 12.0326 |
| Rutigliano | town | 41.0112 | 17.0055 |
| Ruvo di Puglia | town | 41.1172 | 16.4845 |
| S'Aliguera/l'Alguer/Alghero | town | 40.5587 | 8.3153 |
| Sabaudia | town | 41.3016 | 13.0259 |
| Sacile | town | 45.9548 | 12.5034 |
| Sala Consilina | town | 40.3982 | 15.5964 |
| Salemi | town | 37.8174 | 12.8010 |
| Salsomaggiore Terme | town | 44.8148 | 9.9796 |
| Saluzzo | town | 44.6446 | 7.4926 |
| Salzano | town | 45.5213 | 12.1064 |
| Salò | town | 45.6057 | 10.5201 |
| Samarate | town | 45.6282 | 8.7843 |
| San Bartolomeo in Galdo | town | 41.4098 | 15.0154 |
| San Benedetto del Tronto | town | 42.9525 | 13.8807 |
| San Bonifacio | town | 45.3956 | 11.2701 |
| San Casciano in Val di Pesa | town | 43.6570 | 11.1857 |
| San Cataldo | town | 37.4872 | 13.9918 |
| San Cesareo | town | 41.8192 | 12.8003 |
| San Cipriano d'Aversa | town | 40.9988 | 14.1317 |
| San Colombano al Lambro | town | 45.1817 | 9.4889 |
| San Daniele del Friuli | town | 46.1600 | 13.0106 |
| San Donato Milanese | town | 45.4181 | 9.2716 |
| San Donà di Piave | town | 45.6295 | 12.5641 |
| San Felice a Cancello | town | 41.0124 | 14.4830 |
| San Felice Circeo | town | 41.2326 | 13.0894 |
| San Felice sul Panaro | town | 44.8394 | 11.1432 |
| San Ferdinando di Puglia | town | 41.3026 | 16.0705 |
| San Gennaro Vesuviano | town | 40.8604 | 14.5292 |
| San Giorgio a Cremano | town | 40.8293 | 14.3342 |
| San Giorgio del Sannio | town | 41.0620 | 14.8538 |
| San Giorgio Ionico | town | 40.4566 | 17.3787 |
| San Giovanni in Fiore | town | 39.2537 | 16.6978 |
| San Giovanni in Persiceto | town | 44.6387 | 11.1874 |
| San Giovanni la Punta | town | 37.5774 | 15.0942 |
| San Giovanni Lupatoto | town | 45.3820 | 11.0449 |
| San Giovanni Rotondo | town | 41.7069 | 15.7288 |
| San Giovanni Teatino | town | 42.4105 | 14.2010 |
| San Giovanni Valdarno | town | 43.5649 | 11.5306 |
| San Giuliano Milanese | town | 45.3950 | 9.2843 |
| San Giuliano Terme | town | 43.7630 | 10.4410 |
| San Giuseppe Vesuviano | town | 40.8298 | 14.5044 |
| San Giustino | town | 43.5490 | 12.1758 |
| San Gregorio di Catania | town | 37.5652 | 15.1118 |
| San Lazzaro di Savena | town | 44.4716 | 11.4049 |
| San Marcellino | town | 40.9864 | 14.1753 |
| San Marco in Lamis | town | 41.7131 | 15.6398 |
| San Martino Buon Albergo | town | 45.4233 | 11.0934 |
| San Martino di Lupari | town | 45.6487 | 11.8570 |
| San Martino in Pensilis | town | 41.8704 | 15.0112 |
| San Marzano sul Sarno | town | 40.7752 | 14.5874 |
| San Maurizio Canavese | town | 45.2167 | 7.6312 |
| San Mauro Pascoli | town | 44.1065 | 12.4149 |
| San Mauro Torinese | town | 45.1044 | 7.7620 |
| San Miniato | town | 43.6797 | 10.8501 |
| San Nicandro Garganico | town | 41.8385 | 15.5653 |
| San Nicola la Strada | town | 41.0518 | 14.3313 |
| San Nicolò a Trebbia | town | 45.0542 | 9.6095 |
| San Pancrazio Salentino | town | 40.4191 | 17.8394 |
| San Pellegrino Terme | town | 45.8386 | 9.6647 |
| San Pietro in Cariano | town | 45.5209 | 10.8864 |
| San Pietro in Casale | town | 44.6990 | 11.4029 |
| San Pietro Vernotico | town | 40.4915 | 17.9989 |
| San Prisco | town | 41.0857 | 14.2784 |
| San Salvo | town | 42.0433 | 14.7272 |
| San Severino Marche | town | 43.2290 | 13.1780 |
| San Severo | town | 41.6898 | 15.3776 |
| San Stino di Livenza | town | 45.7311 | 12.6800 |
| San Valentino Torio | town | 40.7930 | 14.5980 |
| San Vito al Tagliamento | town | 45.9145 | 12.8566 |
| San Vito dei Normanni | town | 40.6562 | 17.7037 |
| Sanremo | town | 43.8170 | 7.7751 |
| Sansepolcro | town | 43.5701 | 12.1404 |
| Sant'Agata de' Goti | town | 41.0885 | 14.5038 |
| Sant'Agata di Militello | town | 38.0681 | 14.6333 |
| Sant'Agnello | town | 40.6300 | 14.3971 |
| Sant'Ambrogio di Valpolicella | town | 45.5221 | 10.8344 |
| Sant'Anastasia | town | 40.8669 | 14.4048 |
| Sant'Angelo Lodigiano | town | 45.2381 | 9.4087 |
| Sant'Antimo | town | 40.9457 | 14.2314 |
| Sant'Antonio Abate | town | 40.7237 | 14.5465 |
| Sant'Arpino | town | 40.9595 | 14.2489 |
| Sant'Egidio alla Vibrata | town | 42.8210 | 13.7179 |
| Sant'Elpidio a Mare | town | 43.2347 | 13.6878 |
| Sant'Ilario d'Enza | town | 44.7605 | 10.4499 |
| Santa Croce / Križ | town | 45.7333 | 13.6940 |
| Santa Croce Camerina | town | 36.8279 | 14.5255 |
| Santa Croce sull'Arno | town | 43.7101 | 10.7819 |
| Santa Flavia | town | 38.0813 | 13.5254 |
| Santa Margherita Ligure | town | 44.3347 | 9.2127 |
| Santa Maria a Monte | town | 43.6981 | 10.6930 |
| Santa Maria a Vico | town | 41.0269 | 14.4652 |
| Santa Maria Capua Vetere | town | 41.0799 | 14.2564 |
| Santa Maria la Carità | town | 40.7210 | 14.5128 |
| Santa Marinella | town | 42.0355 | 11.8679 |
| Santarcangelo di Romagna | town | 44.0634 | 12.4467 |
| Santena | town | 44.9491 | 7.7718 |
| Santeramo in Colle | town | 40.7930 | 16.7553 |
| Santhià | town | 45.3667 | 8.1742 |
| Santo Stefano di Magra | town | 44.1651 | 9.9173 |
| Santu Antiogu/Sant'Antioco | town | 39.0648 | 8.4563 |
| Sapri | town | 40.0751 | 15.6298 |
| Sarezzo | town | 45.6537 | 10.2032 |
| Sarno | town | 40.8108 | 14.6198 |
| Saronno | town | 45.6257 | 9.0373 |
| Sarzana | town | 44.1132 | 9.9600 |
| Sasso Marconi | town | 44.3996 | 11.2476 |
| Sassuolo | town | 44.5410 | 10.7829 |
| Sava | town | 40.4034 | 17.5584 |
| Saviano | town | 40.9056 | 14.5050 |
| Savigliano | town | 44.6440 | 7.6559 |
| Savignano sul Rubicone | town | 44.0925 | 12.3991 |
| Scafati | town | 40.7500 | 14.5269 |
| Scalea | town | 39.8144 | 15.7914 |
| Scandiano | town | 44.5993 | 10.6878 |
| Scandicci | town | 43.7567 | 11.1848 |
| Scanzorosciate | town | 45.7108 | 9.7350 |
| Schio | town | 45.7114 | 11.3554 |
| Schlanders - Silandro | town | 46.6281 | 10.7735 |
| Sciacca | town | 37.5068 | 13.0819 |
| Scicli | town | 36.7936 | 14.7070 |
| Scordia | town | 37.2964 | 14.8462 |
| Scorzè | town | 45.5714 | 12.1084 |
| Sedico | town | 46.1110 | 12.0971 |
| Sedriano | town | 45.4883 | 8.9687 |
| Segrate | town | 45.4907 | 9.2948 |
| Segusino | town | 45.9167 | 11.9539 |
| Selvazzano Dentro | town | 45.3898 | 11.7859 |
| Senago | town | 45.5779 | 9.1220 |
| Senigallia | town | 43.7150 | 13.2180 |
| Seravezza | town | 43.9947 | 10.2258 |
| Seregno | town | 45.6497 | 9.2054 |
| Seriate | town | 45.6844 | 9.7180 |
| Serravalle | town | 43.9699 | 12.4803 |
| Serravalle Pistoiese | town | 43.9059 | 10.8330 |
| Sessa Aurunca | town | 41.2369 | 13.9347 |
| Sesto Calende | town | 45.7240 | 8.6344 |
| Sesto Fiorentino | town | 43.8317 | 11.1992 |
| Sesto San Giovanni | town | 45.5348 | 9.2372 |
| Sestri Levante | town | 44.2715 | 9.3959 |
| Sestu | town | 39.2999 | 9.0926 |
| Settimo Milanese | town | 45.4795 | 9.0547 |
| Settimo Torinese | town | 45.1372 | 7.7713 |
| Seveso | town | 45.6435 | 9.1374 |
| Sezze | town | 41.4984 | 13.0592 |
| Siderno | town | 38.2751 | 16.2974 |
| Signa | town | 43.7807 | 11.0965 |
| Silea | town | 45.6534 | 12.2960 |
| Silvi Marina | town | 42.5527 | 14.1174 |
| Sinalunga | town | 43.2121 | 11.7365 |
| Sirmione | town | 45.4929 | 10.6077 |
| Sistiana / Sesljan | town | 45.7716 | 13.6373 |
| Soliera | town | 44.7383 | 10.9248 |
| Solofra | town | 40.8291 | 14.8456 |
| Somma Lombardo | town | 45.6836 | 8.7071 |
| Somma Vesuviana | town | 40.8716 | 14.4361 |
| Sommacampagna | town | 45.4078 | 10.8408 |
| Soncino | town | 45.3998 | 9.8735 |
| Sondrio | town | 46.1712 | 9.8716 |
| Sonnino | town | 41.4143 | 13.2415 |
| Sora | town | 41.7203 | 13.6140 |
| Soresina | town | 45.2871 | 9.8570 |
| Sorrento | town | 40.6249 | 14.3748 |
| Soverato | town | 38.6877 | 16.5500 |
| Spilamberto | town | 44.5334 | 11.0241 |
| Spilimbergo | town | 46.1113 | 12.9016 |
| Spinea | town | 45.4912 | 12.1650 |
| Spoleto | town | 42.7343 | 12.7382 |
| Spoltore | town | 42.4552 | 14.1406 |
| Spresiano | town | 45.7804 | 12.2593 |
| Squinzano | town | 40.4365 | 18.0418 |
| Statte | town | 40.5632 | 17.2098 |
| Sterzing - Vipiteno | town | 46.8963 | 11.4319 |
| Stezzano | town | 45.6514 | 9.6535 |
| Stradella | town | 45.0759 | 9.2937 |
| Sulmona | town | 42.0474 | 13.9270 |
| Surbo | town | 40.3960 | 18.1334 |
| Suzzara | town | 44.9920 | 10.7432 |
| Sìnnia/Sinnai | town | 39.3042 | 9.2035 |
| Sòssu/Sorso | town | 40.7966 | 8.5778 |
| Tagliacozzo | town | 42.0693 | 13.2547 |
| Talsano | town | 40.4085 | 17.2804 |
| Taormina | town | 37.8512 | 15.2830 |
| Tarcento | town | 46.2156 | 13.2221 |
| Tarquinia | town | 42.2532 | 11.7592 |
| Tarvisio | town | 46.5053 | 13.5784 |
| Taurianova | town | 38.3550 | 16.0148 |
| Taurisano | town | 39.9566 | 18.2141 |
| Taviano | town | 39.9835 | 18.0868 |
| Teano | town | 41.2511 | 14.0671 |
| Terlizzi | town | 41.1302 | 16.5425 |
| Termini Imerese | town | 37.9836 | 13.6956 |
| Termoli | town | 41.9983 | 14.9939 |
| Terraba/Terralba | town | 39.7203 | 8.6361 |
| Terracina | town | 41.2871 | 13.2492 |
| Terranoa/Olbia | town | 40.9233 | 9.5027 |
| Terranuova Bracciolini | town | 43.5512 | 11.5858 |
| Terrasini | town | 38.1528 | 13.0821 |
| Terzigno | town | 40.8124 | 14.4965 |
| Teverola | town | 40.9956 | 14.2074 |
| Thiene | town | 45.7060 | 11.4797 |
| Thiniscole/Siniscola | town | 40.5732 | 9.6940 |
| Tirano | town | 46.2157 | 10.1732 |
| Tivoli | town | 41.9609 | 12.7989 |
| Tivoli Terme | town | 41.9545 | 12.7177 |
| Todi | town | 42.7824 | 12.4063 |
| Tolentino | town | 43.2088 | 13.2844 |
| Tolmezzo | town | 46.4054 | 13.0158 |
| Torre Annunziata | town | 40.7525 | 14.4550 |
| Torre del Greco | town | 40.7879 | 14.3683 |
| Torre Santa Susanna | town | 40.4656 | 17.7356 |
| Torremaggiore | town | 41.6875 | 15.2930 |
| Torri di Quartesolo | town | 45.5193 | 11.6171 |
| Tortolì | town | 39.9266 | 9.6592 |
| Tortona | town | 44.8967 | 8.8641 |
| Tortoreto | town | 42.8040 | 13.9137 |
| Trabia | town | 37.9944 | 13.6564 |
| Tradate | town | 45.7143 | 8.9041 |
| Travagliato | town | 45.5239 | 10.0798 |
| Traversetolo | town | 44.6392 | 10.3818 |
| Trebaseleghe | town | 45.5918 | 12.0510 |
| Trecastagni | town | 37.6161 | 15.0792 |
| Trecate | town | 45.4320 | 8.7350 |
| Tremestieri Etneo | town | 37.5765 | 15.0732 |
| Trentola Ducenta | town | 40.9762 | 14.1772 |
| Trepuzzi | town | 40.4055 | 18.0706 |
| Treviglio | town | 45.5211 | 9.5925 |
| Trevignano | town | 45.7371 | 12.0671 |
| Treviolo | town | 45.6715 | 9.6117 |
| Trezzano sul Naviglio | town | 45.4182 | 9.0710 |
| Trezzo sull'Adda | town | 45.6095 | 9.5193 |
| Tricase | town | 39.9304 | 18.3553 |
| Triggiano | town | 41.0635 | 16.9217 |
| Trinitapoli | town | 41.3588 | 16.0874 |
| Trino | town | 45.1939 | 8.2970 |
| Trivento | town | 41.7814 | 14.5511 |
| Trofarello | town | 44.9836 | 7.7452 |
| Tropea | town | 38.6753 | 15.8948 |
| Turi | town | 40.9173 | 17.0212 |
| Tèmpiu/Tempio Pausania | town | 40.8974 | 9.1035 |
| Ugento | town | 39.9285 | 18.1623 |
| Umbertide | town | 43.3056 | 12.3366 |
| Urbino | town | 43.7263 | 12.6363 |
| Vaiano | town | 43.9690 | 11.1241 |
| Valdagno | town | 45.6413 | 11.3041 |
| Valderice | town | 38.0390 | 12.6170 |
| Valdobbiadene | town | 45.9014 | 11.9955 |
| Valeggio sul Mincio | town | 45.3537 | 10.7346 |
| Valenza | town | 45.0148 | 8.6457 |
| Valenzano | town | 41.0453 | 16.8851 |
| Vallo della Lucania | town | 40.2297 | 15.2658 |
| Valmadrera | town | 45.8463 | 9.3582 |
| Valmontone | town | 41.7769 | 12.9177 |
| Varallo | town | 45.8146 | 8.2542 |
| Varazze | town | 44.3593 | 8.5753 |
| Varedo | town | 45.5973 | 9.1566 |
| Varzi | town | 44.8235 | 9.1969 |
| Vasto | town | 42.1243 | 14.7059 |
| Vecchiano | town | 43.7833 | 10.3844 |
| Vedelago | town | 45.6868 | 12.0189 |
| Veglie | town | 40.3351 | 17.9652 |
| Velletri | town | 41.6867 | 12.7770 |
| Venafro | town | 41.4834 | 14.0451 |
| Venaria Reale | town | 45.1348 | 7.6269 |
| Venosa | town | 40.9613 | 15.8149 |
| Ventimiglia | town | 43.7918 | 7.6033 |
| Verbania | town | 45.9344 | 8.5580 |
| Veroli | town | 41.6913 | 13.4176 |
| Verucchio | town | 43.9836 | 12.4212 |
| Vetralla | town | 42.3205 | 12.0575 |
| Viadana | town | 44.9268 | 10.5202 |
| Viareggio | town | 43.8672 | 10.2506 |
| Vibo Valentia | town | 38.6748 | 16.0985 |
| Vico Equense | town | 40.6623 | 14.4265 |
| Vieste | town | 41.8828 | 16.1792 |
| Vigevano | town | 45.3171 | 8.8586 |
| Vignola | town | 44.4784 | 11.0091 |
| Vigodarzere | town | 45.4582 | 11.8829 |
| Vigonza | town | 45.4430 | 11.9831 |
| Villa Carcina | town | 45.6322 | 10.1944 |
| Villa d'Agri | town | 40.3548 | 15.8258 |
| Villa Literno | town | 41.0097 | 14.0743 |
| Villa San Giovanni | town | 38.2181 | 15.6385 |
| Villabate | town | 38.0765 | 13.4437 |
| Villafranca di Verona | town | 45.3509 | 10.8460 |
| Villanova | town | 41.9635 | 12.7543 |
| Villaricca | town | 40.9216 | 14.1898 |
| Villasanta | town | 45.6041 | 9.2999 |
| Villorba | town | 45.7394 | 12.2327 |
| Vimercate | town | 45.6140 | 9.3701 |
| Vimodrone | town | 45.5128 | 9.2847 |
| Vinci | town | 43.7874 | 10.9271 |
| Vinovo | town | 44.9483 | 7.6338 |
| Vittoria | town | 36.9515 | 14.5305 |
| Vittorio Veneto | town | 45.9898 | 12.2958 |
| Voghera | town | 44.9927 | 9.0087 |
| Volla | town | 40.8784 | 14.3429 |
| Volpago del Montello | town | 45.7781 | 12.1198 |
| Volpiano | town | 45.2017 | 7.7770 |
| Volterra | town | 43.4003 | 10.8600 |
| Zagarolo | town | 41.8384 | 12.8310 |
| Zevio | town | 45.3751 | 11.1359 |
| Zola Predosa | town | 44.4897 | 11.2183 |

Every settlement this country has — down to the hamlets and the neighbourhoods — is in `cities/`, one row per place, the same `[id, lat, lon, name, kind]` shape as `places/`.
