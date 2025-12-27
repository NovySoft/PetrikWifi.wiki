# Csatlakozás Samsung telefonnal

Videó: Hamarosan....

### Csatlakozási opciók ellenőrzése

Nézzük meg az elérhető tanúsítvány oopciókat:<br>
![cert options](images/samsung/cert_opts.png)<br>
Amennyiben van olyan opció, hogy **Trust on first use (TOFU)** akkor könyebb dolgunk van. Amennyiben nincs ilyen opció, akkor ugorjunk a következő szekcióra: [Amennyiben nincs TOFU opció](#amennyiben-nincs-tofu-opció)

### Trust on first use (TOFU) opcióval

Írjuk be a felhasználó nevet és jelszót, amit a regisztráció során megadtunk.<br>
Állítsuk be a tanúsítvány opciót **Trust on first use (TOFU)**-ra.<br>
A többi opció maradhat alapértelmezetten.<br>
Valahogyan így:<br>
![Tofu csatlakozás](images/samsung/tofu_con1.png)<br>
Nyomjuk meg a csatlakozás gombot.<br>

Ekkor megjelenik a tanúsítvány elfogadására vonatkozó ablak:<br>
Ellenőrizzük le, hogy a tanúsítvány ujjlenyomata megegyezik-e a weboldalon találhatóval.<br>
> Server: `petrikwifi.hu` <br>
> Lejárat: `2074-12-12` <br>
> SHA-1 ujjlenyomat: `F1:1F:C9:96:24:7A:A2:4C:8F:30:4E:F2:13:6A:A9:8C:D2:09:BC:07` <br>
> SHA-256 ujjlenyomat: `D5:6B:6A:21:41:38:58:84:6D:ED:C1:4F:DC:C5:38:36:5F:08:1B:FF:CA:61:80:BA:7E:D1:3F:6B:51:46:47:78` <br>
> SHA-512 ujjlenyomat: `2D:B3:B0:2F:3A:C0:AF:5D:77:4A:9D:94:67:C0:15:AB:F2:C4:0E:00:3F:91:2F:17:AF:1F:7B:EF:D4:32:5E:49:9B:1D:41:A0:57:9B:C9:6C:44:34:8F:DB:83:E9:FE:58:2B:75:36:5F:D8:38:DF:B2:B6:AE:7B:17:96:E9:D0:2A` <br>

![Tofu ujjlenyomat](images/samsung/tofu_cert.png)

> ⚠️🚨 **CSAK AKKOR CSATLAKOZZUNK, HA AZ UJJLENYOMAT MEGEGYEZIK!**<br>
> Amennyiben nem egyezik, akkor valaki megpróbálhat minket átverni egy hamis hálózattal!<br>
> Próbáljuk meg egy pár perc múlva újra a csatlakozást, vagy lépjünk kapcsolatba a rendszergazdával!

Készen is vagyunk, csatlakozunk a hálózathoz!<br>

### Amennyiben nincs TOFU opció

Nem kell kétségbe esni, csak le kell tölteni a tanúsítványt a telefonra.<br>
Nyissuk meg a böngészőnkkel a [petrikwifi.hu/cert.html](https://petrikwifi.hu/cert.html) oldalt.<br>
És töltsük le a tanúsítvány a *tanúsítvány letöltése (pem)* gombra kattintva:<br>
> Menetközben megjelenhetnek figyelmeztetések, például "Manually install certificate" vagy "Failed to install certificate", ezeket hagyjuk figyelmen kívül, csak a letöltés a fontos.<br>

![Letöltés](images/samsung/cert_download.png)

Ezek után a beállításokban navigáljunk el a következő helyre:<br>
`Beállítások` -> `Biztonság` -> `További beállítások` -> `Tanúsítványok telepítése tárhelyről/SD kártyáról` -> `Wifi tanúsítvány`<br>
![Wifi tanúsítvány menü](images/samsung/wifi_cert_menu.png)

Válasszuk ki a letöltött tanúsítvány fájlt (általában a Letöltések mappában található).<br>
Adjunk neki egy nevet, például `PetrikWifi - Cert`, majd mentsük el.<br>
![Certificate telepítés](images/samsung/wifi_cert_name.png)

Ezek után csatlakozásnál ki tudjuk választani a tanúsítványt a **Certificate** opció alatt.<br>
Írjuk be a felhasználó nevet és jelszót, amit a regisztráció során megadtunk.<br>
Ha szükséges domain-t is megadni a tanúsítványhoz akkor írjuk be, hogy `petrikwifi.hu`.<br>
Valahogyan így:<br>
![Certificate beállítás](images/samsung/wifi_cert_settings.png)

Készen vagyunk :)<br>

![Sikeres csatlakozás](images/samsung/success.png)

### Ha nem tudunk csatlakozni

1. Biztosan jól írtuk a felhasználó nevet és jelszót? Ha szükséges regisztráljunk újra a [petrikwifi.hu](https://petrikwifi.hu) oldalon. (Nézzük meg a regisztrációs oldalon a felhasználónevet is!)
2. Ellenőrizzük le, hogy `PEAP/MSCHAPv2`-t használunk-e hitelesítési módszerként.<br>
![alt text](images/samsung/auth_method.png)<br>
3. Próbáljuk meg kikapcsolni a randomizált MAC címet és engedélyezzük az eszköz név használatát a hálózaton.<br>
![alt text](images/samsung/no_rando.png)<br>
4. Próbáljuk meg egy másik eszközzel is a csatlakozást, hogy kiderüljön, hogy a probléma az eszközünkkel van-e.
5. Ha semmi sem segít, keressük fel a rendszergazdát további segítségért!