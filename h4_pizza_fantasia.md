    X) Lue ja tiivistä.
    - Karvinen 2023: https://westminsterresearch.westminster.ac.uk/download/4cc417566aa9af60fe3826d690719e390abdb7a3c8672f3d51b1eb4ca75e7624/1427236/karvinen-2023-configuration-management-of-distributed-systems.pdf
 Size and Complexity of Some DSLs

    -DSL eli Domain Specific Language voi olla erittäin monimutkaista ymmärrettävää sekä kasvaa laajaksi.
    - Tutkimuksen kohteena DSL Salt, Testattu Saltin 2017.7.4 versiossa Nitrogen. Arvioidaan kielen kokoa laskemalla tilastoja sen käyttöohjeesta.
    - Salt tuottaa ehtolauseet ja silmukat Jinja2 pohjilla jtoka generoivat YAML-koodia ja se muunnetaa Python rakenteiksi.
    - Verrattiin Puppetin 113 funktiota, joka oli paljon vähemmän kuin Saltissa. 
    - Kielet vaatii paljon opettelua, ja niiden monimutkaisuus on työkalun lisäksi oma haaste.

    
    Use of DSL Functions in Case Configuration

    - Johtavien konfiguraationhallintatyökalujen kielissä on paljon funktioita ja monimutkaisia sääntöjä. Voisi olettaa että resurssiabstraktion rakentaminen ( = monimutkaisen järjestelmäresurssin piilottaminen yksinkertaisen rajapinnan alle) olisi iso urakka
    - Tero tutki kahta julkista Puppet-konfiguraatiota ja USA'n hallinnon konfiguraatiopohjaa sekä Mozillan julkaisutekniikan Puppet manifesteja.
    - Komennot laskettiin etsimällä vasen aaltosulje, poistamalla kaksoiskappaleet Linuxin komentorivityökaluillla ja laskemalla prosenttiosuus pythonilla.
    - Keskeisenä havaintona daemonit asetetaan package-file-service kaavalla ja asiakasohjelmat package-file parilla. 
    -  DSL kehityksen haasteina on if ja erikoistapaus case. Puppetin class tarkoittaa jotain muuta kun tavallisissa ohjelmointikielissä ja anchor on taas tapa hallita resurssien riippuvuuksia
    - Työkaluissa on paljon funktioita. Kuitenkin pieni joukko niistä kattaa suurimman osan oikean tuotantokonfiguraation (sovelluksen tai palvelimen asetukset joita käytetään varsinaisessa live-ympäristössä) käyttötapauksista.

    Dependencies Between Main Functions 

    - Daemonit tehdään aikasemmin mainitulla kolmikolla, ja sovellukset parilla. Käyttäjiä ja ryhmiä tarvitaan teknisistä syistä vaikka ihmiskäyttäjiä hallittaisiin muualla.
    - Järjestelmän pitää muuttaa asioita vain jos tila ei ole jo oikea eli idempotenssi. Sen voi toteuttaa pelkillä ehtolauseilla.
    - Useimmat funktiot ajavat kohdekoneella oikean komennon. Paketin nimen valinta jää nykyisissä työkaluissa yhä ylläpitäjille, yleensä if tai case rakenteella.
    - Linuxissa lähes kaikki asetukset ovat tekstitiedostoja, ja tiedostolla on monta ominaisuutta (esim sisältö oikeudet ja omistaja) siksi file kannattaa toteuttaa itse
    - Paketinhallinnan ja palveluiden pitää kulkea yhden hallintatavan kautta
    - Vain exec, file, directory ja symlink vaikuttaa suoraan kohdejärjestelmään. 
    - Pieni joukko perusfunktioita riittää suurimpaan osaan peruskonfiguraatioissa sillä työnkulku on yleensä se että ensin tehdään käsin, ja sitten automatisoidaan.

    h4 A) Postgresql 

    - Tarvittavat asennukset sudo apt-get update ja sudo apt-get -y install postgresql
    - En hetkeen huomannut että ohjelma ei ollutkaan asentunut joten kokeilin ladata sen uudestaan, se toimi
    - Loin tietokantakäyttäjän ja kannan tunnuksilla sudo -u postgres createdb kaapo ja sudo -u postgres createuser kaapo.
    - Näissä oli mennyt kirjaimet sekaisin joten nämä eivät aluksi toimineet, joten jouduin luomaan ne uudestaan minkä jälkeen toimi.
    - Avasin yhteyden komennolla psql, kehote vaihtui muotoon kaapo=> joten tiesin että yhteys toimii.
    - Loin taulun komennolla CREATE TABLE, lisäsin siihen serial primary key, jolloin tietokanta numeroi rivit itse. Tarkistin taulun rakenteen komennoilla \d ja \d students
    -<img width="688" height="668" alt="Screenshot 2026-11-19 at 16 09 06" src="https://github.com/user-attachments/assets/f0c620f5-0064-487f-bd9f-b88a35364326" />
    - Lisäsin rivejä komennolla insert INSERT INTO students(name) VALUES ('ALEKSI'); , INSERT INTO students(name) VALUES ('Maija');
    - Hain rivit komennolla SELECT * FROM students, rajas komentoa WHERE ehdolla, esim 'Ma%' löysi kaikki MA alkuiset nimet.
    -<img width="688" height="184" alt="Screenshot 2026-11-19 at 16 13 10" src="https://github.com/user-attachments/assets/1f0e7738-6233-4307-9fbd-2abcab380125" />
    - Yllä näkyy myös ALEKSI, sillä olin katsonut aiemmin kaikki, en pelkästään MA alkuisia, se tuli tuon jälkeen.
    - Viimeiseksi poistin rivin komennolla DELETE FROM students WHERE name='ALEKSI KAAPO';
    -<img width="688" height="105" alt="Screenshot 2026-11-19 at 16 23 15" src="https://github.com/user-attachments/assets/9be631c0-309d-4f25-a23c-5683307b6c5f" />
    - Tässä lopputulos kun poistin ALEKSIN
    - <img width="688" height="347" alt="Screenshot 2026-11-19 at 16 12 37" src="https://github.com/user-attachments/assets/43c9e25f-918d-4b7a-8510-425d58b8ff36" />

    H4 B) Automatisoi postgresql

    - ensiksi tarvittava päivitys sudo apt-get update
    - Seuraavaksi loin hakemiston mkdir -p roles/postgresql/tasks
    - Sen jälkeen microlla roles/postgresql/tasks/main.yml
    -<img width="704" height="304" alt="Screenshot 2026-11-22 at 14 43 35" src="https://github.com/user-attachments/assets/8df68fb3-ddda-4e65-898f-c1c042798274" />
    - Terminologiaa kuvan sisällöstä - apt = asentaa postgresql paketin, python3-psycog2 = Python kirjasto jonka Ansiblen postgresql moduulit tarvitsee, acl = Tarvitaan jotta ansible toimii toisena käyttäjänä (postgres)
    -  Terminologia jatkoa - postgresql_db = tekee saman kuin createuser eli luo tietokantakäyttäjän vain jos sitä ei ole, become_user: postgres= vastaa komennon sudo -u postgres osaa. Tietokannan ja käyttäjän nimi on sama kuin Linux-tunnuksesi joten tunnistautuminen onnistuu ilman salasanaa.
    - Seuraavaksi lisäsin site.ymliin roolin postgresql
    - <img width="470" height="147" alt="Screenshot 2026-11-22 at 14 50 41" src="https://github.com/user-attachments/assets/7fcd904f-c5d0-40e9-a00d-c846bb501f50" />
    - roolit joissa # merkki tarkoittaa että ne ovat poissa
    - Sitten ajoin ansible playbookin
    -<img width="867" height="187" alt="Screenshot 2026-11-22 at 14 55 21" src="https://github.com/user-attachments/assets/81b64e7b-d744-43cd-b1e3-436323ea388d" />
    - Ajo onnistui. Vain apt näytti changed koska olin asentanut aiemmin postgresql'n manuaalisesti. Kun ajoin uudestaan kaikki oli ok
    - Viimeisenä testasin komennolla psql -c 'SELECT 1;' joka tulosti luvun 1 ilman salasanaa, joten yhteys toimi
    -<img width="867" height="167" alt="Screenshot 2026-11-22 at 15 17 11" src="https://github.com/user-attachments/assets/a39f9cb0-2d50-49bd-9749-eeb4016c20df" />


    H4 C) Paikka remonttiin

    - Rikkomisen kohteena oli edellisen tehtävän Nginx. Valitsin tämän koska siinä on paketti, asetustietosto, linkki, palvelu sekä handler, ja kun se korjaantuu, tulee näkymään että kaikki palasivat.
    - teemaksi päätin asetusten kaatamisen
    - Testasin aluksi http://localhost'illa että sivu toimii kuin pitää
    - Katsoin myös ls -l /etc/nginx/sites-enabled että listassa on linkki publicsite
    - Rikkomisen aika. Käytin komentoa sudo rm /etc/nginx/sites-enabled/publicsite -> sudo systemctl restart nginx -> curl http:// localhost
    - <img width="888" height="110" alt="Screenshot 2026-11-22 at 15 27 23" src="https://github.com/user-attachments/assets/cef69095-a991-4a74-b0e0-7606ccf9f215" />
    - rm poisti vain linkin eikä alkuperäistä asetustiedostoa sites-available kansiosta. Koska oletussivun linkki on poistettu, mikään sivusto ei enään kuuntele porttia 80
    - Sitten korjauksen aika. Käytin komentoa ansible-playbook site.yml ja curlasin localhostin
    -<img width="888" height="663" alt="Screenshot 2026-11-22 at 15 33 27" src="https://github.com/user-attachments/assets/e194b945-3205-48e0-8668-8fe2a8a8274e" />
    - Kun ajoin playbookin uudelleen, tuli changed 0

    H4 D) Osoita että tilasi on idempotentti
    - Käytin kuvissa aikaisemman tehtävän kuvakaappauksia materiaalina
    - Ensimmäisellä ajolla kun jotain puuttui tai oli rikki, Ansible näytti changed, elikkä Ansible korjasi tämän tilan
    - <img width="888" height="240" alt="Screenshot 2026-11-22 at 15 40 08" src="https://github.com/user-attachments/assets/b52a96fa-aa5d-41c2-899f-2db9837a8b35" />
    - Toisella ajolla pitää lukea changed 0, silloin kone oli oikeassa tilassa joten ansible ei tehnyt tässä mitään.
    - <img width="472" height="315" alt="Screenshot 2026-11-22 at 15 42 17" src="https://github.com/user-attachments/assets/b4509318-1d54-450b-b0ca-e9c55d022763" />
    -  <img width="892" height="41" alt="Screenshot 2026-11-22 at 15 58 13" src="https://github.com/user-attachments/assets/ab81cfd1-51dc-415e-89fc-23d675ad6afd" />
    - Changed 0 on idempotentin todiste.
    -  Yhteenveto = Jokainen Ansible tehtävä tarkistaa ensin nykyisen tilan eli onko paketti asennettu, onko tiedoston sisältö sama, ja onko linkki olemassa. Se toimii vain jos tila poikkeaa halutusta.
    Siksi roolin voi ajaa turvallisesti uudestaan, eikä se asenna esimerkiksi paketteja tai käynnistä palvelua turhaan.

    Lähteet -

    Karvinen 2023: Configuration Management of Distributed Systems over Unreliable and Hostile Networks, luettavissa: https://westminsterresearch.westminster.ac.uk/item/w7vvz/configuration-management-of-distributed-systems-over-unreliable-and-hostile-networks. Luettu 20.11.2026
    Claude prompt - mitkä asetukset laitan microtiedoston roles/postgresql/tasks/main.yml sisään?
    Prasad, D. 22.11.2026. Ansible Idempotency Explained: Write Safe Repeatable Playbooks. Luettavissa: https://www.golinuxcloud.com/ansible-idempotency/. Luettu 22.11.2026
    Ansible. s.a. Handlers: running operations on change. Luettavissa: https://docs.ansible.com/projects/ansible/3/user_guide/playbooks_handlers.html. Luettu 22.11.2026
    Karvinen, T. PostgreSQL Install and One Table Database – SQL CRUD tutorial for Ubuntu. 5.5.2016. Luettavissa: https://terokarvinen.com/2016/postgresql-install-and-one-table-database-sql-crud-tutorial-for-ubuntu/index.html. Luettu 19.11.2026
    








    



    
