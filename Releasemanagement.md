### Release Management mit Maven 
Die Version der Anwendung wird zentral über die `pom.xml` des Projekts gesteuert. Hierbei gilt es sich an folgende Konvention zu halten:
* Befindet sich die Version in Entwicklung, wird `-SNAPSHOT` an Ende der Version angehängt. Die Artefakte werden dann in das Nexus Repository `maven-snapshots` hochgeladen.
* Soll die Version releast werden, wird das `-SNAPSHOT` am Ende der Version entfernt. Die Artefakte werden dann in das Nexus Repository `maven-releases` hochgeladen.
Diese Vorgehensweise ist eine Konvention von Maven.

### Installer
Die Installer können dann aus dem Nexus Repository `WoPeD-Installer` herunterladen, umbenannt und auf GitHub hochgeladen werden. Wird in GitHub ein neues Release erstellt und die zugehörigen Artefakte hochgeladen, muss gleichzeitig auch ein Tag mit der Version erstellt werden.