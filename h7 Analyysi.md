# h7 Analyysi

## x) Luntti. Tee tiivistelmä, "cheatsheet" kurssin alueesta. "Is it actionable?"

Kurssin alueista olisi saanut huimasti enemmän tietoa kirjoitettua, mutta tässä nyt erittäin tiivistetysti jokaisesta alueesta.  

1. Radioliikenne, WebSDR

   **WebSDR**: Vastaanota ja kuuntele eri radiotaajuuksia selaimella.
   **AM/FM/LSB**:n avulla valitaan signaaliin sopivin vastaanottotapa.
   ````
   AM = Amplituudimodulaatio, muutetaan signaalin amplituudia
   FM = Taajuusmodulaatio, muutetaan signaalin taajuutta
   LSB = Lower Sideband eli alempi sivukaista heikompia signaaleja varten, käytetään amatööriradioissa
   ````

2. Verkkoliikenne ja Wireshark

   Verkkotietojen tarkastelua Linuxissa:
   | Komento | Tarkoitus
   | --- | --- |
   | ip link | Näyttää verkkoliitännät |
   | ip addr | Näyttää IP ja MAC osoitteet |
   | ip route | Näyttää reititystaulun |

   Wireshark  
   Wireshark on verkkoliikenteen analysointityökalu, jolla voi kaapata ja tutkia verkossa kulkevia paketteja.  
   - Kaappaa verkkoliikennettä valitsemalla oikea verkkoliitäntä, esim. eth0, wlan0 tai enp1s0
   - Aloita liikenteen kaappaaminen sinisestä eväkuvakkeesta
   - Luo verkkoliikennettä, esim. avaamalla verkkosivu
   - Pysäytä kaappaus ja tutki paketteja
   - Tallenna kaappauksia PCAP-tiedostoina
   - Avaa aikaisempia kaappauksia, **File** -> **Open**
  
   Wiresharkissa pystyy suodattamaan liikennettä, eri filttereillä, kuten:
   | Suodatin | Liikenne |
   | --- | --- |
   | arp | ARP-liikenne |
   | icmp | ICMP-liikenne |
   | tcp | TCP-liikenne |
   | udp | UDP-liikenne |
   | dns | DNS-liikenne |
   | tls | TLS-liikenne |
   | ip.addr == xxx.xxx.x.x | Tietyn IP-osoitteen liikenne |
   | tcp.port == xx | Tietyn portin TCP-liikenne |

   TCP/IP-liikenteen analysointia
   - Analysoi lähde ja kohdeosoitteita
   - Analysoi protokollia ja portteja
   - TCP-yhteyden muodostuminen, **SYN** -> **SYN/ACK** -> **ACK**
   - Analysoi eri pakettien sisältöä
   - TLS pakettien liikenne on salattua, jonka sisälöä ei voi ihmetellä suoraan ilman tarvittavia salauksen purkutietoja. Kuitenkin yhteyden metatietoja voi analysoida.
  
  3. Radiosignaalien analysointia, rtl_433 ja URH
      ````
      rtl_433 = Vastaanota ja tunnista radiolaitteiden lähettämiä signaaleja
      URH = Universal Radio Hacker, analysoi ja demoduloi radiosignaaleja
      ASK = Amplitude Shift Keying, tieto välitetään muuttamalla signaalin amplituudia
      OOK = On-Off Keying, ASK:n muoto, jossa signaali on joko päällä tai pois päältä
      Raw bits = Signaalista muodostettu bittijono
      ````
      Signaalin analysoinnin vaiheita:
      1. Vastaanota signaali
      2. Vie signaali URH:iin
      3. Tarkastele signaalin rakennetta
      4. Demoduloi signaali
      5. Ihmettele muodostunutta bittijonoa ja selvitä sen sisältöä

  4. RFID ja NFC
       RFID on radiotaajuuksiin perustuva tunnistustekniikka, jolla voi tunnistaa ja lukea tunnisteita langattomasti.
       NFC on lyhyen kantaman langaton tiedonsiirtotekniikka. NFC on RFID:n "alaluokka".
       RFID ja NFC on käytössä mm:
       ````
       Maksukorteissa
       Passeissa
       Kulkukorteissa
       Puhelimien lähimaksussa
       Eri NFC avaimissa ja tunnisteissa
       ````
       RFID ja NFC tunnisteisiin voi liittyä tietoturvariskejä, kuten:
       ````
       Tunnisteen luvaton lukeminen
       Tietojen kopiointi
       Tunnisteen kloonaaminen
       Tiedonsiirron salakuuntelu
       Heikkojen tunnistautumis ja salausmenetelmien hyödyntäminen
       ````
       Eri suojauskeinoja ovat esim. vahva salaus, kaksisuuntainen tunnistautuminen, käyttöoikeuksien hallinta ja RFID suojaavat kotelot sekä lompakot.

       **APDU**  
       APDU on älykorttien ja lukijalaitteiden välistä tiedonsiirtoa varten käytettävä komentorakenne.  
       APDU komennoilla on eri kenttiä, kuten:
       ````
       CLA = Komennon luokka
       INS = Suoritettava komento
       P1 = Parametri 1
       P2 = Parametri 2
       Lc = Lähetettävän datan pituus
       Data = Lähetettävä tieto
       Le = Odotetun vastauksen pituus
       ````
       Vastaus APDU voi sisältää palautettua dataa ja kaksi tilakoodia:  
       **SW1** = vastauksen ensimmäinen tilakooditavu  
       **SW2** = Vastauksen toinen tilakooditavu  
       Tilakoodit voivat olla esim.  
       **90 00** = Komento onnistui  
       **6A 82** = Pyydettyä tiedostoa tai kohdetta ei löytynyt.  
       
