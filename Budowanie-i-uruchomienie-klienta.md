# Budowanie i uruchomienie klienta
1. Zakładam że Docker, JVM 8, Git i maven są już zainstalowane, a repo pobrane.
2. W katalogu repo (będąc na gałęzi `master`) przejść do folderu `docker-integration-utils`
3. Zbudować poleceniem: `mvn clean install`
4. w katalogu repo przejść na gałąź klienta: `git checkout remotes/origin/client`
5. Zbudować aplikację: `mvn clean install -Passembly`
6. Przejść do folderu `client-cli/target`
7. Uruchomić klienta: ` java -jar client-cli-0.0.1-SNAPSHOT.jar`

_Punkty 2-3 trzeba wykonać tylko za pierwszym razem i gdy wprowadza się modyfikacje w module utils_