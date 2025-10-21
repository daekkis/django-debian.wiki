# Hallinnan mahdollistaminen
Jotta pääkäyttäjät pääsevät hallitsemaan PostgreSQL-palvelinta verkkoyhteyden kautta ilman SSH-tunnelointia, on aktivoitava verkkokortti kuuntelemaan TCP-porttia `5432` ja sallittava yhteydet VMWare NAT -verkon IP-osoitteista. Tämä edellyttää muutoksia `postgresql.conf` ja `pg_hba.conf` tiedostoihin. Ne löytyvät `/etc/postgresql/17/main`-hakemistosta. Muokkaaminen vaatii pääkäyttöoikeudet.

## postgresql.conf
Tiedostoon lisätään rivi `listen_addresses` otsikon Connections and authentication alle:

```shell 
#------------------------------------------------------------------------------
# CONNECTIONS AND AUTHENTICATION
#------------------------------------------------------------------------------

# - Connection Settings -

listen_addresses = '*'          # what IP address(es) to listen on;
                                        # comma-separated list of addresses;
                                        # defaults to 'localhost'; use '*' for all
                                        # (change requires restart)
port = 5432                             # (change requires restart)
max_connections = 100                   # (change requires restart)
#reserved_connections = 0               # (change requires restart)
```

## pg_hba.conf
Tiedostoon lisätään seuraavat rivit sallimaan tietokantojen käyttö ja replikointi oman lähiverkon `192.168.196.0/24` osoitteista:

```shell
# Database administrative login by Unix domain socket
local   all             postgres                                peer

# TYPE  DATABASE        USER            ADDRESS                 METHOD

# "local" is for Unix domain socket connections only
local   all             all                                     peer
# IPv4 local connections:
host    all             all             127.0.0.1/32            scram-sha-256
# IPv4 intranet
host    all             all             192.168.196.0/24        scram-sha-256
# IPv6 local connections:
host    all             all             ::1/128                 scram-sha-256
# Allow replication connections from localhost, by a user with the
# replication privilege.
local   replication     all                                     peer
host    replication     all             127.0.0.1/32            scram-sha-256
host    replication     all             192.168.196.0/24        scram-sha-256
host    replication     all             ::1/128                 scram-sha-256
```

## pgAdmin 4
Hallintaa varten asennetaan **pgAdmin 4** Windows-virtuaalikoneeseen. Ohjelma ladataan [pgadmin.org:n sivuilta] (https://www.pgadmin.org/download/pgadmin-4-windows/). Jos asennuksen jälkeen yhteyden muodostus postgres-tunnuksella ei onnistu, muutetaan tilapäisesti `pg_hba.conf`-tiedostosta oman lähiverkon salausmetodiksi `trust` ja varmistetaan, että pääkäyttötunnukselle on määritelty salasana. Tämän jälkeen testataan yhteyden muodostus. Jos se toimii, voidaan palauttaa salaus alkuperäiseksi tai käyttää Windows-pohjaisen palvelimen `md5`-asetusta.

## DBeaver
Tietokantojen käsittelyä ja datan syöttämistä varten asennetaan **DBeaver Community edition**, [dbeaver.io:n sivuilta](https://dbeaver.io/download/). Ohjelman versiossa 25.2 on virhe postgeSQL:n JDBC-ajurin latauslinkissä. Tästä syystä ajuri pitää ladata erikseen [postgresql.org:n ajurisivulta](https://jdbc.postgresql.org/download/).

<img width="891" height="584" alt="image" src="https://github.com/user-attachments/assets/78368029-dbed-4597-b6cb-7e570ba3a474" />

1. Siirry ajurin asetuksiin
2. Valitse Library-välilehti
3. Poista alkuperäiset linkit, mutta jätä lisenssitiedosto
4. Lisää ladattu ajuri (se kannattaa kopioida omaan hakemistoon, esim. C:\JDBC Tallenna asetukset ja testaa yhteyden toiminta.

##  SQL Power Architect
Tietokantojen taulujen suunnitteluun ja luontiskriptien tekemiseen voi käyttää SQL Power Architect -sovellusta. Sen voi ladata [Best of BI:n sivustota](https://bestofbi.com/architect-download/). Seuraavassa kuvassa on sovelluksen avulla suunniteltu laiterekisteri.

<img width="894" height="611" alt="image" src="https://github.com/user-attachments/assets/cfa41729-94a9-4381-970c-32e5f6a6c0f2" />

## Tietokantaraportointi
Tietokantoihin tallennetusta tidosta saadaan muodostettua erilaisia raportteja kyselyiden (query) avulla. Toistuvaan raportointiin tarvittavat kyselyta tallennetaan näkyminä (view) tietokantaan. Aikaisemmin käytettiin erilaisia raporttigeneraattoreita paperitulosteiden luomiseen. Nykyisin tehdään yleensä tiedonsiirto johonkin laskentatyökaluun, kuten Exceliin.