* Nowe gałęzie zawsze tworzymy z gałęzi develop.
* Gałęzie nazywamy tak jak funkcjonalność nad którą pracujemy.
* Migawki tylko kiedy kod się kompiluje i wszystkie testy przechodzą.
* Używamy skryptu w .git/hooks który przerwie migawkę, jeśli powyższe warunki nie są spełnione.
* Migawki nazywamy podając w tytule odpowiedź na pytanie dlaczego coś zmieniamy/dodajemy, a pierwsze zdanie treści ma zawierać rozwinięcie lub dodatkowe informacje.
* Scalanie tylko do developa, tylko i wyłącznie za pomocą "prośby o połączenie"
* Wymagana minimum jedna recenzja innego członka zespołu, niż ten który pracował nad funkcjonalnością, aby scalić do developa.
* Migawki spłaszczamy zależnie od wielkości funkcjonalności, od jednej do pięciu migawek w przypadku bardziej złożonego problemu, którego poszczególne rozwiązania należy umieścić, w miarę możliwości, w osobnych migawkach.
* Scalone gałęzie usuwamy.
* Scalanie mastera tylko i wyłącznie przez "prośbę o połączenie", dodatkowo wymaga recenzji jednej osoby spoza zespołu.

Poniżej link do skryptu pre-commit, który należy umieścić w katalogu .git/hooks/ w katalogu projektu.
https://git.epam.com/Konrad_Kusiak/Scripts/blob/master/hooks-scripts/pre-commit