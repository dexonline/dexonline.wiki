## Introducere

Dacă urmați aceste instrucțiuni, veți avea o mașină virtuală cu pregătită cu mediul de dezvoltare și baza de cod dexonline.

Mașina virtuală vă permite să contribuiți ușor indiferent de sistemul de operare pe care îl folosiți.

## Instalează ScotchBox

ScotchBox este o mașină virtuală Ubuntu pre-configurată pentru dezvoltare web, având preinstalate toate programele necesare rulării și dezvoltării dexonline.

Urmează pașii de la https://box.scotch.io/#get-started -> Get Started, pașii 1-5

## Conectează-te la mașina virtuală

  `vagrant ssh`
- username: vagrant; password: vagrant
- eu, pe windows, nu am cmdline tool ssh, așa că am luat IP+PORT (exemplu, 127.0.0.1 și 2222) date de `vagrant ssh` și am folosit [Putty](http://www.putty.org/)

## Rulează scriptul de instalare

După ce te-ai logat în mașina virtuală, rulează comanda: `wget https://raw.githubusercontent.com/andreiepure/setup-dexonline/master/setup-dex.sh && chmod +x setup-dex.sh && sudo sh setup-dex.sh`

## Deschide pagina

În gazdă (în afara mașinii virtuale), deschide un browser și accesează dexonline la http://192.168.33.10/dexonline/wwwbase/