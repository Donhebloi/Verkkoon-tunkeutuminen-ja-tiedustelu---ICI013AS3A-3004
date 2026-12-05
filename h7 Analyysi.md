# h7 Analyysi

## x) Luntti. Tee tiivistelmä, "cheatsheet" kurssin alueesta. "Is it actionable?"

1. Radioliikenne, WebSDR

   **WebSDR**: Vastaanota ja kuuntele eri radiotaajuuksia selaimella.
   **AM/FM/LSB**:n avulla valitaan signaaliin sopivin vastaanottotapa.
   ````
   AM = Amplituudimodulaatio, muutetaan signaalin amplituudia
   FM = Taajuusmodulaatio, muutetaan signaalin taajuutta
   LSB = Lower Sideband eli alempi sivukaista, käytetään radioamatööritoiminnassa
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

       5. ARP, ICMP ja TCP hyökkäyksiä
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

       5. WiFi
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
       
