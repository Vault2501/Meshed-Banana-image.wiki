## Skripte auf gebootetem System ausführen
Wenn Sie bereits ein Image haben und die Reticulum-Umgebung hinzufügen möchten, können Sie die Skripte auch außerhalb des Armbian Build Systems ausführen.
Bitte beachten Sie, dass das Skript derzeit nur auf Debian basierten Systemen funktioniert.

### Anforderungen installieren und Skripte ausführen
Verwenden Sie die folgenden Anweisungen, um Reticulum auf einem vorhandenen Image zu installieren.

- Git installieren
  ```
  apt-get install -y git
  ```

- Klonen Sie das Meshed Banana Repos
  ```
  Git-Klon https://github.com/Vault2501/Meshed-Banana-image.git
  ```

- Ausfuehren der Skripte
  - Zur Installation von Reticulum auf einer Meshed Banana
  ```
  sudo BOARD=bananapim2zero ./Meshed-Banana-image/userpatches/overlay/run_scripts.sh
  ```

  - Zur Installation von Reticulum auf einem Rapsberry Pi 4
  ```
  sudo BOARD=rpi4b ./Meshed-Banana-image/userpatches/overlay/run_scripts.sh
  ```


### Kopieren der Umgebung für einen bestehenden Benutzer
Wenn Sie die Reticulum-Umgebung für einen vorhandenen Benutzer hinzufügen möchten, führen Sie bitte den folgenden Befehl aus:
```
cp -r /opt/reticulum_env/. $HOME
```