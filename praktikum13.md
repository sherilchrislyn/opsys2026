## Ülesanne 13-1

Lõin skripti esimene.sh, mis väljastab tervituse.

```sh
#!/bin/sh
echo "Tere, tali!!"
```

Andsin failile käivitamisõiguse käsuga `chmod 700 esimene.sh` ning käivitasin skripti käsuga `./esimene.sh`.

## Ülesanne 13-2

Muutsin skripti nii, et see tervitaks esimese käsurea argumendina sisestatud inimest.

```sh
#!/bin/sh
echo "Tere, $1!"
```

Käivitasin skripti kahel viisil:

```sh
./esimene.sh "Sheril Chrislyn Saar"
./esimene.sh Sheril Chrislyn Saar
```

Jutumärkidega väljastati terve nimi, ilma jutumärkideta ainult eesnimi. Seda seetõttu, et ilma jutumärkideta käsitletakse nimeosi eraldi argumentidena ning $1 tähistab ainult esimest argumenti.
## Ülesanne 13-3

Muutsin skripti nii, et see küsib kasutajalt nime, eriala ja matriklinumbrit ning väljastab sisestatud andmed ekraanile.

```sh
#!/bin/sh

echo "Sisesta oma nimi:"
read nimi

echo "Sisesta oma eriala:"
read eriala

echo "Sisesta oma matriklinumber:"
read matriklinumber

echo "Nimi: $nimi"
echo "Eriala: $eriala"
echo "Matriklinumber: $matriklinumber"
```

Käsk `read` salvestab kasutaja sisestatud väärtuse muutujasse ning käsk `echo` väljastab selle ekraanile.

Skripti käivitamise tulemus:
<img width="1710" height="1107" alt="Screenshot 2026-12-09 at 21 46 05" src="https://github.com/user-attachments/assets/f274fbc4-aaa0-4c36-a0e5-ca378c714758" />
