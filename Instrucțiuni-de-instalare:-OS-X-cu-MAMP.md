## Introducere

Documentul acesta descrie pașii de instalare a Dexonline pe un sistem OS X, folosind [MAMP](https://www.mamp.info/en/) (Mac, Apache, MySQL, PHP).

Pașii sunt adaptați de pe [wiki-ul Dexonline](http://wiki.dexonline.ro/wiki/Instruc%C8%9Biuni_de_instalare) și au caracter informativ -- dar sper că suficient de detaliați pentru a începe lucrul cu codul și baza de date. Contribuțiile sunt binevenite!

Pașii presupun că repository-ul `dexonline` va fi descărcat în propriul său folder în `~/projects/`, dar pot fi adaptați la orice alt folder pe care îl folosiți pentru dezvoltare în mod uzual.

## Instalare și configurare MAMP

[Descărcați MAMP](https://www.mamp.info/en/downloads/) și instalați-l. 

__Atenție!__ Fiindcă dexonline are nevoie de MySQL 5.6, veți avea nevoie de _MAMP 4_ cel puțin.

Urmează cîțiva pași de configurare:

### Preferințe

În MAMP, sub _Preferences_:

* __Ports:__ vom pune _Apache Port = 80_ și _MySQL Port = 3306_; (există acolo și un buton care face asta).
* __Web Server:__ alegem Apache și stabilim __Document Root__ în `~/projects/`.

### MySQL din linia de comandă

Instalarea MAMP nu aduce comanda `mysql` în terminal, dar [putem rezolva asta ușor](http://www.metaltoad.com/blog/getting-command-line-access-php-and-mysql-running-mamp-osx):

În primul rînd adăugăm un alias în fișierul `~/.bash_profile`: 

```bash
alias mysql=/Applications/MAMP/Library/bin/mysql
```

Apoi, creăm un symlink pentru socketul de MySQL din linia de comandă:

```bash
sudo ln -s /Applications/MAMP/tmp/mysql/mysql.sock /tmp/mysql.sock
```

__Notă:__ MySQL-ul din MAMP vine cu un user default `user=root` și `password=root`, pe care îl vom folosi în pașii următori.

## Instalarea bazei de date Dexonline

O copie a bazei de date Dexonline trăiește la adresa: [https://dexonline.ro/static/download/dex-database.sql.gz](https://dexonline.ro/static/download/dex-database.sql.gz). 

O putem descărca din linia de comandă cu `wget`:

```bash
wget -O /tmp/dex-database.sql.gz https://dexonline.ro/static/download/dex-database.sql.gz
```

Ca să o importăm în MySQL, în primul rînd creăm baza de date `dexonline`:

```bash
mysql -uroot -proot -e "create database dexonline character set utf8"
```

După care, importăm Dexonline în baza de date nou creată:

```bash
gzcat /tmp/dex-database.sql.gz | mysql -uroot -proot dexonline
```

### Instalarea codului Dexonline

```bash
cd ~/projects
git clone https://github.com/dexonline/dexonline 
cd dexonline
```

#### După instalare

În folderul `dexonline`, rulăm comanda:

```bash
tools/setup.sh
```

Această comandă trebuie rulată doar prima oară cînd instalăm codul. Ea va genera un fișier de configurare `Config.php` pe baza modelului `Config.php.sample`.

Două lucruri avem de modificat în `Config.php`:

1. Punem `DATABASE = mysql://user:password@host/DBname`, dacă doriți alte valori decît cele implicite (root@localhost, fără parolă, baza de date dexonline).
2. Modificăm `URL_HOST` și `URL_PREFIX` dacă este cazul. Concatenarea lor trebuie să indice URL-ul la care accesăm instalarea.
3. Verificăm că `DEVELOPMENT_MODE = true` dacă avem nevoie să testăm pagini ale moderatorului (acest flag va modifica pagina de login asftel încît să permită accesul cu orice permisiuni)

#### Migrarea bazei de date

Uneori schema bazei de date trebuie modificată, iar toate modificările asupra schemei sunt capturate în patch-uri în folder-ul `patches`. Aceste patch-uri sunt fie scripturi PHP, fie MySQL. În situația rară în care baza de date descărcată nu mai corespunde cu cea așteptată de cod, e necesar să rulăm:

```bash
export PATH=/Applications/MAMP/Library/bin/:$PATH
php tools/migration.php
```

Acest mic tool va verifica versiunea bazei de date și va aplica patch-urile necesare, în ordine. 

(Prima linie, cea cu `export PATH` este strict specifică MAMP-ului, care nu instalează comanda `mysql` în linia de comandă, lucru care este necesar pentru rularea patch-urilor)

### Accesarea versiunii locale de Dexonline

Dexonline trăiește la adresa [http://localhost/dexonline/www/](http://localhost/dexonline/www/) 

Succes!

