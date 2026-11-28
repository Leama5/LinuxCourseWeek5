# Viikko 5 – Tekoälychat ja automaattinen julkaisuputki (CI/CD)

## 1. Linkit
* **Chat-sovellus:** [https://193.166.24.21/viikko5/](https://193.166.24.21/viikko5/)
* **GitHub-repositorio:** [https://github.com/Leama5/LinuxCourseWeek5](https://github.com/Leama5/LinuxCourseWeek5)
* **Epäonnistunut CI-työnkulku (ei julkaistu):** [https://github.com/Leama5/LinuxCourseWeek5/actions/runs/46137837809](https://github.com/Leama5/LinuxCourseWeek5/actions/runs/46137837809)

---

## 2. Pyynnön kulku (Request Path)

```text
Selain (HTTPS)
  └──► Nginx (Reverse Proxy, 443 -> 127.0.0.1:8000)
         └──► Gunicorn / Flask-sovellus (127.0.0.1:8000)
                ├──► MariaDB-tietokanta (127.0.0.1:3306) – istunto- ja viestihistoria
                └──► Ollama-palvelin (127.0.0.1:11434) – paikallinen kielimalli
```

1. **Selain** lähettää käyttäjän viestin HTTPS-yhteydellä osoitteeseen `/viikko5/api/chat` ja ylläpitää keskustelua istuntotunnisteella.
2. **Nginx** hoitaa TLS-salauksen ja välittää `/viikko5/`-polun pyynnöt käänteisvälityspalvelimena paikalliselle Gunicorn-sovelluspalvelimelle (`127.0.0.1:8000`).
3. **Flask-sovellus** tallentaa viestin **MariaDB-tietokantaan**, hakee aiemman keskusteluhistorian ja lähettää pyynnön **Ollama-palvelimelle** (`127.0.0.1:11434`).
4. **Ollama** generoi vastauksen paikallisella kielimallilla, minkä jälkeen sovellus tallentaa vastauksen tietokantaan ja palauttaa sen selaimelle.

---

## 3. Julkaisuputki (CI/CD Pipeline)
Projektissa on käytössä GitHub Actions -automaatio:
* **Pull Request (`pull_request`):** Putki luo Python-ympäristön, asentaa riippuvuudet ja ajaa koodin tyylitarkistuksen (`ruff check .`) sekä yksikkötestit (`pytest`).
* **Julkaisu (`push` to `main`):** Ajaa ensin `ruff check .` ja `pytest`. Jos tarkistukset menevät läpi, julkaisuvaihe ottaa SSH-yhteyden palvelimelle, päivittää koodin (`git pull`), asentaa mahdolliset uudet riippuvuudet ja käynnistää sovelluksen systemd-palvelun uudelleen. Jos testi tai linteri epäonnistuu, julkaisuvaihetta ei suoriteta.
* **Julkaisun varmistus (Deployment Verification):** Jokaisen julkaisun jälkeen `/viikko5/health`-päätepisteestä varmistetaan, että sovellus vastaa ja palauttaa tuoreimman Git commit SHA -tunnisteen.

---

## 4. Käyttäjät, oikeudet ja salaisuuksien hallinta
* **Linux-käyttäjät:**
  * Sovelluspalvelua ajetaan rajoitetulla käyttäjällä `chatapp`, jolla ei ole sudo-oikeuksia.
  * Julkaisuputki käyttää omaa deploy-käyttäjää `chatapp `, jolla on rajattu `sudo`-oikeus käynnistää vain sovelluksen systemd-palvelu uudelleen.
* **Tietokantakäyttäjä:** Sovellus yhdistää tietokantaan käyttäjällä `'chatapp'@'localhost'`, jolle on myönnetty vain tarvittavat käyttöoikeudet sovelluksen omaan tietokantaan.

---

## 5. Nginx-konfiguraatio
`/viikko5/` lisättiin olemassa olevaan Nginx-palvelimeen omana configuration tiedostona, joka lisättii server lohkoon includella. Näin muut sivustot ja aiempien viikkojen polut säilyivät täysin muuttumattomina:

---

## 6. Kielimalli ja palvelimen resurssit
* **Valittu kielimalli:** `qwen2.5:0.5b` – Kevyt kielimalli valittiin, jotta se mahtuu vaivatta palvelimen keskusmuistiin ja vastaa nopeasti pelkällä prosessorilla (CPU).
* **Muistin ja levytilan käyttö:** Palvelimella on `7,6 Gi`  RAM-muistia. Mallin ollessa ladattuna muistiin käytössä on `683 Mi` ja vapaana `6,6 Gi` (vahvistettu `free -h` -komennolla). Kielimalli vie levytilaa `397 MB` (`ollama list`).

---

## 7. Tietokannan replikointi (Viikko 4)
* **Vaihtoehto B (Replikoitu):** Chat-tietokanta **replikoidaan** palvelimelle B osana viikolla 4 määritettyä MariaDB-replikointia, mikä takaa keskusteluhistorian varmuuskopioinnin.

---

## 8. Varmistustulokset (Verification Results)
* **Julkinen pääsy ja vastaus:** `/viikko5/` on julkisesti saavutettavissa selaimella, ja paikallinen kielimalli vastaa lähetettyihin viesteihin.
* **Istunnot ja sivun päivitys:** Keskusteluhistoria säilyy näkyvissä sivun uudelleenlatauksen (F5) jälkeen, ja uusi yksityinen selainistunto aloittaa tyhjän keskustelun.
* **Verkkoeristys:** Sovelluspalvelin (portti `8000`) ja Ollama-palvelin (portti `11434`) kuuntelevat vain osoitetta `127.0.0.1`. Ulkoverkosta suoritettu porttitesti (`Test-NetConnection`) vahvisti eston (`TcpTestSucceeded : False`).
* **Automaattinen julkaisu (2 eri committia):**
  1. Julkaisu 1 – Commit SHA: `69a6e4b54a7bcce1610fabc82cc6abb52c3acb1c` (varmistettu osoitteesta `/viikko5/health`)
  2. Julkaisu 2 – Commit SHA: `1f0e96e0be80914878c1ff652ba5ff7f29819fa2 ` (varmistettu osoitteesta `/viikko5/health`)
* **Epäonnistunut testi:** Commit, jossa `ruff check` epäonnistui, pysähtyi CI-vaiheeseen eikä päivittynyt palvelimelle (linkki epäonnistuneeseen ajoon yllä).
* **Uudelleenkäynnistys (`sudo reboot`):** Palvelimen uudelleenkäynnistyksen jälkeen sekä Ollama että sovelluspalvelu käynnistyivät automaattisesti systemd:n kautta ilman manuaalisia toimia.
* **Aiemmat viikot:** Aiempien viikkojen sivut tarkistettu ja toimivat edelleen normaalisti.

---

## 9. Ratkaistu ongelma / Opittu asia
* **Ongelma:** Kehitysvaiheessa koodieditori jätti Windowsissa tiedostojen loppuun ylimääräisiä välilyöntejä ja jätti tyhjän rivin puuttumaan minkä vuoksi GitHub Actionsin `ruff check .` -vaihe hylkäsi muutokset.
* **Ratkaisu ja oppi:** Korjasin tiedostojen rivinvaihdot. Opin käytännössä, miten automaattinen linteri CI-putkessa estää virheellisen koodin pääsyn `main`-haaraan ja tuotantopalvelimelle.

---

## 10. Todisteet palvelimelta (Server Evidence)

### Systemd-palvelun tila ja käyttäjä
```text
$ systemctl status chatapp.service
 chatapp.service - LLM-chat (Flask + Gunicorn)
     Loaded: loaded (/etc/systemd/system/chatapp.service; enabled; preset: enabled)
     Active: active (running) since Sat 2026-11-28 14:36:46 EET; 24min ago
 Invocation: ebeec12d74814177abe7dec926cfd025
   Main PID: 2429 (gunicorn)
      Tasks: 5 (limit: 7955)
     Memory: 70M (peak: 70.2M)
        CPU: 1.152s
     CGroup: /system.slice/chatapp.service
             ├─2429 /opt/chatapp/venv/bin/python3 /opt/chatapp/venv/bin/…
             ├─2437 /opt/chatapp/venv/bin/python3 /opt/chatapp/venv/bin/…
             └─2438 /opt/chatapp/venv/bin/python3 /opt/chatapp/venv/bin/…

$ systemctl show chatapp.service -p User -p Group
User=chatapp
Group=chatapp
```

### Tiedostojen omistajuus ja oikeudet
```text
$ ls -la /etc/chatapp/chatapp.env
-rw-r----- 1 root chatapp 264 Nov 28 12:21 /etc/chatapp/chatapp.env
```

### Tietokantakäyttäjän oikeudet
```sql
SHOW GRANTS FOR 'chatapp'@'localhost';
----------------------------------------+
| Grants for chatapp@localhost                                                                                   |
+----------------------------------------------------------------------------------------------------------------+
| GRANT USAGE ON *.* TO `chatapp`@`localhost` IDENTIFIED BY PASSWORD '*69ECC997071B96CB50EEC908750541C663C0D46F' |
| GRANT SELECT, INSERT, UPDATE, DELETE, CREATE, INDEX, ALTER ON `chatapp`.* TO `chatapp`@`localhost`             |
+-------------------------------------------------------------------------------------------------------
```

### Kielimalli ja muistinkäyttö (malli ladattuna muistiin)
```text
$ ollama list
qwen2.5:0.5b    a8b0c5157701    397 MB    3 hours ago

$ free -h
               total        used        free      shared  buff/cache   available
Mem:           7.6Gi       672Mi       6.5Gi       4.1Mi       618Mi       6.9Gi
Swap:             0B          0B          0B
```

### Verkkoportit (kuuntelu vain localhost-osoitteessa)
```text
\$ sudo ss -ltnp
State    Recv-Q   Send-Q     Local Address:Port      Peer Address:Port   Process
LISTEN   0        4096       127.0.0.53%lo:53             0.0.0.0:*       users:(("systemd-resolve",pid=529,fd=17))
LISTEN   0        4096          127.0.0.54:53             0.0.0.0:*       users:(("systemd-resolve",pid=529,fd=19))
LISTEN   0        2048           127.0.0.1:8000           0.0.0.0:*       users:(("gunicorn",pid=1327,fd=3),("gunicorn",pid=1321,fd=3),("gunicorn",pid=1301,fd=3))
LISTEN   0        80               0.0.0.0:3306           0.0.0.0:*       users:(("mariadbd",pid=1133,fd=32))
LISTEN   0        4096           127.0.0.1:11434          0.0.0.0:*       users:(("ollama",pid=921,fd=4))
LISTEN   0        511              0.0.0.0:80             0.0.0.0:*       users:(("nginx",pid=2298,fd=5),("nginx",pid=2297,fd=5),("nginx",pid=2296,fd=5),("nginx",pid=2295,fd=5),("nginx",pid=1030,fd=5))
LISTEN   0        4096             0.0.0.0:22             0.0.0.0:*       users:(("sshd",pid=958,fd=3),("systemd",pid=1,fd=112))
LISTEN   0        511                 [::]:80                [::]:*       users:(("nginx",pid=2298,fd=6),("nginx",pid=2297,fd=6),("nginx",pid=2296,fd=6),("nginx",pid=2295,fd=6),("nginx",pid=1030,fd=6))
LISTEN   0        4096                [::]:22                [::]:*       users:(("sshd",pid=958,fd=4),("systemd",pid=1,fd=113))
```
