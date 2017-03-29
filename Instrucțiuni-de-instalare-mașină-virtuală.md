# Continut
[Introducere](#intro)  
[Pași de instalare](#steps)  
[Troubleshoot](#trouble) 

<a name="into"/>

# Introducere

Dacă urmați aceste instrucțiuni, veți avea o mașină virtuală cu pregătită cu mediul de dezvoltare și baza de cod dexonline.

Mașina virtuală vă permite să contribuiți ușor indiferent de sistemul de operare pe care îl folosiți.

<a name="steps"/>

# Pași de instalare

<a name="step1"/>

## 1. Instalează ScotchBox

ScotchBox este o mașină virtuală Ubuntu pre-configurată pentru dezvoltare web, având preinstalate toate programele necesare rulării și dezvoltării dexonline.

Urmează pașii de la https://box.scotch.io/#get-started -> Get Started, pașii 1-5

<a name="step2"/>

## 2. Conectează-te la mașina virtuală
Din directorul pe care l-ai creat la Pasul 1 (care are în el fișierul Vagrantfile), rulează:

  `vagrant up`

  `vagrant ssh`

- username: vagrant; password: vagrant
- eu, pe windows, nu am cmdline tool ssh, așa că am luat IP+PORT (exemplu, 127.0.0.1 și 2222) date de `vagrant ssh` și am folosit [Putty](http://www.putty.org/)

<a name="step3"/>

## 3. Rulează scriptul de instalare

După ce te-ai logat în mașina virtuală, rulează comanda: `wget https://raw.githubusercontent.com/andreiepure/dexonline/master/tools/setup/setup-scotchbox.sh && chmod +x setup-scotchbox.sh && sudo sh setup-scotchbox.sh`

Ți se va cere parola pentru baza de date, introduce `root`. După aceea, scriptul va clona sursele și inițializa baza de date. 

<a name="step4"/>

## 4. Deschide pagina

În gazdă (în afara mașinii virtuale), deschide un browser și accesează dexonline la http://192.168.33.10/dexonline/wwwbase/

<a name="trouble"/>

# Troubleshoot

Am instalat ScotchBox pe Windows. Rog pe cei care vor instala ScotchBox pe Linux sau macOs să adauge ce probleme întâmpină în secțiunile aferente.

<a name="windows"/>

## Windows

Când rulați `vagrant up`, s-ar putea să primiți o eroare cum că mașina virtuală nu poate fi pornită. Încercați să o porniți manual din VirtualBox și să vedeți ce eroare primiți.

<a name="windows1"/>

### VERR_VMX_NO_VMX

Eroare: `VT-x is not available (VERR_VMX_NO_VMX).`
[Soluție](http://druss.co/2015/06/fix-vt-x-is-not-available-verr_vmx_no_vmx-in-virtualbox/)

<a name="windows2"/>

### VERR_INTNET_FLT_IF_NOT_FOUND

Eroare:
`Failed to open/create the internal network 'HostInterfaceNetworking-VirtualBox Host-Only Ethernet Adapter #5' (VERR_INTNET_FLT_IF_NOT_FOUND).
Failed to attach the network LUN (VERR_INTNET_FLT_IF_NOT_FOUND).
Result Code: 	E_FAIL (0x80004005)
Component: 	ConsoleWrap
Interface: 	IConsole {872da645-4a9b-1727-bee2-5585105b9eed}`

- Observați că eroarea se referă la __VirtualBox Host-Only Ethernet Adapter #5__. Mai jos, #5 este al doilea adaptor.

![adapter-problem](https://github.com/andreiepure/setup-dexonline/blob/master/images/windows-t-shoot-network-1.png)

- Pentru a schimba setările adaptorului, click pe __Change adapter settings__ (meniu stânga) din Control Panel -> Network and Sharing Center:

![change-adapter-settings](https://github.com/andreiepure/setup-dexonline/blob/master/images/windows-t-shoot-network-2.png)

- Click dreapta pe adaptorul #5 - __VirtualBox Host-Only Network #5__

![list-of-network-adapters](https://github.com/andreiepure/setup-dexonline/blob/master/images/windows-t-shoot-network-3.png)

- Tick the box (VirtualBox…) and click OK

![select-virtualbox-option](https://github.com/andreiepure/setup-dexonline/blob/master/images/windows-t-shoot-network-4.png)

<a name="linux"/>

## Linux

TODO

<a name="mac"/>

## macOS

TODO