5.  ARP, ICMP ja TCP hyökkäyksiä
       **ARP poisoning**
       - ARP selvittää IP-osoitetta vastaavan MAC-osoitteen
       - ARP poisoningissa vääristetään väärennetyillä ARP-viesteillä laitteen ARP-välimuistia
       - Liikennettä voidaan ohjata hyökkääjän koneelle
       - Wiresharkissa pystyy tarkastella epäilyttäviä ARP-vastauksia sekä IP ja MAC osoitteiden vastaavuuksia

       **ICMP spoofing**
       - ICMP-paketteihin voidaan väärentää lähde IP-osoite
       - Vastaanottaja voi luulla, että paketti tulee toiselta laitteelta
       - ICMP ei itsessään todenna lähettäjän IP-osoitetta
       - Voi olla osana esim. liikenteen väärentämisessä tai palvelunestohyökkäyksessä

       **TCP Session Hijacking**
       - Hyökkääjä yrittää kaapata olemassa olevan TCP-yhteyden
       - Pyritään selvittämään yhteyden TCP SEQ ja ACK numerot
       - Väärennettyjä TCP paketteja voidaan yrittää syöttää olemassa olevaan yhteyteen
       - Vahva salaus ja oikeanlainen verkkoturvallisuus vaikeuttaa hyökkäystä

       **TCP SYN flood**
       - Palvelunestohyökkäys, jossa hyödynnetään TCP-yhteyden muodostamista
       - Hyökkääjä lähettää suuren määrän SYN-pyyntöjä
       - Palvelin vastaa SYN-ACK paketeilla, mutta hyökkääjä ei viimeistele yhteyden muodostamista ACK paketilla
       - Palvelimelle jää puoliavoimia yhteyksiä
       - Oikeat käyttäjät eivät välttämättä saa yhteyttä, koska palvelimen resurssit tai yhteysjonot ovat täynnä

 6. WiFi  
       WifiChallenges tehtävissä käyttämäni työkalut:
       ````
       airmon-ng = Käynnistää WLAN-verkkokortin monitorointitilan 
       airodump-ng = Tarkkailee langattomia verkkoja ja liikennettä
       mkd4 = Testaa WLAN-verkkoa ja lähettää erilaisia kehyksiä
       ````
       WLAN:ia voi analysoida tarkkailemalla tukiasemia, kanavia, salausta ja langatonta liikennettä.
       ````
       BSSID = Tukiaseman MAC-osoite
       ESSID = Langattoman verkon nimi
       Channel = Kanava, jolla WLAN toimii
       Hidden SSID = Verkon nimeä ei näy tavallisissa beacon viesteissä
       ````

## a) Analysoi signaali. Etsi verkosta, tuota tai nauhoita esimerkkisignaali.

Tehtävää varten päätin ottaa valmiin esimerkkisignaalin, **wiki.wireshark.org** sivustolta.  
Siirryin sivustolla kohtaan "Sample Captures" ja valitsin **Bluetooth** osiosta "Bluetooth1.cap" tiedoston, koska en ole aikaisemmin tutkinut bluetooth signaaleja wiresharkilla.    

<img width="774" height="265" alt="kuva" src="https://github.com/user-attachments/assets/6e951cba-169c-4664-9eb8-e6e2a22ed284" />  

Kun sain tiedoston ladattua, avasin sen wiresharkissa, **File** -> **Open**.  
Tiedoston avattua, ensimmäisestä paketista selvisi että tallenne on jo yli 20 vuotta vanha, joten voisi olettaa että nykyistä bluetooth liikennettä on huomattavasti hankalampaa tutkia:  

<img width="1053" height="523" alt="Screenshot 2026-12-06 113454" src="https://github.com/user-attachments/assets/696f2cf0-1533-4db2-9af2-78f6e94934a2" />  

Info sarakkeesta näkee myös kiinnostavia tapahtumia, kuten:  
````
Sent Remote Name Request
Remote Name Request Complete
Sent Accept Connection Request
Accepct Connection Request
Rcvd PIN Code Request
Sent PIN Code Request Reply
````
Joita lähdin sitten tutkimaan.  
Paketista 7. Löytyi Bluetooth HCI Event osiosta **BD_ADDR**, eli bluetooth laiteosoite:  

<img width="936" height="15" alt="kuva" src="https://github.com/user-attachments/assets/0ab90b48-f984-4e36-b5fc-2d16c11ea279" />  

