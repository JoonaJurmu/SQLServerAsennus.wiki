# Asennus
**SQL Server Express** asennus tehdään lataamalla asennusmediat osoitteesta https://www.microsoft.com/en-us/sql-server/sql-server-downloads ja valitsemalla vaihtoehdoksi SQL Server Express kohdasta specialized editions.

Asennushakemisto: `C:\Program Files\Microsoft SQL Server\`.

Asennuskerran (instance) nimi: `SQLExpress`, ID `SQLEXPRESS`.

Tietokantapalvelimen komponentit käyttävät oletuspalvelutilejä (service account).

Aakkostusasetus on `Finnish_Swedish_CI_AS`.

SQL Server Administrator tunnus `sa` aktivoitu, salasana `Q2werty`.

| Hakemisto | Polku |
| --- | --- |
Data | `C:\Program Files\Microsoft SQL Server\MSSQL16.SQLEXPRESS\MSSQL\Data`
Transaktioloki | `C:\Program Files\Microsoft SQL Server\MSSQL16.SQLEXPRESS\MSSQL\Data`
Varmuuskopiot | `C:\Program Files\Microsoft SQL Server\MSSQL16.SQLEXPRESS\MSSQL\Backup`

Asennuksen jälkeen tehdään palomuurisääntö, joka sallii liikenteen TCP-porttiin 1433 kaikista verkoista (toimialue, yksityiset ja julkiset verkot)