
***
Ova dokumentacija se odnosi na projektovanje i kreiranje PCB-a u alatu KiCad na osnovu urađene električne šeme.
Nakon što smo kreirali električnu šemu, sledeći korak je bio projektovanje štampane ploče.
Za to smo prvo trebali da pronađemo otiske i 3D module svih komponeneta koje koristimo u šemi i koje ćemo da naručimo za stvarnu izradu.              
Otiske i module svih komponenata smo preuzeli sa web-sajta [Component Search Engine](https://componentsearchengine.com/).Sve komponent su naručene putem distributera [Mouser Electronics](https://eu.mouser.com/?utm_id=955249666&utm_source=google&utm_medium=cpc&utm_marketing_tactic=emeacorp&gad_source=1&gclid=EAIaIQobChMItY7YxKPBiwMVwhiiAx2RxgUoEAAYASAAEgLFQPD_BwE). Za preuzimanje je bilo potrebno samo da se pronađe serijski broj komponente sa sajta distributera, zatim kopirati u pretrazivač komponenata, a nakon toga je slijedilo preuzimanje željenje komponente koju pretraživač ponudi. Poslije uspiješno pronađenih svih otisaka i modula krenulo se sa projektovanjem PCB-a.
U prvom koraku vršilo se pozicioniranje samih komponenata kako bi se rutiranje obavilo na što bolji i lakši način. Naravno, moralo se voditi računa i o drugim stvarima poput toga koje komponente treba da stoje blizu mikrokontrolera, do toga da pozicioniranje WiFi modula bude tako da ispod RF dijela ne bude ploča itd.
Kada smo utvrdili konačan raspored komponenata, započeli smo sa rutiranjem. Odabrali smo da ploča bude dvoslojna.
Donji dio je iskorišten za ground plane, tj. uzemljenje svih komponenata smo vršili na tom donjem sloju ploče,a na gornjem sloju je povezivanje svih signalnih pinova i 3.3V napajanje. Za linije napajanja smo odabrali širinu 0.5mm, a za signalne linije odabrana debljina je 0.3mm. Za presijecanje smo koristili via koje prolaze kroz donji sloj te se vraćaju unazad, za ta presijecanja smo morali voditi računa da su kratka jer je donji sloj zauzet za uzemljenje. 

Na sledećoj slici je prikazana izrutirana šema:

![izrutirana sema2](https://github.com/user-attachments/assets/15ddcaac-a7d7-4dc5-addf-1767dd4d5f16)

A sam izgled naše stampane ploče dobili smo upotrebom alata 3D Viewer, što je potvrđeno narednom slikom:


![stampana ploca5](https://github.com/user-attachments/assets/9c2b41f8-ae7a-4e33-a8f2-eb12c3688e39)

> 1. * 