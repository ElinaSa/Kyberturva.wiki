# VMWare-verkko

VMWaren NAT-verkossa on CP/IP -verkon ydinpalvelut. Koulun koneissa verkko on seuraavanlainen:


![VMWareNATVerkko drawio](https://github.com/ElinaSa/Kyberturva/assets/156064412/51158efb-d894-40c9-899b-9a89c441c610)

## DNS-palvelimet
DNS-palvelimen tehtävänä on kertoa, mistä IP-osoitteesta palvelin löytyy. Esimerkiksi, jos käyttäjä kirjoittaa selaimen osoiteriville **www.raseko.fi**, selain ottaa yhteyden tietokoneen asetuksissa määriteltyyn DNS-palvelimeen ja kysyy siltä, mikä IP-osoite www.raseko.fi-koneella on. Jos oman koneen asetuksissa määritelty DNS-palvelin ei tiedä vastausta, se välittää kysymyksen eteenpäin seuraavalle DNS-palvelimelle. Oletuksena DNS-palvelimena on VMWaren DNS-palvelin. Se välittää kysymyksen edelleen luokan DNS-palvelimille. Jos ne eivät osaa vastata, kysymys menee Rasekon Internet-operaattorin DNS-palvelimelle.

Kun rakennetaan Windows-toimialue (domain), ensin asennetaan hakemistopalvelin (Active Directory), jonka asennuksen yhteydessä luodaan toimialueen DNS-palvelin. Kaikissa toimialueeseen liitettävissä koneissa ensisijaisesna DNS-palvelimena pitää olla tämän palvelimen IP-osoite. Esimerkin tapauksessa ´192.168.196.10´

