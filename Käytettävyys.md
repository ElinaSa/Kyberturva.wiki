# Verkkoyhteyksien testaaminen
Verkkoyhteyksien toimivuutta voidaan testata käyttöjärjestelmän peruskomentojen avulla. Suurin osa toiminnoista pitää suorittaa järjestelmänvalvojan oikeuksin.

## Verkkoasetukset
- Käytössä olevat verkkoasetukset saadaan komennolla `ipconfig /all`.
- DHCP-palvelimelta saadut verkkoasetukset nollataan komennolla `ipconfig /release`.
- Uudet asetukset pyydetään komennolla `ipconfig /renew`.

> :bulb: Parametri, jonka eteen tulee kauttaviiva (`/`) on nimeltään valitsin (switch). Windows- ja DOS-komennot käyttävät valitsimia. Osa verkkokomennoista periytyy UNIX-käyttöjärjestelmästä ja siksi osassa komentoja käytetään tavuviivaa parametrien edessä. Esim. `arp -a`. Komennot voivat myös olla useammasta osasta koostuvia, esim. `route print`.

## Yhteyden muodostuminen
Yhteyden muodostuminen edellyttää nimenselvityksen ja reitityksen oikeaa toimintaa. Testaamiseen käytetään **PING**-komentoa (Packet Internet Gropher).

Esim. komento `ping www.raseko.fi` selvittää, vastaako Rasekon web-palvelin.

C:\Users\mikavainio>ping ict-opinnot.starasoft.intra

Pinging stara-sps19.starasoft.intra [10.66.0.21] with 32 bytes of data:
Reply from 10.66.0.21: bytes=32 time<1ms TTL=127
Reply from 10.66.0.21: bytes=32 time<1ms TTL=127
Reply from 10.66.0.21: bytes=32 time<1ms TTL=127
Reply from 10.66.0.21: bytes=32 time=1ms TTL=127

Ping statistics for 10.66.0.21:
    Packets: Sent = 4, Received = 4, Lost = 0 (0% loss),
Approximate round trip times in milli-seconds:
    Minimum = 0ms, Maximum = 1ms, Average = 0ms


DNS-palvelu toimii, koska ping kertoo palvelimen IP-osoitteen `10.66.0.21`. Myös yhteys on kunnossa koska kaikkiin neljä lähetettyä testipakettia tulivat takaisin lähettäjälle.

> :warning: PING-komento käyttää ICMP-protokollaa (Internet Control Message Protocol), jossa ei ole porttinumeroita. Tästä syystä NAT-palvelua käytettäessä vastauksia ei välttämättä saada, koska NAT-palvelin ohjaa vastaukset väärälle koneelle.

## DNS-vikojen selvittäminen
Komennolla `nslookup` saa yhteyden omissa asetuksissa määriteltyyn nimipalvelimeen. Seuraavassa esimerkissä kysytään Rasekon web-palvelimen tietoja:

![image](https://github.com/ElinaSa/Kyberturva/assets/156064412/eda53e51-34d8-48a8-8b3e-d9b377eb19f1)

Vastaus saatiin oman nimipalvelimen välimuistista (non-authoritative answer). Vastauksesta selviää, että palvelimen todellinen nimi on `fi-rantala.seravo.com` ja että sillä on 2 IPv6-osoittetta ja 2 IPv4 osoitetta.

## Reititysongelmien selvittäminen
Jos nimenselvityksessä ei ole ongelmia, lähdetään selvittämään, miksi yhteyttä ei voi muodostaa. Yleensä aloitetaan selvittämällä, kuinka pitkälle reititys toimii: onko vika omassa verkossa vai operaattorin verkossa tai kenties syvemmällä internetissä. Selvitys tehdään `tracert`-komennolla:
![image](https://github.com/ElinaSa/Kyberturva/assets/156064412/32cd3e7a-8fa0-42ab-808c-e73cc6b726ba)

Taulukosta nähdään, että liikenne menee omalta reitittimeltä eli oletusyhdyskäytävältä (`192.168.231.1`) toiselle intranet-osoitteella varustetulle reitittimelle `192.168.66.1` ja sieltä operaattorin (DNA) reitittimelle. Reitittimet, joiden nimessä on `ficix.fi` ovat eri operaattoreiden verkkoja yhdistäviä reitittimiä. FICIX on lyhenne sanoista **Finish Comercial Internet eXchange**.

Jos reitinselvitys katkeaa heti alkuunsa, vika on lähimmässä reitittimessä tai koneen IP-asetuksissa. Omat asetukset tarkistetaan `ipconfig`-komennolla. Jos reitittimen IP-osoite (default gateway) on oikein, selvitetään onko se käynnissä ja verkossa. Sen voi tehdä esim. PING-komennolla. Jos kaapeli on irti tai reititin ei ole päällä sen MAC-osoitetta ei löydy silloin ARP-välimuistista. Asian voi tarkistaa `arp -a`-komennolla. Se antaa esim. seuraavan taulukon:

![image](https://github.com/ElinaSa/Kyberturva/assets/156064412/ea5844a6-d501-4687-a4b9-6018302c3a7c)


Taulukosta nähdään, että `192.168.231.1` on ilmoittanut MAC-osoitteekseen `c8-cb-b8-de-6b-00`, joten kaapeli on kiinni ja laitteen virrat ovat päällä.

Virhe voi olla koneen reititystaulussa. Sen sisältö selvitetään seuraavaksi `route print`-komennolla, joka antaa seuraavan vastauksen:

![image](https://github.com/ElinaSa/Kyberturva/assets/156064412/d47e0e73-867b-4d42-84fe-2079726f65a0)

Reititystaulun ensimmäinen rivi kertoo, että kaikkien listaamattomien verkkojen liikenne ohjataan reitittimen `192.168.231.1` kautta ja että verkkokortilla `192.168.231.100` on siihen suhteellisen nopea yhteys (Metric 25).

> :warning: Tämä ns. kustannus (Metric) vaihtelee eri käyttöjärjestelmissä. Nykyisessä Windows:n reititystaulussa suuremmat numerot tarkoittavat parempaa nopeutta. Monissa muissa järjestelmissä pieni numero merkitsee nopeampaa yhteyttä ja 255 tarkoittaa saavuttamatonta verkkoa eli katkennutta yhteyttä. Uusimmissa Windows-versioissa kustannukset kuvaavat verkon nopeutta.

Seuraavaksi selvitetään, onko palomuurissa virheellinen sääntö joka estää yhteyden muodostamisen.

`kuvat kopioitu opettajan repositoriosta https://github.com/Raision-seudun-koulutuskuntayhtyma/Kyberturva/wiki/K%C3%A4ytett%C3%A4vyys`