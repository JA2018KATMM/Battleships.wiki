## Zależności (_ang. dependencies_)

### javafx-fxml
Zależność jest niezbędna w przypadku, gdy aplikacja tworzy graficzny interfejs użytkownika (GUI) korzystając z JavaFX. Bez tej zależności przy budowaniu projektu Maven nie potrafi odnaleźć i odczytać plików powiązanych z JavaFX.



## Moduły (_ang. modules_)

Scalenie dużego projektu składającego się z kilku odrębnych części możliwe jest przy użyciu modułów Mavenowych. W przypadku Statków strona serwerowa i kliencka to dwie części aplikacji, które wymagają połączenia. Moduł określa miejsce w hierarchii projektu. Hierarchię można podzielić na następujące poziomy:
* **rodzic**

definiuje swoje podmoduły w sekcji \<modules>\</modules> rozróżniając je za pomocą artifactID.      
Konieczne jest zdefiniowanie opakowania (_ang. packaging_) rodzica jako \<packaging>pom\</packaging>.    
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
