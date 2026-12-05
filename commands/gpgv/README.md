
```bash
$ wget https://dl.fedoraproject.org/pub/fedora/linux/releases/43/KDE/x86_64/iso/Fedora-KDE-43-1.6-x86_64-CHECKSUM
$ curl -O -O https://fedoraproject.org/fedora.{pgp,gpg}
$ gpgv --keyring ./fedora.gpg --output - Fedora-KDE-43-1.6-x86_64-CHECKSUM | sha256sum -c --ignore-missing
gpgv: Signature made Sun 26 Oct 2025 01:55:18 AM CST
gpgv:                using RSA key C6E7F081CF80E13146676E88829B606631645531
gpgv: Good signature from "Fedora (43) <fedora-43-primary@fedoraproject.org>"
Fedora-KDE-Desktop-Live-43-1.6.x86_64.iso: OK
```
