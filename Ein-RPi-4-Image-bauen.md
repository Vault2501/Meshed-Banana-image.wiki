## Erstellen eines modifizierten Raspberry Pi 4 Images

Obwohl das Armbian Build-System zum Erstellen von Meshed Banana-Images entwickelt wurde, kann es auch zum Erstellen von Images für viele andere SBCs mit vorinstalliertem Retikulum verwendet werden.
Ändern Sie einfach die Umgebungsvariable `BOARD` auf einen anderen Wert, und das Bild wird für dieses Board erstellt.

Bitte beachten Sie, dass dies noch nicht getestet wurde und Sie die standardmäßige Reticulum-Konfigurationsdatei installiert bekommen, was möglicherweise einen zusätzlichen Konfigurationsschritt erfordert, je nachdem, wie Sie Reticulum verwenden möchten.

Die folgende Anleitung ist ein Beispiel zum Erstellen von Images für den Raspberry Pi 4. Beachten Sie, dass für Raspberry Pi 4 Armbian derzeit nur Ubuntu-Releases unterstützt werden.


### Installieren Sie das Armbian Build Bystem

Basierend auf den Anweisungen zum Erstellen von Armbian-Images (https://docs.armbian.com/Developer-Guide_Build-Preparation/):

- Laden Sie ein [Ubuntu Jammy-Image] (https://cloud-images.ubuntu.com/releases/22.04/release/) für den Hypervisor Ihrer Wahl herunter (in meinem Fall kvm)

  ```Bash
  wget https://cloud-images.ubuntu.com/releases/22.04/release/ubuntu-22.04-server-cloudimg-amd64-disk-kvm.img
  ```

- Booten Sie das Image in Ihrem Hypervisor
  Minimale Systemvoraussetzungen:
  - Festplattengröße: 60 GB
  - Arbeitsspeicher: 8 GB

- Melden Sie sich am gebooteten System an

  ```bash
  cd ~
  apt-get -y install git
  git clone https://github.com/armbian/build
  cd build
  ```

- Führen Sie einen Test Build ohne Änderungen durch, um sicherzustellen, dass alles funktioniert, und um das Verzeichnis `userpatches` zu erstellen

  ```bash
  ./compile.sh  \
      BOARD=rpi4b \
      BRANCH=current \
      RELEASE=jammy \
      BUILD_MINIMAL=yes \
      BUILD_DESKTOP=no \
      KERNEL_ONLY=no \
      KERNEL_CONFIGURE=no \
      COMPRESS_OUTPUTIMAGE=sha,gpg,img
  ```

### Fügen Sie die Meshed Banana Anpassungen hinzu

- Kopieren Sie die Overlay-Dateien aus diesem Repo ins `build` Verzeichnis

  ```bash
  cd ~
  git clone https://github.com/Vault2501/Meshed-Banana-image.git
  cp -r Meshed-Banana-image/userpatches build
  cd build
  ```

- Fügen Sie `run_scripts.sh` zu `userpatches/customize-image.sh` hinzu

   Sie müssen es dem Abschnitt des ausgewählten RELEASE hinzufügen, das Sie erstellen möchten. Bitte sehen Sie sich `userpatches/customize-image.sh_example` an, wie man es hinzufügt, z.B. zu Buster- und Bullseye-Builds

- Bauen des Images mit Modifikationen

   Anmerkungen:
   - Sie können `BUILD_MINIMAL`, `BUILD_DESKTOP` ändern, um z.B. eine graphische Benutzeroberfläche zu installieren.
   - Für den Raspberry Pi 4 werden momentan nur Ubuntu-Releases unterstützt
   - Wenn Sie "RELEASE" ändern, stellen Sie sicher, dass Sie "run_scripts.sh" entsprechend hinzugefügt haben
   - Das Ändern von `BRANCH` kann dazu führen, dass Reticuum aufgrund unterschiedlicher Gerätenamen nicht funktioniert

  ```bash
  ./compile.sh  \
      BOARD=rpi4b \
      BRANCH=current \
      RELEASE=jammy \
      BUILD_MINIMAL=yes \
      BUILD_DESKTOP=no \
      KERNEL_ONLY=no \
      KERNEL_CONFIGURE=no \
      COMPRESS_OUTPUTIMAGE=sha,gpg,img
  ```

### Erster Bootvorgang

Das Image wird unter `build/output/images` verfügbar sein. Kopieren Sie es mit dd oder einem anderen Imager-Tool auf eine Micro-SD-Karte und booten Sie es im Raspberry Pi 4.
Beim ersten Start bietet Armbian einen Setup-Prozess zum Konfigurieren des Root-Passworts sowie zum Erstellen eines Benutzers und zum Herstellen einer WLAN-Verbindung. Melden Sie sich nach Abschluss dieser Einrichtung ab und wieder als neu erstellter Benutzer an. Bei dieser ersten Anmeldung werden die Reticulum-Dateien in das Home des Benutzers kopiert. Melden Sie sich danach ab und wieder an, um die Retikulum-Binärdateien in Ihrem `PATH` zu haben.

Hier ein Beispiel für den ersten Start von Armbian

![](https://raw.githubusercontent.com/wiki/Vault2501/Meshed-Banana-image/images/bpi_zero_bootup_new.GIF)


### Neue Benutzer erstellen

Wenn Sie einen neuen Benutzer erstellen, der für die Verwendung von Reticulum eingerichtet werden soll, müssen Sie den Befehl `adduser` und **NICHT** `useradd` verwenden, da letzteres den Benutzer nicht zu den erforderlichen Gruppen hinzufügt. Um also neue Benutzer fuer die reticulum Nutzung zu erstellen, führen Sie diesen Befehl aus:

```
adduser USERNAME
```

