#### Optimize images

Meie arrow-down.png pilt on 6 KB ja PageSpeed soovitab seda teha veel väiksemaks (kuni 3.4 KBni). Me leiame, et esiteks 6 KB on niivõrd väike maht, mis suures plaanis ei mõjuta lehekülje laadimiskiirust nii palju. Teiseks see võit 2.6 KB on samuti nii väike, et ei näe mõtet. Ühesõnaga me arvame, et see probleem on niivõrd väike mahult ja detail ise nii väike, et pole mõtet seda probleemi lahendada. Sama jutt käib ka Facebooki pildi kohta.

#### Eliminate render-blocking JavaScript and CSS in above-the-fold content

Me arvame, et kuna meie praegune CSS on veel üsnagi primaarne, siis peaks ikka CSSi enne ära laadima. Tulevikus tuleb kindlasti palju juurde rohkem sekundaarset CSSi, siis neid plaanime laadida pärast lehe algset laadimist.

#### Add expires headers.

Vajalik lisada, kuid ei saanud tööle. Apache2-s on vastav moodul aktiveeritud ning .htaccess-i on kirjutatud vajalikud laiendid, mille expires headers on muudetud.Server ei tee aga vajalike muudatusi ning seetõttu expire headers ei muutu.<br><br>
**EDIT: Add expires headers nüüd lahendatud. Viga oli selles, et Azure ei  aksepteeri .htaccess faili. Selle asemel kasutusel web.config fail.**