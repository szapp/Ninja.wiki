<div align="right"><table><td><a href="Troubleshooting-(EN)#wiki-wrapper">Show this page in English <img src="https://raw.githubusercontent.com/wiki/szapp/GothicFreeAim/media/flagEN.png" /></a></td></table></div>

Wenn ein Patch nicht richtig zu funktionieren scheint, kann das an Inkompatibilitäten liegen. Wenn Laden des Spiels möglich ist, sollte zuerst überprüft werden, ob Ninja aktiv ist (siehe [Kontrollieren, ob Ninja Aktiviert ist](#kontrollieren-ob-ninja-aktiviert-ist)) und ob der Patch geladen ist (siehe [Kontrollieren, ob ein Patch Geladen ist](#kontrollieren-ob-ein-patch-geladen-ist)).

Falls das Spiel aber zuvor crasht oder sich einfach schließt, kann das Programm zSpy.exe (normalerweise in `[GothicOrdner]\_work\Tools\zSpy\` oder `[GothicOrdner]\System\` zu finden) vor dem Spielstart gestartet werden. Unter *Options → Logging* müssen alle Häkchen bei Categories gesetzt sein (Information, Warnings, Faults, Critical Errors).
Ninja wird den laufenden zSpy erkennen und das Loggen automatisch einschalten. Sobald der Crash passiert, kann der Log unter (*File → Save as...*) gespeichert und in diesem Forumthread mit samt Informationen zur benutzten Mod und geladenen Patches gepostet werden. Hilfe naht!

# Kontrollieren, ob Ninja Aktiviert ist

Um zu überprüfen, dass Ninja aktiviert ist, kann in der Konsole im Spiel `Ninja` eingegeben werden. Wenn Ninja korrekt installiert ist, sollten die Versions- und Build-Informationen angezeigt werden. Um die Integrität von Ninja zu bestätigen, kann die angezeigte CRC32 Prüfsumme mit den gültigen in [[Checksums|Checksums#wiki-wrapper]] abgeglichen werden.

Falls das Spiel im Programme Ordner installiert ist, benötigt Ninja administrative Rechte um korrekt funktionieren zu können.

# Kontrollieren, ob ein Patch Geladen ist

Um zu überprüfen, dass ein Patch geladen ist, kann in der Konsole im Spiel `Ninja` eingegeben werden. Unter den Versionsinformationen zu Ninja werden alle geladenen Patches aufgelistet. Falls der Patch in Frage nicht angezeigt wird, wurde er entweder nicht richtig installiert oder ist inkompatibel mit der aktiven Mod.

Über Eingabe von `Ninja PatchName` in die Konsole wird eine kurze Beschreibung zu dem Patch mit dem Namen `PatchName` angezeigt.