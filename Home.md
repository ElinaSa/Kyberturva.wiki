# VMWare-verkko

VMWaren NAT-verkossa on CP/IP -verkon ydinpalvelut. Koulun koneissa verkko on seuraavanlainen:

![VMWareNATVerkko drawio](https://github.com/ElinaSa/Kyberturva/assets/156064412/8b50d0b7-0ca8-4e91-8754-f8ffb4c10062)

## DNS-palvelimet
DNS-palvelimen tehtävänä on kertoa, mistä IP-osoitteesta palvelin löytyy. Esimerkiksi, jos käyttäjä kirjoittaa selaimen osoiteriville **www.raseko.fi**, selain ottaa yhteyden tietokoneen asetuksissa määriteltyyn DNS-palvelimeen ja kysyy siltä, mikä IP-osoite www.raseko.fi-koneella on. Jos oman koneen asetuksissa määritelty DNS-palvelin ei tiedä vastausta, se välittää kysymyksen eteenpäin seuraavalle DNS-palvelimelle. Oletuksena DNS-palvelimena on VMWaren DNS-palvelin. Se välittää kysymyksen edelleen luokan DNS-palvelimille. Jos ne eivät osaa vastata, kysymys menee Rasekon Internet-operaattorin DNS-palvelimelle.

