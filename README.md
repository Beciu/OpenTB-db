# OpenTB-db

Fisierele saptamanale ale unui server OpenTB, cate unul pe saptamana ISO
(luni-duminica, ora Romaniei), in ASCII simplu (fara diacritice):

- `fleet/AAAA-Ssw.csv` si `.xlsx`: tot parcul vazut live in Bucuresti
  (STB si ceilalti operatori: STV, STCM, Regio Serv Transport), cu liniile,
  numarul de inmatriculare si rapoartele de AC ale saptamanii. Foaia
  `Despre` din `.xlsx` explica fiecare coloana.
- `ac-reports/AAAA-Ssw.csv`: rapoartele de AC trimise pe server
  (`id_raport,data_raport,vehicul,stare`), fara nicio informatie despre
  cine le-a trimis.
- `heating-reports/AAAA-Ssw.csv`: rapoartele de incalzire, in aceleasi
  coloane ca rapoartele de AC.

Si lista parcului STB, o data pe saptamana, asa cum era la sfarsitul
saptamanii:

- `parc/parc_stb_AAAA-Ssw.csv`: toate vehiculele STB, in coloanele
  `fleet_no,transport_type,model,sub_model,original_model,registration,year_built,depot,history,notes`.
  Tramvaiele vin din fisierul de modele al OpenTB; autobuzele si
  troleibuzele sunt cele vazute live, cu modelul dupa numarul de parc si
  numarul de inmatriculare (de la mo-bi sau confirmat de 2 calatori).

  Pana in decembrie 2026, lista era scrisa zilnic
  (`parc/parc_stb_ZZ.LL.AAAA.csv`, in zilele in care s-a schimbat). Acele
  fisiere raman asa cum au fost publicate.

Si o copie, o singura data, a orarelor STB:

- `gtfs-stb/gtfs_stb_2026-12-07.zip`: fisierul GTFS primit de la STB pe
  7 decembrie 2026 (versiunea v199), publicat cu acordul STB. Contine
  toate liniile STB (autobuz, tramvai, troleibuz, metrou), statiile,
  cursele, orele de trecere pe la fiecare statie si traseele. Foloseste
  aceleasi coduri de linii si de statii ca info.stb. Nu se actualizeaza:
  orarele schimbate de STB dupa aceasta data nu sunt in fisier. Nu contine
  zilele de sarbatoare.

Fisierele sunt copiate automat de workflow-ul
`.github/workflows/copy-weekly-files.yml`, luni la 05:30 (ora Romaniei) si
la fiecare 6 ore. Un fisier deja publicat nu mai este inlocuit.

Toate fisierele unei saptamani sunt si intr-un release cu numele saptamanii
(de exemplu `2026-W47`), in sectiunea Releases a repo-ului. Acolo,
rapoartele de AC si de incalzire au numele folderului in fata
(`ac-reports_2026-W47.csv`), ca sa nu se confunde cu `2026-W47.csv` din fleet.
