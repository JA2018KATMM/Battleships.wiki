# Zależności (_ang. dependencies_)

### javafx-fxml
Niezbędna w przypadku, gdy aplikacja tworzy graficzny interfejs użytkownika (GUI) korzystając z JavaFX. Bez tej zależności przy budowaniu projektu Maven nie potrafi odnaleźć i odczytać plików powiązanych z JavaFX.

### testng
Framework do pisania testów kodu napisanego w Javie. Dołączenie tej zależności do poma umożliwia korzystanie z TestNG bez konieczności pobierania pliku jar z tym frameworkiem.

### test-data-supplier
Owijka na obiekt pakietu TestNG - Data Provider. Ułatwia dostarczenie danych testowych do testów kodu. Umożliwia korzystanie ze strumieni i zaawansowanych kolekcji jak mapy do manipulowania danymi.

# Wtyczki (_ang. plugins_)

### jacoco-maven-plugin
Wtyczka umożliwiająca analizę kodu pod względem stopnia pokrycia testami automatycznymi. Cel, który używamy w projekcie to check. Sprawdza, czy pokrycie kodu testami jest większe niż założona minimalna wartość (ang. *minimum coveredratio*). Jacoco pozwala na określenie pakietów, które mają być wykluczone z analizy (ang. *exclude*).

## statyczna analiza kodu     
metoda odrobaczania (ang. *debugging*) poprzez automatyczne sprawdzanie kodu źródłowego lub kodu skompilowanego zanim program zostanie uruchomiony.
### maven-checkstyle-plugin
narzędzie do statycznej analizy kodu źródłowego pod kątem zgodności kodu z konwencją. W przypadku naszego projektu korzystamy z konwencji z googlowskej. Nie znajduje robaków, tylko naruszenia używanej konwencji, np.:
* brakujący/niepoprawny javadoc
* ilość spacji
* umiejscowienie nawiasów okrągłych/kwadratowych
* długość linii
* konwencje dotyczące nazewnictwa

### spotbugs-maven-plugin
Spadkobierca FindBugs. Główny powód zmiany nazwy projektu: marka FindBugs należała do uniwersytetu w Maryland, który sprawował też nad nim pieczę. Spotbugs jest rozwijany przez społeczność jako niezależne oprogramowanie, rozwój FindBugs został zarzucony dwa lata temu. Narzędzie do statycznej analizy kodu bajtowego pod kątem potencjalnych problemów, możliwych robaków(ang. *bugs*), nieużywanego, nieoptymalnego lub zduplikowanego kodu, zbyt skomplikowanych wyrażeń. 

### maven-enforcer-plugin
Zapewnia kontrolę nad wersjami używanego oprogramowania - wtyczek, Mavena czy JDK. W ciele wtyczki definiowana jest minimalna wersja danego oprogramowania, np. 

               <plugin>
                <groupId>org.apache.maven.plugins</groupId>
                <artifactId>maven-enforcer-plugin</artifactId>
                <version>${version.plugin.maven.enforcer}</version>
                <executions>
                    <execution>
                        <id>enforce-maven</id>
                        <goals>
                            <goal>enforce</goal>
                        </goals>
                        <configuration>
                            <rules>
                                <requireMavenVersion>
                                    <version>${version.maven}</version>
                                </requireMavenVersion>
                            </rules>
                        </configuration>
                    </execution>
                </executions>
            </plugin>

Przykład użycia enforcera do kontroli wersji mavenowych wtyczek pokazany jest [tutaj](https://maven.apache.org/enforcer/enforcer-rules/requirePluginVersions.html).        
Jeśli wersja użyta w projekcie jest niższa niż wymagana, budowanie projektu nie kończy się sukcesem i informacja o naturze błędu wyświetlana jest użytkownikowi.

### maven-compiler-plugin
Wtyczka odpowiadająca za kompilację kodu. Uruchamiana jest przez Maven w trakcie budowania projektu niezależnie od tego, czy zostanie dodana do poma, czy nie. Dodanie tej wtyczki do poma ma sens, gdy potrzebna jest zmiana:
* kompilatora kodu - domyślnie używany jest javax.tools.JavaCompiler
* wersji JDK (_Java Development Kit_) źródła (_ang. source_) lub celu (_ang. target_) - domyślna wersja to JDK 1.6

### maven-shade-plugin
Pozwala na wygenerowanie über-jara (synonimy: fat jar, shadow jar).  Jest to archiwum języka Java specjalnego typu - zawiera pakiety projektu i zależności, dzięki czemu można go samodzielnie odpalić na każdym komputerze z wirtualną maszyną Javy. Wygenerowany plik wykonywalny ma rozszerzenie .jar, a uruchomienie następuje poprzez komendę java -jar nazwaPliku.jar lub poprzez dwukrotne kliknięcie myszką na ikonę pliku. 


# Moduły (_ang. modules_)

Scalenie dużego projektu składającego się z kilku odrębnych części możliwe jest przy użyciu modułów Mavenowych. W przypadku Statków strona serwerowa i kliencka to dwie części aplikacji, które wymagają połączenia. Moduł określa miejsce w hierarchii projektu. Hierarchię można podzielić na następujące poziomy:
* **rodzic**

definiuje swoje podmoduły w sekcji \<modules>\</modules> rozróżniając je za pomocą artifactID.
Domyślnym opakowaniem w Mavenie jest jar, dlatego konieczne jest zdefiniowanie opakowania (_ang. packaging_) rodzica jako \<packaging>pom\</packaging>. Oznacza to, że dany moduł będzie jedynie kontenerem submodułów i nie zostanie spakowany do jar'a.  
Wycinek poma (_project object model_) rodzica z projektu Statki:        

    <groupId>academy.konrad.group</groupId>
    <artifactId>battleships</artifactId>
    <version>0.1</version>
    <packaging>pom</packaging>
    <modules>
        <module>server</module>
        <module>client</module>
    </modules>

* **podmoduł**

nie musi posiadać swoich koordynatów mavenowych(_groupID, artifactID, version_), lecz rodzica w sekcji \<parent>\</parent>. Wyjątkiem jest tutaj artifactID, które musi być dla podmodułu zdefiniowane niezależnie. Wersja pomodułu może się różnić od wersji rodzica.      
Wycinek poma podmodułu z projektu Statki:     

    <parent>
       <groupId>academy.konrad.group</groupId>
       <artifactId>battleships</artifactId>
       <version>0.1</version>
    </parent>
    <artifactId>client</artifactId>
</project>
