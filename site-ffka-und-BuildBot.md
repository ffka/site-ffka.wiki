Dieses Repository enthält neben dem master noch persönliche Branches und optional Feature-Branches, die neue Funktionalitäten für den master vorbereiten.
Sämtliche Änderungen fließen im master zusammen. Der Entwicklungsstand sowohl im master als auch den anderen Branches wird mit Tags (experimental, beta, stable) festgehalten.

Daher wird all jenen, die die site.config nur verwenden möchten, nahegelegt, das letzte stable-Tag auszuchecken und zum Bauen der Freifunk-Firmware verwenden.

### Zusammengefasst:
site-ffka:
* Offiziell: master
* Inoffiziell: persönliche Branches
* Tags: offizielle und inoffizielle

Jenkins-VM:
* Jenkins als CI für Pull Requests (Todo)
  Idee: Jenkins startet einen Build, sobald ein Pull-Request gestellt wird.
* Als BuildBot:
  Jenkins ueberwacht site-ffka und baut die Firmware auf Basis neuer Tags.
  Die Build-Artefakte (FF-Firmware + kernel-module) werden auf dem Firmware-Webserver abgelegt,
  sodass der openwrt-Paketmanager opkg diese nutzen kann.
  Eine Anpassung der autoupdater-Pfade findet NICHT automatisiert statt.

Verteilen der Firmware:
* Die bisherige Firmware-Struktur <webroot>/firmware/{experimental,beta,stable}/modules/<GLUON_RELEASE>/
  ist leider nicht haltbar, da in der gluon-site.conf kein Pattern für GLUON_BRANCH existiert und
  dadurch die URL für das opkg-Repository nicht erstellt werden kann.
  Somit liegen die Build-Artefakte zukünftig parallel zueinander, beispielsweise so:
  /images/gluon-ffka-0.2.99-beta20161130/{images,modules}/...
  /images/gluon-ffka-0.2.90-stable20161025/{images,modules}/...
  /images/gluon-ffka-0.2.107-experimental20161027/{images,modules}/...
  /images/gluon-ffka-rgr-0.2.97-beta20161029/{images,modules}/...
  /images/gluon-ffka-twi-0.2.99-beta20161028/{images,modules}/...
  /images/gluon-ffka-chris-0.2.97-kmod-usbnet/{images,modules}/...
* Die Autoupdater-Pfade verweisen weiterhin auf
  /images/experimental,
  /images/beta bzw.
  /images/stable.
  Diese Pfade stellen Symlinks auf die aktuellen Versionen dar und werden nach ausreichenden Firmware-Tests
  von Hand umgestellt.
* Durch Anpassung der Autoupdater-Pfade ist es theoretisch möglich, die Firmware der persönlichen Branches
  ebenfalls über den Autoupdater zu aktualisieren.

Voraussetzungen:
* Die Tags in diesem Repository müssen nach folgendem Schema erstellt werden und keine Leerzeichen enthalten:
  [Benutzerkürzel-]<Version>-<GLUON_BRANCH>-<Fortlaufender Zähler>
  <Version> darf nun kein v-Präfix mehr haben:
  Beispiele:
  TAGNAME1=chris-0.2.90-kmod-usbnet
  TAGNAME2=0.2.90-stable.1
  TAGNAME3=0.2.93-experimental.3

  Aus dem Tag bestimmt der Buildbot die Variable GLUON_RELEASE, die in der Url für das opkg-Repository
  aber auch für den Autoupdater bei der Versionsprüfung verwendet wird, nach folgendem Schema:  
  GLUON_RELEASE=gluon-<SITE_CODE>-<TAGNAME>-<GLUON_VERSION>-<YYYYMMDD>
  mit beispielsweise SITE_CODE=ffka und GLUON_VERSION=2016.2.1
  http://firmware.karlsruhe.freifunk.net/images/<GLUON_RELEASE>/{images,modules}/...

* Die Jenkins-Jobs dürfen keine Abhängigkeiten zu weiteren Scripten, Dateien, etc. in site-ffka oder gluon haben.