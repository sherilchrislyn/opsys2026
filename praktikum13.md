## Ülesanne 13-1

Lõin skripti esimene.sh, mis väljastab tervituse.

```sh
#!/bin/sh
echo "Tere, tali!!"
```

Andsin failile käivitamisõiguse käsuga "chmod 700 esimene.sh" ning käivitasin skripti käsuga `./esimene.sh`.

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

Käsk "read" salvestab kasutaja sisestatud väärtuse muutujasse ning käsk "echo" väljastab selle ekraanile.

Skripti käivitamise tulemus:
![Ülesanne 13-3](screenshots/Screenshot%202026-12-09%20at%2021.46.05.png)
## Ülesanne 13-4
## Ülesanne 13-4

Skript muudab aktiivses kataloogis olevate failide laiendeid. Vana ja uus faililaiend antakse käsurea argumentidena.

```bash
#!/bin/bash

for fail in *"$1"
do
    if [ -f "$fail" ]; then
        mv -n -- "$fail" "${fail/%$1/$2}"
    fi
done
```

**Skripti käivitamise tulemus:**
![Ülesanne 13-4](screenshots/Screenshot%202026-12-14%20at%2020.07.23.png)
## Ülesanne 13-5

Skript võtab käsurea argumendina protsessi nime ning väljastab vastavate protsesside ID-d ja nimed.

```bash
#!/bin/bash

ps -A -o pid=,comm= | awk -v nimi="$1" '$2 == nimi {print $1, $2}'
```

**Skripti käivitamise tulemus:**

![Ülesanne 13-5](screenshots/Screenshot%202026-12-14%20at%2020.25.37.png)






