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
## Ülesanne 13-6

Koostasin funktsiooni, mis astendab arvu korrutamise abil, kasutamata sisseehitatud astendamisoperaatorit. Skripti käivitamisel sain 9^5 tulemuseks 59049.

```bash
#!/bin/bash

astenda() {
    alus=$1
    aste=$2
    tulemus=1

    for ((i=0; i<aste; i++))
    do
        tulemus=$((tulemus * alus))
    done

    echo "$tulemus"
}

astenda 9 5
```

**Skripti käivitamise tulemus:**

![Ülesanne 13-6](screenshots/Screenshot%202026-12-14%20at%2020.31.52(1).png)

## Ülesanne 13-7

Kasutasin tehisaru Claude, et lahendada ülesanne 13-6. Claude koostas astendamisfunktsiooni, mis kasutab korrutamist ja tsüklit.

![Claude küsimus ja vastus](screenshots/Screenshot%202026-12-14%20at%2020.36.39.png)

![Claude vastuse jätk](screenshots/Screenshot%202026-12-14%20at%2020.36.45.png)
## Ülesanne 13-8

Kasutasin ShellChecki vigase varukoopia skripti kontrollimiseks. Parandasin skriptis esinenud vead ning testisin seda tühikut sisaldava kaustanimega. Pärast paranduste tegemist ei väljastanud ShellCheck enam veateateid.

**Parandatud skript:**

```bash
#!/bin/sh
sihtkaust=$1

if [ -z "$sihtkaust" ] || [ ! -d "$sihtkaust" ]; then
    echo "Sihtkaust on määramata või puudub!"
    exit 1
fi

if [ "$sihtkaust" != "minu varukoopiad" ]; then
    exit 1
fi

rm -rf -- "${sihtkaust:?}/"*

for fail in ./*.txt
do
    [ -f "$fail" ] || continue
    cp -- "$fail" "$sihtkaust/"
done
```

**ShellChecki kontroll ja skripti käivitamise tulemus:**

![Ülesanne 13-8](screenshots/Screenshot%202026-12-14%20at%2021.12.09(1).png)

## Ülesanne 13-9

Paigaldasin Ubuntu virtuaalmasinasse Ollama ning kasutasin mudelit qwen2.5-coder:1.5b. Palusin tehisintellektil koostada skripti, mis kontrollib kausta olemasolu ja väljastab selles olevate failide arvu.

**Tehisintellektile esitatud küsimus ja vastus:**

![Ollama küsimus ja vastus](screenshots/Screenshot%202026-12-14%20at%2021.51.03(1).png)

Muutsin genereeritud skripti, et see loendaks ainult faile, mitte kaustu. Kontrollisin skripti ShellCheckiga ning testisin seda tühikut sisaldava kaustanimega.

**Lõplik skript:**

```bash
#!/bin/sh

if [ -z "$1" ]; then
    echo "Usage: $0 <directory_path>"
    exit 1
fi

if [ ! -d "$1" ]; then
    echo "Error: The directory '$1' does not exist."
    exit 1
fi

file_count=$(find "$1" -maxdepth 1 -type f -printf '.' | wc -c)

echo "Number of files in '$1': $file_count"
```

**ShellChecki kontroll ja skripti käivitamise tulemus:**

![Ollama küsimus ja vastus](screenshots/Screenshot%202026-12-14%20at%2021.51.03%282%29.png)


