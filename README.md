# AldeoServei 2.0 | Prototip de quadern digital

Aplicació web instal·lable (PWA) per a proves amb dades fictícies. No és una aplicació municipal aprovada, un registre oficial ni un sistema de custòdia d'evidències.

## Publicació gratuïta a GitHub Pages
1. Descomprimeix el ZIP. Crea un repositori públic nou, per exemple `aldeoservei`.
2. Puja tots els fitxers continguts a l'arrel del ZIP (no la carpeta superior ni el ZIP). No pugis còpies JSON, informes PDF ni fotografies de servei.
3. A Settings > Pages, selecciona Deploy from a branch, `main`, `/ (root)`, Save.
4. Obre l'adreça HTTPS que mostri GitHub Pages. A Safari de l'iPhone: Compartir > Afegir a la pantalla d'inici. Obre l'aplicació i crea una contrasenya única d'almenys 12 caràcters. Configura l'horari i la identificació de prova a Ajustos.
5. Prova l'aplicació amb dades inventades, guarda una còpia xifrada, comprova la reobertura i l'exportació de PDF. Després de la primera càrrega completa, prova també el mode avió. No es pot garantir l'emmagatzematge persistent del navegador.

## Actualització des de la 1.0 (important)
- Abans de substituir els fitxers, exporta una còpia xifrada des d’Ajustos de la versió anterior i conserva la contrasenya. No la pugis a GitHub.
- Mantén el mateix repositori, la mateixa adreça HTTPS i el mateix dispositiu/context de navegador. Substitueix els fitxers amb els del ZIP, inclòs `extras.js`. No eliminis les dades del navegador ni desinstal·lis l’app.
- El format del magatzem i la base IndexedDB es mantenen compatibles amb v1; no es reinicien els comptadors. Les noves dades s’afegeixen al mateix magatzem. La migració real en Safari encara s’ha de provar.
- Quan GitHub Pages acabi el desplegament, tanca totes les finestres de l’app i reobre-la amb connexió; el service worker nou s’activa quan les pàgines antigues es tanquen. Comprova que la capçalera mostra 2.0. Verifica els informes previs abans de continuar.
- Si instal·les en una adreça o dispositiu diferent, restaura la còpia xifrada en un magatzem buit. No creïs dues sèries de numeració en paral·lel.

## Novetats 2.0
- RES: Art. 52 preomplert en nous informes; camp multilínia i botó per afegir articles. La referència s’ha configurat a petició de l’usuari, sense validar-ne text ni vigència. Els informes antics no es modifiquen.
- Signatura manuscrita opcional amb el dit; cal prémer Desar signatura. Es pot signar el PDF imprès si no hi ha traç desat.
- Dictat en català si el navegador ho permet; també es pot utilitzar el micròfon del teclat. Cap dictat automàtic; pot dependre de connexió i serveis externs.
- GPS puntual amb permís, coordenades al PDF i mapa esquemàtic local sense carrers ni cap proveïdor extern. No hi ha seguiment continu.
- Seguiment de vehicles amb historial manual, revisió d’estat i recordatoris. No determina infraccions, abandonament ni terminis automàticament.
- Agenda de seguiments amb data i referència, avisos dins de l’app quan s’obre (sense notificacions en segon pla).
- Estadístiques de jornades finalitzades, hores i categories; filtre de període i dossier PDF amb documents tancats, anul·lats identificats, annexos i traços manuscrits. El dossier és una recopilació, no una còpia exacta dels PDF individuals.
- Biblioteca editable de referències i plantilles de redacció; llista de comprovacions per data; mode clar/fosc.

## Funcions
- Jornada: dos trams horaris del mateix dia, registre cronològic, categories, lloc, descripció, resultat, servei avisat, referència, observacions i plantilles editables.
- Informes RES, IA i IAE amb camps especialitzats, identificació relacionada amb els fets quan sigui procedent, fins a 12 fotografies JPEG redimensionades, peus de foto, comunicacions i seguiment.
- PDFs generats al dispositiu, amb text seleccionable en alfabet llatí, numeració de pàgines, annex i espai de signatura manuscrita. No és signatura electrònica certificada. Els PDF exportats no estan xifrats.
- Numeració independent per tipus i any dels fets, en finalitzar; els anul·lats conserven número i motiu. Els documents tancats no es poden editar des de la interfície: es pot crear informe complementari. Numeració local, no oficial ni global entre dispositius.
- Arxiu cercable per text, dates, tipus i estat. Indicadors bàsics al tauler.
- Desament local a IndexedDB, xifrat AES-GCM amb clau derivada de contrasenya PBKDF2-SHA256 (600.000 iteracions), bloqueig després de cinc minuts d'inactivitat quan no hi ha errors de desament, còpia xifrada exportable i restauració només en un magatzem buit. Sense recuperació de contrasenya.
- Service worker per a ús sense connexió després de la primera instal·lació. Sense biblioteques externes, analítica ni servidor de dades. El dictat opcional del navegador pot utilitzar un servei extern; només s’activa amb confirmació.

## Límits i seguretat
No hi ha auditoria independent de seguretat, autenticació corporativa, sincronització, firma electrònica oficial, cadena de custòdia, garantia d'immutabilitat ni integració amb registres de l'Ajuntament. Les fotos s'exporten com a còpies reduïdes, sense metadades originals; no són substitut dels originals. No hi ha validació automàtica de normativa. L'ús de dades reals exigeix autorització, revisió del responsable de tractament i seguretat municipal, i un entorn aprovat. No introdueixis dades personals reals durant les proves. El xifrat no protegeix una sessió desbloquejada ni els PDF descarregats. Conserva còpies xifrades en un lloc autoritzat; perdre contrasenya, dades del navegador o dispositiu pot impedir recuperar registres. No utilitzis diversos dispositius per generar una sèrie única de números.

Verificació de lliurament: sintaxi JavaScript comprovada. Proves aïllades amb Node: derivació de clau, xifrat/desxifrat i rebuig de contrasenya incorrecta, format v1, numeració RES i IA independent amb persistència simulada i article per defecte. PDF de mostra amb signatura fictícia generat i renderitzat. Les proves completes de navegador, IndexedDB, migració, GPS, micròfon, service worker i Safari no han estat possibles (navegació bloquejada). Cal validar en un dispositiu de prova amb dades inventades abans de fer servir cap dada important. No és una auditoria de seguretat.
