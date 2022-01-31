# Julkiset ja yksityiset osoitteet

Julkinen (public) IP-osoite ostetaan operaattorilta. Yksityisiä (private) IP-osoitteita saa käyttää kuka tahansa.
Sama osoite voi olla useammalla käyttäjällä samanaikaisesti. Siksi näitä osoitteita ei voi
käyttää internet-liikenteessä.

## Yksityiset eli inranet-osoitteet

| Luokka | osoitemäärä / verkko | Alue | Maski |
| --- | --- | --- | --- |
A | n. 16 milj. | 10.0.0.0 - 10.255.255.255 | 255.0.0.0 (/8)
B | n. 65 000 | 172.16.0.0 - 172.31.255.255 | 255.255.0.0 (/16)
C | n. 250 | 192.168.0.0 - 192.168.255.255 | 255.255.255.0 (/24)


Intranet-osoitteesta tulevaa tai niihin menevää liikennettä ei saa välittää internetissä.
Operaattorien runkoreitittimien on hylättävä kaikki paketit, joissa on lähettäjänä tai vastaanottajana
jokin esim. Intranet-osoite

## Osoitteenkääntöpalvelu
Intranet-Osoitteita käytetään organisaatioiden sisäisissä verkoissa. Kun liikenne menee internettiin
yksityinen osoite vaihdetaan julkiseksi osoitteeksi Network Address Translation -Palvelussa (NAT)

https://github.com/jukkaprami/TADokumentaatio/blob/main/NAT%20VERKKO.png

| Alkuperäinen lähettäjä | Alkuperäinen lähetysraportti | Alkuperäinen vastaanottaja | Alkuperäinen v:ottoportti | Muunnettu lähettäjä | Muunnettu lähettäjän portti |
| --- | --- | --- | --- | --- | --- | 
192.168.196.100 | 5237 | 123.77.1.10 | 80 | 86.88.124.2 | 9000
192.168.196.105 | 4201 | 123.77.1.10 | 80 | 86.88.124.2 | 9001







