x Lue ja tiivistä
https://git-scm.com/book/en/v2/Getting-Started-What-is-Git%3F 

- Git ei tallenna dataa muutoslistana, vaan ajattelee sitä sarjana. Jos tiedosto ei ole muuttunut, Git ei tallenna sitä uudestaan, vaan tekee linkin.
- Tiedosto voi olla kolmessa tilassa: modified, staged ja committed. Committed tarkoittaa että data on turvallisesti tallessa
- Lähes kaikki toimii paikallisesti joten Git on todella nopea eikä verkkoyhteyttä tarvita

- git add --all

- valitsee kaikki muutokset seuraavaan tallennukseen. Ennen tallennusta tiedostot täytyy 'stagettaa'
- Komento ei vielä tallenna mitään historiaan

  -&&

  - Komentorivin operaattori, seuraava ajetaan vain jos edellinen onnistui. Jos add epäonnistuu, commit ei ala.
 
  - git commit
 
  - tallentaa kaikki git add:lla valitut muutokset pysyväksi tilannekuvaksi ja siirtää nykyisen haaran osoittimen siihen.
  - Ilman -m valitsinta git avaa tekstieditorin johon kirjoitettaisiin kommit viesti. (Git)

- ;

- erottaa komennot niin että seuraava ajetaan edellisen tuloksesta riippumatta

- git pull

- hakee muutokset etäpalvelimelta ja yhdistää ne omaan työhön. Voi esim työskennellä parin kanssa samassa projektista ja nähdä toisen tekevät muutokset

-git push

- Lähettää viimeisimmät muutokset etäpalvelimelle, jotta muut voivat ottaa ne omille koneilleen (GeekGeek)


A) Tee uusi repositio, lisää lisenssit ja nimessä sekä nimessä tulee olla sunshine
- Klikkasin + nimesin repoksi sunsihe
- Descriptioniin kirjoitin Sunshine for server management course
- Klikkasin repon julkiseksi ja painoin General Public Licensen.
- <img width="686" height="679" alt="Screenshot 2026-12-07 at 16 27 29" src="https://github.com/user-attachments/assets/223c74d0-81b4-4e06-8759-a99ac61cf26f" />



B) Dolly.

- Menin repositioon, klikkasin vihreää code nappia, klikkasin SSH ja copy link
- Debianissa ekaksi sudo apt update
- Toiseksi komento git clone (tällä komennolla kloonataan repositio) ja aiemmin kopioitu linkki
- <img width="829" height="451" alt="Screenshot 2026-12-07 at 16 33 35" src="https://github.com/user-attachments/assets/7e919299-b3db-421b-8430-4b3cd579a567" />
<img width="686" height="679" alt="Screenshot 2026-12-07 at 16 27 29" src="https://github.com/user-attachments/assets/85965cf7-2285-4f35-9f90-a95f18a26df0" />

- Kun kloonattu, komennolla cd ~/sunshine pääsee sisälle
- komennolla ls näin että sunshinen sisällä näkyy readme.md ja license
- sitten loin tekstitiedoston muutos.txt ja kirjoitin sen sisälle
- Tämän jälkeen git add . komento. Tällä valitaan mitkä muutokset otetaan mukaan
- sitten git commit -m ja kirjoitin sen taakse change. Tällä tallennetaan valitut muutokset pysyvästi historiaan
- viimeiseksi git push jolla muutokset työnnetään githubiin.
- <img width="730" height="618" alt="Screenshot 2026-12-07 at 16 37 22" src="https://github.com/user-attachments/assets/7de2640a-5b71-487a-b50e-c53220022466" />
-<img width="413" height="212" alt="Screenshot 2026-12-07 at 17 22 00" src="https://github.com/user-attachments/assets/cc1f1872-f140-4733-95b0-611f415d7ab3" />




C) Doh! Tee tyhmä muutos

-Tein microlla tiedoston turha.txt
- Katsoin että tiedoston luonti onnistui ja sen jälkeen käytin komentoa git reset --hard
- <img width="482" height="93" alt="Screenshot 2026-12-07 at 16 48 46" src="https://github.com/user-attachments/assets/78be0337-d937-4a72-93ad-616d52385fcd" />
-resetin jälkeen
-<img width="469" height="45" alt="Screenshot 2026-12-07 at 16 48 20" src="https://github.com/user-attachments/assets/cfffa36d-13a3-4175-85b1-0678a4012f75" />
- komento palauttaa repon työkansion ja staging alueen viimeisimpään tilaan. Kaikki sen jälkeiset muutokset häviävät.



D) Tukki.

- Piti katsoa minkälaisia muutoksia on tehty. Komennolla git status näkee hyvin gitin statuksen.
- <img width="649" height="470" alt="Screenshot 2026-12-07 at 16 52 03" src="https://github.com/user-attachments/assets/e8a5224b-6fa8-48ae-bd9c-6dc3604518fd" />
-Loki kertoo repon historian. Uusin committi on ylhäällä ja vanhin alhaalla
- Initial commit on githubin automaattisesti tekemä, koska valitsin readmen ja lisenssin repon luonnissa.
- Ylin muutos tehty omalla koneelle ja puskettu githubiin komennolla git push
- Author tulee asetuksista jossa on minun tiedot.
- Head -> main osoittaa missä kohtaa historiaa olet.



E) Gitanbile

- Tallensin alkutilan git add . ja git commit m ansible versionhallintaan
- tein muutoksen roolit paketit tiedostoon johon lisäsin tmuxin
- Ajoin muutoksen ansiblella komennolla ansible-playbook site.yml
- Tuli changed 1, ajoin uudestaan ja mitään ei muuttunut.
- Viimeiseksi tarkistin komennolla git log --oneline muutokset. Komento näyttää kaksi committia.
- Ansible kansion versionhallinnassa näkee mitä konfiguraatioille on tehty ja milloin.
- <img width="657" height="527" alt="Screenshot 2026-12-07 at 17 00 32" src="https://github.com/user-attachments/assets/5e6599a5-3d22-4895-b244-0abbc19162b3" />
- <img width="753" height="733" alt="Screenshot 2026-12-07 at 17 06 07" src="https://github.com/user-attachments/assets/c2bec590-683d-444d-a125-34d6e8b0174b" />



Lähteet:
- Karvinen, T. Palvelinten hallinta -kurssin tehtävänanto. Luettavissa: https://terokarvinen.com/palvelinten-hallinta/https://terokarvinen.com/palvelinten-hallinta/. Luettu 7.12.2026
- Git-dokumentaatio. s.a Luettavissa. https://git-scm.com/docs. Luettu 7.12.2026
- Git teemainen oppitunti Karvisen järjestämänä.
- Git. s.a. luettavissa: https://git-scm.com/book/ms/v2/Appendix-C:-Git-Commands-Basic-Snapshotting. Luettu 7.12.2026
- GeekGeek. s.a. luettavissa: (https://www.geeksforgeeks.org/git/what-is-git-push/)- . Luettu 7.12.2026