<img width="446" height="80" alt="kuva" src="https://github.com/user-attachments/assets/ee1a877a-5593-4979-8976-c2a6e74516fe" />   

BD_ADDR on Murata Manufacturing, joka googlaamalla selvisi olevan japanilainen elektroniikkakomponenttien ja -moduulien valmistaja.  

Paketista 8. Selviää mikä laite on kyseessä ja mitä palveluita se tarjoaa:  

<img width="754" height="21" alt="kuva" src="https://github.com/user-attachments/assets/2868cbc2-4bdc-44e2-8005-1befc330c9ec" />  

<img width="686" height="321" alt="kuva" src="https://github.com/user-attachments/assets/d2e8ba45-0546-44f1-b3a3-2f6f2df36b55" />  

Tämän mukaan kyseinen laite on matkapuhelin, joka tarjoaa:
- Puhelupalveluja
- Äänipalveluja
- Tallennuspalveluja
- Verkkopalveluja

Paketissa 11. client lähettää PIN-koodi pyynnön, mihin host vastaa paketissa 12:  

<img width="807" height="35" alt="kuva" src="https://github.com/user-attachments/assets/28721210-882e-43fa-bdcd-3852fa2b684c" />  

<img width="616" height="158" alt="kuva" src="https://github.com/user-attachments/assets/482eb79c-91cb-49ea-995d-3463469464e3" />  

Tästä selvisi PIN-koodi **1234**.  

Paketissa 21. Hst vastaanottaa linkki avain ilmoituksen josta selvisi avain ja sen tyyppi:  

<img width="803" height="20" alt="kuva" src="https://github.com/user-attachments/assets/1e2046e9-a8e4-4b40-a6fe-fb77939d4c6d" />  
<img width="404" height="97" alt="kuva" src="https://github.com/user-attachments/assets/f788a4a3-9e6d-4ce8-acf7-c44df7b55e61" />  

````
Link Key: ec596f3306bba9e53d7b72de47c1404a
Key Type: Combination Key (0x00)
````

Halusin vielä selvittää että löytyisikö tarkemmin mikä bluetooth laite on kyseessä. Löysin **wireshark.org** sivustolta bluetooth suodatin listan, jonka mukaan lähdin etsimään.  

<img width="880" height="362" alt="kuva" src="https://github.com/user-attachments/assets/f0b61624-b734-4944-b398-6eb5b40cae8e" />  

Kokeilin ekana suodattaa listan ensimmäisellä suodattimella, eli **bluetooth.addr**:  

<img width="1228" height="233" alt="kuva" src="https://github.com/user-attachments/assets/df573bce-3407-4218-93be-013fd9ec4ee7" />  

Ekana yritin listan ensimmäistä pakettia, eli nro 64:  

<img width="913" height="18" alt="kuva" src="https://github.com/user-attachments/assets/4455c6b5-7459-4052-a486-8af14fcb106e" />  
<img width="551" height="162" alt="kuva" src="https://github.com/user-attachments/assets/287a19ba-bb5b-49ba-b93d-ccf7c8190f9d" />  

Sieltä löytyi "Source Device Name", mutta se oli tyhjä.  
Tästä sitten lähdin availemaan listan muita paketteja yksitellen.  
Kaikissa paketeissa oli sama "Source Device Name" tyhjänä, kunnes sitten toiseksi viimeisestä paketista, nro 83. Löytyi laitteen nimi!  
<img width="1191" height="16" alt="kuva" src="https://github.com/user-attachments/assets/63dea27b-3b99-480e-bfd1-eae314e25e30" />  
<img width="537" height="274" alt="kuva" src="https://github.com/user-attachments/assets/19f16d2d-6639-48a4-aa33-18f74fe50e4b" />  

Source Device Name: **NEC 616**  

Googlasin mikä NEC 616 on ja selvisi, että se on vuonna 2004 julkaistu 3G simpukkapuhelin.  

Olisi varmasti löytynyt vielä lisää analysoitavia tietoja, mutta lopetin analyysin tähän kohtaan.  

Tässä kuitenkin selvisi:  
````
Elektroniikkakomponentti ja moduulivalmistaja Murata Manufacturing
Laite NEC 616
PIN-koodi 1234
Link Key
Laitteen tarjoamat palvelut
````

Tosiaan, tallenne on yli 20 vuotta vanha, joten tässä sai selville laitteen, PIN-koodin, avaimen ja laitteen palvelut, ilman että oli itse osallisena yhteydessä.  
Nykyään kun on paremmat suojautumiskeinot kuin 20 vuotta sitten, niin ei varmasti ihan näin helposti saisi näitä tietoja selville.  

### Lähteet

Tehtävänanto - https://terokarvinen.com/verkkoon-tunkeutuminen-ja-tiedustelu/  
Sample Captures, bluetooth - https://wiki.wireshark.org/SampleCaptures#bluetooth  
Display Filter Reference: Bluetooth - https://www.wireshark.org/docs/dfref/b/bluetooth.html  
NEC e616 - https://en.wikipedia.org/wiki/NEC_e616  
Murata Manufacturing - https://en.wikipedia.org/wiki/Murata_Manufacturing  





