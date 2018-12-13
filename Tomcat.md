**1. Co to jest?**

Apache Tomcat – kontener aplikacji webowych (ang. „web container”) rozwijany w ramach projektu Apache. 

**2. Po co to jest?**

Tomcat jako kontener aplikacji jest SERWEREM, który umożliwia uruchamianie aplikacji internetowych w technologiach Java Servlets i Java Server Pages (JSP).

**3. Szczegóły konfiguracji**

* w projekcie używamy wersji Apache Tomcat/9.0.13
* na serwerze produkcyjnym Tomcat zainstalowany jest na ścieżce: `/opt/tomcat`
* ze względów bezpieczeństwa Tomcat powinien być uruchamiany przez użytkownika nieuprzywilejowanego (tzn. nie root) zatem użytkownik > tomcat jest członkiem grupy tomcat z katalogiem głównym `/opt/tomcat` i ma ustawioną powłokę `/bin/false`, aby nikt nie mógł się zalogować na to konto
* uruchamiamy Tomcat jako usługę, dlatego utworzono plik /etc/systemd/system/tomcat.service w którym określamy związane z tym ustawienia