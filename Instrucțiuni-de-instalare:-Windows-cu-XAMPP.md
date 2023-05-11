# Introducere
__Documentul este adaptat pentru utilizatori de windows ce folosesc xampp (APACHE, MYSQL, PHP) 
pentru a descărca DEXONLINE.__

**Acesta este un tutorial neoficial pentru Sistemul de operare Windows folosind programul XAMPP**

Presupun ca aveti un sistem ce ruleazaa Windows de preferat de la 7 in sus si 
repository-ul `dexonline` intr-un folder numit project sau alt nume atat timp cat functioneaza pasii de la acest document,
Bineinteles rabdarea si timp (graba strica treaba).
## Instalare si configurare XAMPP
[Descărcați XAMPP](https://www.apachefriends.org/download.html) si instalati-l daca deja il aveti instalat puteti omite acest pas.

[Fiindca vom clona proiectul ne va trebui si programul git](https://git-scm.com/download/win) si instalati-l daca e deja instalat e bine :D

**Atenție! Fiindcă dexonline are nevoie de MySQL 5.6 este recomandat sa instalati Versiunea cea mai recenta de la xampp.**


### Preferinte:
XAMPP vine cu porturile default cele obisnuite adica Portul 80 pentru HTTP/WEB si 3306 pentru MYSQL.

Bine inteles aveti la optiunea config posibilitatea sa modificati porturile dupa bunul plac.


iar inainte sa continuam nu uitati sa porniti APACHE Si MYSQL din Programul XAMPP si nu uiati ca mysql vine configurat cu username-ul: root si fara parola iar host: localhost sau 127.0.0.1

![image](https://github.com/dexonline/dexonline/assets/69433258/fac68ad0-c531-45de-ba4c-b49d7e535fa2)


## MYSQL in CMD(Terminalul Windows)

XAMPP Bineinteles nu configureaza automat pentru a folosi MYSQL Din Terminal Direct si avem doua metode

## 1. MYSQL in PATH
In aceasta Metoda vom seta ca mysql sa fie in path-ul windows iar atunci cand vom vrea sa folosim mysql din CMD nu va trebui sa accesam din folderul MYSQL
Voi lasa pasii prin imagini

![image](https://github.com/dexonline/dexonline/assets/69433258/891597b0-3ca4-4f2e-9689-f798ed581038)

![image](https://github.com/dexonline/dexonline/assets/69433258/c2759d7e-a51b-47e5-9c1c-c976c198c210)

![image](https://github.com/dexonline/dexonline/assets/69433258/f5bd1cf8-3c19-49df-9007-c1953be21584)

![image](https://github.com/dexonline/dexonline/assets/69433258/a07046ae-ce3c-4d27-bad0-f1ba3505c080)

![image](https://github.com/dexonline/dexonline/assets/69433258/bcb707de-2ed9-441d-9bde-590bc6b2fc51)

Directory-ul pentru MYSQL este **C:\xampp\mysql\bin**


Iar acum testati CMD acum mysql ar trebui sa functioneze!

![image](https://github.com/dexonline/dexonline/assets/69433258/e9e2e7fd-a65c-440a-8353-8a4942f3841c)

Daca ati reusit sa configurati folosind metoda 1 , puteti sa treceti la urmatorul

Daca nu treceti la Metoda a doua.

## 2. MYSQL Direct din Folder

Daca prima metoda nu a mers puteti incerca ca si o solutie **temporara** sa rulati mysql din folderul sau

Accesati Folderul **C:\xampp\mysql\bin** si scrieti cmd in bara.

![image](https://github.com/dexonline/dexonline/assets/69433258/8b282a54-1dff-487f-98b9-4dfd037e6efd)

![image](https://github.com/dexonline/dexonline/assets/69433258/ee4219a3-7eda-4949-94dd-28166d8570a9)


![image](https://github.com/dexonline/dexonline/assets/69433258/d1e57986-203e-4ede-9fc6-3818e9c48eca)

Iar acum ar trebui sa va mearga!

## Instalarea bazei de date Dexonline

Puteti Descarca O copie a bazei de date Dexonline.ro de aici! [Aici! sunt un buton util :D](https://dexonline.ro/static/download/dex-database.sql.gz)

Si voi arata o metoda mai simpla Pentru ce vor sa creeze baza de date folosind interfata(fara comenzi) la fel voi explica ctot cu imagine dar de data asta si cu text pentru a explica in timp!

Pasul 1 accesam PHPMYAdmin

PHPMYAdmin este un panou intuitiv ce ajuta developerii sa poata creeaza baze de date sa exporte sau sa importe si sa creeze utilizatori fara scrierea multor lini de cod in terminal.

putem accesa acest panou fie prin link: `http://localhost/phpmyadmin` sau direct din programul XAMPP accesand butonul *Admin* de la ctaegoria MYSQL

![image](https://github.com/dexonline/dexonline/assets/69433258/8fa824a2-5844-455f-948f-c1a547d2ef65)

Daca reusiti sa vedeti acest panou inseamna ca ati reusit sa intrati pe panoul Phpmyadmin!

![image](https://github.com/dexonline/dexonline/assets/69433258/764be780-a2ca-4b58-b4f9-b7f124d325e6)


Acum va duceti la sectiunea database si puneti un nume la baza de date pe care vreti sa o creati eu am numit-o **DexOnlineDB** si dati create.

![image](https://github.com/dexonline/dexonline/assets/69433258/e262f692-b14a-4181-b068-b328aa281842)

Acum baza noastra de date este creata acum ne vom ducem si vom selecta baza noastra date apasand pe el si ne vom duce la sectiunea *import*

si vom selecta fisierul arhivat cu copia a  bazei de date de la dexonline si vom da pe butonul import vizualizati aceste doua poze pentru a intelege mai clar

![image](https://github.com/dexonline/dexonline/assets/69433258/638458d4-86d5-438c-8a13-a38635a6103a)


![image](https://github.com/dexonline/dexonline/assets/69433258/d0c46567-7e30-4575-8ebf-4328a5366532)

**Daca va apare eroarea aceasta urmariti-ma  pentru solutie**

![image](https://github.com/dexonline/dexonline/assets/69433258/e2a45615-3336-4480-affa-33c2e692be2b)


## Solutie Eroare Spatiu

In phpmyadmin este setat un maxim de spatiu in cazul nostru 40 de MB aceea ce e o problema pentru baza noastra de date fiidnca in jur de un 1 GB si ceva 

Din fericire putem sa modifica spatiul

Va trebui sa accesam folderul `C:\xampp\php` si sa deschidem fisierul `php.ini` in notepad sau editorul preferat al dumneavoastra

si va voi arata prin imagini ce trebuie sa modificati

![image](https://github.com/dexonline/dexonline/assets/69433258/3bdbc486-48cf-4f21-bedb-758b98aa747d)

 din cate vedeti eu am setat pentru a ne accepta o baza de date cu cel putin 2 GB maxim

![image](https://github.com/dexonline/dexonline/assets/69433258/1b08fc71-1b13-416c-b894-95ef032fb685)


Aici la timp puteti pune cat credeti ca ar trebui sa se incarce de preferat un numar mai mare pentru a avea baza de date timp sa se incarce complet pentru a nu ne da erori dupa.

eu am pus 5000 de secunde adica 60 de minute.

![image](https://github.com/dexonline/dexonline/assets/69433258/b20e9983-8f08-4bff-bffc-7f0d1a9520fa)


![image](https://github.com/dexonline/dexonline/assets/69433258/8b5cbe0e-7092-4416-8989-f22f2d78cb51)


aici exact la fel am pus.

![image](https://github.com/dexonline/dexonline/assets/69433258/fc10b131-8a2e-4309-9674-351f8d94021a)

Aici setati cata memorie doriti ca PHP-ul sa consume pentru a ajuta la incarcarea mai rapida a bazei de date eu am setat 1000 de MB adica un 1 GB de RAM
voi puteti sa setati ce limita doriti.

Acum salvati modificarile din php.ini si iesiti iar apoi inchideti si redeschideti programul xampp pentru a salva setarile dumneavoastra

sau puteti inchide si redeschide apache si mysql din panoul de control XAMPP fara sa mai deschideti XAMPP din nou!

Acum ar trebui sa se aplice setarile dumneavoastra

![image](https://github.com/dexonline/dexonline/assets/69433258/7818f551-2301-4803-b2b0-97ed59e65484)

DIn cate puteti observa acum imi permite sa dau upload la o baza de date sub 2 GB de Spatiu 

Iar acum selectand baza de date a voastra apasand pe ea pur si simplu acum puteti importa linistit baza de date

**Atentie! Procesul de importare a bazei de date poate dura mult mai ales datorita timpului setat de dumneavoastra si de spatiul bazei de date.**

Iar dupa ce baza de date s-a incarcat putem facem in continuare urmatori pasi

##  Instalarea codului Dexonline

Folosind programul *Git* , deschidem programul *Git Bash* ce l-am instalat anterior iar apoi rulam aceste comenzi.

![image](https://github.com/dexonline/dexonline/assets/69433258/3e5df0c2-2d80-451e-85ac-bba796b7b6ae)


`cd ~/projects
git clone https://github.com/dexonline/dexonline 
cd dexonline`

Eu am denumit folderul projects in numele *Test*
![image](https://github.com/dexonline/dexonline/assets/69433258/2cc99ea0-0007-4362-a367-dad96cc9b970)


##  După instalare

În folderul dexonline, rulăm comanda:

`tools/setup.sh`

![image](https://github.com/dexonline/dexonline/assets/69433258/e6a0fd31-f366-4a1d-b2ec-6e751f84a0ad)


Această comandă trebuie rulată doar prima oară cînd instalăm codul. Ea va genera un fișier de configurare Config.php pe baza modelului Config.php.sample.

Două lucruri avem de modificat în Config.php:

Punem DATABASE = mysql://user:password@host/DBname, dacă doriți alte valori decît cele implicite (root@localhost, fără parolă, baza de date dexonline).
Modificăm URL_HOST și URL_PREFIX dacă este cazul. Concatenarea lor trebuie să indice URL-ul la care accesăm instalarea.
Verificăm că DEVELOPMENT_MODE = true dacă avem nevoie să testăm pagini ale moderatorului (acest flag va modifica pagina de login asftel încît să permită accesul cu orice permisiuni)

Apoi va trebui sa mutam folderul cu codul sursa dexonline in C:\xampp\htdocs si dupa putem sa il accesam la adresa http://localhost/dexonline/www/
sau http://127.0.0.1/dexonline/www/


Succes!  sper ca v-a ajutat acest tutorial , daca intampinati probleme sau sugestii pentru Wiki puteti sa le comentati!

**Acesta este un tutorial neoficial pentru Sistemul de operare Windows folosind programul XAMPP**