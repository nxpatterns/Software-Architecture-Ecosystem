# System Data entschlacken

## 1. LM-Studio-Modelle (~20 GB)
Zuerst nachsehen, was drin liegt:

```bash
du -sh ~/.cache/lm-studio/models/*/* | sort -rh
```

Ein einzelnes Modell entfernen (Pfad aus der Liste oben einsetzen):

```bash
rm -rf ~/.cache/lm-studio/models/ANBIETER/MODELLNAME
```

Alternativ geht das auch in LM Studio selbst unter „My Models“ → Löschen.

## 2. Docker (bis ~20 GB)
Docker Desktop muss dafür laufen. Erst anzeigen, was belegt ist:

```bash
docker system df
```

Nicht genutzte Images, Container, Netzwerke und den Build-Cache löschen. **Das löscht auch die Volumes, also Datenbankdaten in Volumes!**

```bash
docker system prune -a --volumes
```

Vorsichtigere Variante, bei der die Volumes bleiben:

```bash
docker system prune -a
```

Damit die Datei Docker.raw danach wirklich schrumpft: Docker Desktop → Settings → Resources → „Virtual disk limit“ kleiner stellen (z. B. 32 GB).

## 3. Hugging-Face-Cache (~13 GB)
Interaktiv auswählen, was weg soll:

```bash
hf cache delete
```

Falls `hf` nicht installiert ist, mit dem älteren CLI:

```bash
huggingface-cli delete-cache
```

Oder alles auf einmal löschen:

```bash
rm -rf ~/.cache/huggingface/hub
```

## 4. iOS-Simulator (~13 GB)
Nicht mehr verfügbare Simulatoren entfernen:

```bash
xcrun simctl delete unavailable
```

Den Simulator-Cache leeren (wird bei Bedarf neu erzeugt):

```bash
rm -rf ~/Library/Developer/CoreSimulator/Caches/*
```

## 5. Kleinere Caches (~8–10 GB)
pip (2,4 GB):

```bash
pip cache purge
```

pnpm (3,1 GB):

```bash
pnpm store prune
```

npm (0,7 GB):

```bash
npm cache clean --force
```

Puppeteer-Browser (1 GB, wird bei Bedarf neu geladen):

```bash
rm -rf ~/.cache/puppeteer
```

Homebrew-Downloads:

```bash
brew cleanup --prune=all
```

Google-Caches (4,9 GB). Chrome vorher beenden:

```bash
rm -rf ~/Library/Caches/Google/*
```
