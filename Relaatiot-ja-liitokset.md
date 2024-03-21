# Relaatiot
Termillä relaatio tarkoitetaan kaikkea tietokannan sisäistä rakennetta. Useimmin relaatiotermiä kuitenkin käytetään silloin kun puhutaan, miten kaksi taulua kytketään toisiinsa perus-viite-avainparin avulla. Pyrkimyksenä on estää virheellien tiedon tallentaminen tietokantaan. Perus-viite-avainparin avulla voidaan myös rajoittaa tietojen päivittämistä ja poistamista tietokannasta. 

Taulujen välisiä relaatioita on esim. seuraavat:

* Yksi-yhteen -> turha, taulut voidaan yhdistää yhdeksi tauluksi
* Yksi-moneen -> tavoite
* Monta-moneen -> puretaan välittävän käsitteen (taulun) avulla kahdeksi yksi-moneen-relaatioksi


![chrome_vlMVSQ8Kd8](https://github.com/JoonaJurmu/SQLServerAsennus/assets/156064173/b61378fd-4359-4c74-adaa-4a7b904d7abe)

Ylläolevassa kuvassa on yksi-moneen-relaatio Työntekijä-taulun ja Liittymä-taulun välillä. Pallo tarkoittaa nollaa, pystyviiva yhtä ja haarukka montaa. Relaation tyyppi luetaan "yhdellä työntekijällä on nolla, yksi tai monta liittymää". Kuvassa on standardoitu esitystapa. Useimmat tietokannan hallintajärjestelmät esittävät tämän eri tavalla, esim. SQL Server näyttää relaation muodossa:

![chrome_3EgaDWWmQt](https://github.com/JoonaJurmu/SQLServerAsennus/assets/156064173/76156018-562a-4d22-bd14-cbe38478eed2)

Avain kuvaa yhtä ja äärettömän merkki monta.

## Yksi-yhteen relaatio
Seuraavassa esimerkissä yhdellä työntekijällä on yksi työnimike. Relaatio on sallittu, mutta turha, sillä taulut voidaan yhdistää.

![javaw_Puocmvc57N](https://github.com/JoonaJurmu/SQLServerAsennus/assets/156064173/9804e8d1-326b-4686-aea1-988271fb90dc)

Yhdistämisen jälkeen tilanne on tämä:

![javaw_12KuVAE91A](https://github.com/JoonaJurmu/SQLServerAsennus/assets/156064173/a68c3088-2e53-4066-92b2-b0e0052d4d80)

## Monta-moneen-relaatio
Monta-moneen relaatiot ovat mahdollisia ja jopa sallittuja monissa SQL-toteutuksissa. Hyvä tapa on kuitenkin hankkiutua niistä eroon purkamalla relaatio kahdeksi yksi-moneen relaatioksi. Esimerkissä työntekijällä voi olla monta puhelinta, mutta yhtä puhelinta ei voi käyttää useampi henkilö:

![javaw_mk2Yrwsqby](https://github.com/JoonaJurmu/SQLServerAsennus/assets/156064173/2f8c99e9-803b-4796-bd90-97cb8831ad71)

Kuvassa on määritelty monta-moneen liitos. Todellisuudessa samaa puhelinnumeroa ei voi kirjoittaa `liittymä`-tauluun toistamiseen, koska se on oltava taulun perusavaintietona ainutkertainen. Yhtenä ratkaisuna voisi tehdä siten, että perusavain muodostuisi puhelinnumerosta ja työntekijäID:sta. Yleisin ratkaisu on kuitenkin tehdä uusi taulu `puhelimen käyttäjä`, joka käyttää viiteavaimina sekä `Puhelinnumero`a että `TyöntekijäID`:tä.