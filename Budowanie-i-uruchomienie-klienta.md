# Budowanie i uruchomienie klienta
1. Zakładam że Docker, JVM 8, Git i maven są już zainstalowane, a repo pobrane.
2. w katalogu repo przejść na gałąź klienta: `git checkout remotes/origin/client`
3. Zbudować aplikację: `mvn clean install -Passembly`
4. Przejść do folderu `client-cli/target`
5. Uruchomić klienta: ` java -jar client-cli-0.0.1-SNAPSHOT.jar`