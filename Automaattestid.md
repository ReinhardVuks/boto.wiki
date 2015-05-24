# Automaattestid

Testimiseks kasutasime Selenium IDE 2.9.0 Mozilla Firefox-i pluginat

**Esimene** test kontrollib kas kasutaja sisselogimine facebooki abil töötab. Seda kontrollitakse niimoodi, et kui alguses ollakase avalehel ja vaadatakse menüüst kas seal on olemas log-in nupp, kui see on olemas siis logitakse sisse ning pärast sisse logimist vaadatakse uuesti seda sama nuppu. Nüüd peaks see nupp olema muutunud "avalehele" nupuks. Kui see niimoodi on, siis on kindel, et kasutaja on sisselogitud ning test töötas.

**Teiseks** testisime seda, et kas töötab autocomplete. Kui kasutaja tahab luua enda ennustust, siis ta saab sinna kutsuda ka teisi kasutajaid ja sõpru. Kui ta trükib vähemalt kolm esimest tähte sinna lahtrisse siis peaks dropdownina sinna tekkima valik. Automaattest valib sealt nõutud nime. Kui seda nime ei leita siis test ebaõnnestud. Kui leiab siis vajutab selle nime peale. Meie test töötas.

**Kolmandaks** testiks oli test, mis kontrollis seda kas enda ennustuse loomisel töötab nupp kasutajate arv piiratud/piiramata. Alguses on see piiramatu peal, ehk seda lahtrit ei ole ekraanil, kuhu kasutaja saab sisestada, mitu liiget ta maksimaalselt lubab enda ennustusele. Automaattest vajutab seejärel nupule "piiratud" ja kontrollib kas vastav lahter, kuhu kasutaja saab sisestada numbri, tekib. Kui see tekib siis on test läbitud. Meie test töötas.

**Neljandaks** testisime seda kas pärast ennustuste loomist ennustuste arv ennustuste tabelis muutus. Ehk selleläbi saab teada kas uus ennustus lisandud juba eesolevate ennustuste juurde. Automaattest läheb kõige pealt "minu ennustuste" tabeli juurde ja loeb kokku mitu rida seal on. Seejärel läheb ta ja loob ühe uue ennustuse, ning seejärel läheb tagasi sinna tabeli juurde. Siis loeb test uuesti read üle ja kui ridade arv on muutunud, siis test on läbitud. Meie test läbis edukalt.

**Viiendaks** testiks on see, et kontrollitakse kas ka täpselt see sama ennustus, mis just loodi tekkis "minu ennustuste" tabelisse. Kõige pealt luuakse ennustus, ning ennustuse nimi jäetakse meelde. Pärast eduka ennustuse loomist minnakse tagasi "minu ennustuste" lehele, ning otsitakse tabelist, kas salvestatud nimi leidub tabelis. Kui nimi leidub, siis on test edukalt läbitud. Meie test töötas.

Seleniumiga avatav testifile on siin: [test_file](https://www.upload.ee/files/4741037/bototest2.html)