Die Bean Konfiguration im WoPeD Rich Client ist recht kompliziert und man muss einige Dinge anpassen, um einen einfachen neuen Konfigurationsschlüssel hinzuzufügen.

![grafik](https://github.com/user-attachments/assets/879a7768-8571-4a9a-80fe-de5647b10ddc)

Jede der hier angegebenen Klassen/Interfaces muss jeweils bearbeitet werden. Die Beans, welche nur bei einem Ausführen des Install Targets aus der xsd Datei erstellt werden, beiten die grundlage für die weitere Implementierung. Es bietet sich daher an, diese zuerst zu erstellen, und dann auf diese als Implementierungen in der WoPeD general configuration zurückzugreifen. Der llm worker stellt hier nur den Abruf der Bean aus der geladenen Konfiguration dar, dieser könnte beliebig ausgetauscht werden.