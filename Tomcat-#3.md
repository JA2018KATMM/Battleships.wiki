**1. Co to jest?**

Apache Tomcat – kontener aplikacji webowych (ang. „web container”) rozwijany w ramach projektu Apache. 

**2. Po co to jest?**

Tomcat jako kontener aplikacji jest SERWEREM, który umożliwia uruchamianie aplikacji internetowych w technologiach Java Servlets i Java Server Pages (JSP).

**3. Kluczowe katalogi tomcata**

* `/bin` - uruchomienie, zamknięcie i inne skrypty. Pliki * .sh (dla systemów uniksowych)
*  `/conf` - pliki konfiguracyjne i powiązane definicje DTD. Najważniejszym plikiem tutaj jest plik server.xml. Jest to główny plik konfiguracyjny dla naszego kontenera
* `/logs` - pliki dziennika są tutaj domyślnie
* `/webapps` - tutaj właśnie pojawiają się aplikacje internetowe

**4. Kluczowa terminologia**

**Kontekst** (ang. Context) - w pigułce kontekst to web'owa aplikacja.

**5. Szczegóły konfiguracji**

* w projekcie używamy wersji Apache Tomcat/9.0.13
* na VPSie (Virtual Personal Server) Tomcat zainstalowany jest na ścieżce: `/opt/tomcat`
* ze względów bezpieczeństwa Tomcat powinien być uruchamiany przez użytkownika nieuprzywilejowanego (tzn. nie root) zatem użytkownik "tomcat" jest członkiem grupy "tomcat" z katalogiem głównym `/opt/tomcat` i ma ustawioną powłokę `/bin/false`, aby nikt nie mógł się zalogować na to konto
* uruchamiamy Tomcat jako usługę, dlatego utworzono plik `/etc/systemd/system/tomcat.service` w którym określamy związane z tym ustawienia
* Tomcat używa **portu 8080** do akceptowania konwencjonalnych żądań
* aby móc korzystać z aplikacji internetowej (tzw. menedżera) dostarczanej z Tomcat, dodano login do naszego serwera Tomcat w pliku tomcat-users.xml:
`<user username="..." password="..." roles="manager-gui,admin-gui"/>`
* Domyślnie nowsze wersje Tomcat ograniczają dostęp do aplikacji Manager i Host Manager do połączeń pochodzących z samego serwera. Aby zmienić ograniczenia adresów IP zedytowano poniższe pliki context.xml (patrz zakomentowana część znacznika Context).
`/opt/tomcat/webapps/manager/META-INF/context.xml`
`/opt/tomcat/webapps/host-manager/META-INF/context.xml`