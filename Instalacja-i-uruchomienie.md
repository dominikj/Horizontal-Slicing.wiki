# Instalacja i uruchomienie managera 
**System operacyjny:** Zasadniczo managera testowałem na Debianie 9 i Ubuntu 16.04, co do Windows to Docker natywnie działa na tym systemie dopiero od wersji 10 x64, na wcześniejszych musiał pracować w linuxowej VM. Reszta przedstawionego poradnika dotyczy Debiana/Ubuntu. 
1. Instalacja dockera wg poradnika: https://docs.docker.com/install/linux/docker-ce/ubuntu/
2. Wykonanie polecenia: ` sudo usermod -aG docker $USER`
3. Instalacja VirtualBoxa: `sudo apt-get install virtualbox`
4. Instalacja Docker Machine wg poradnika: https://docs.docker.com/machine/install-machine/#install-machine-directly
5. Instalacja JVM 8: https://www.digitalocean.com/community/tutorials/how-to-install-java-with-apt-get-on-ubuntu-16-04#installing-the-oracle-jdk
6. Instalacja maven 3: `sudo apt install maven`
7. Manager korzysta z bazy danych mysql. Należy ją postawić wg tutoriala: https://dev.mysql.com/doc/mysql-installation-excerpt/5.5/en/docker-mysql-getting-started.html
8. Następnie należy znaleźć adres IP mostka sieciowego kontenera bazy. 
* Wykonać polecenie `docker network inspect $(docker network list | awk 'NR>1 && $2 ~ bridge {print $1}')`
* W otrzymanych danych w formacie JSON odnaleźć sekcję _Containers_. Powinno się tam znajdować coś w stylu: 
```
     "Containers": {
            "5ae89dcbe146b28d88902f5a126a1b07d96e5953d4ba3abba32bc46e01c8c8d4": {
                "Name": "mysql",
                "EndpointID": "7aed4dfa831382480a4ff62377a87148f04d719d097026dcb0a27ed7668da8e9",
                "MacAddress": "02:42:ac:11:00:02",
                "IPv4Address": "172.17.0.2/16",
                "IPv6Address": ""
            }
        },
```
* Zapamiętać wartość `IPv4Address`
9. Sprawdzić adres ip **hosta fizycznego** dla tego interfesju: `ifconfig docker0`
```
docker0   Link encap:Ethernet  HWaddr 02:42:fb:18:6b:88  
          inet addr:172.17.0.1  Bcast:172.17.255.255  Mask:255.255.0.0
          inet6 addr: fe80::42:fbff:fe18:6b88/64 Scope:Link
          UP BROADCAST RUNNING MULTICAST  MTU:1500  Metric:1
          RX packets:1843 errors:0 dropped:0 overruns:0 frame:0
          TX packets:2021 errors:0 dropped:0 overruns:0 carrier:0
          collisions:0 txqueuelen:0 
          RX bytes:258990 (258.9 KB)  TX bytes:303061 (303.0 KB)
```
Zapamiętać adres dla parametru `inet addr`

10. Po zalogowaniu do bazy: 
* Utworzyć nowy schemat: ` CREATE DATABASE slice_manager_db`
* Utworzyć nowego użytkownika: `CREATE USER '<nazwa_użytkownika>'@'<adres_inet_addr>' IDENTIFIED BY '<hasło>';`
* Nadać mu uprawnienia do schematu: `GRANT ALL PRIVILEGES ON slice_manager_db. * TO '<nazwa_użytkownika>'@'<adres_inet_addr>';`
11. _Instalacja Git jeśli nie jest zainstalowany._
12. Pobranie repo: `git clone https://github.com/dominikj/Horizontal-Slicing.git`
13. Reszta odbywa się w katalogu repo. (`cd Horizontal-Slicing`)
14. Otworzyć `application.properties` w katalogu `manager/src/main/resources/`. Wygląda on tak:
```
spring.jpa.hibernate.ddl-auto=none
mysql.ip=172.17.0.2
spring.datasource.url=jdbc:mysql://${mysql.ip}:3306/slice_manager_db?autoReconnect=true&useSSL=false&allowPublicKeyRetrieval=true
spring.http.encoding.charset=UTF-8
spring.http.encoding.enabled=true
spring.http.encoding.force=true
logging.level.pl.mgr.hs=DEBUG


app.name=Slice manager
app.version=v0.1-demo
scheduler.pool.size=10
daemon.checkingNodesState.rate=60000
daemon.rotateJoinTokens.rate=60000
daemon.downNodes.retentionPeriod=120000
slice.machine.image.boot2Docker.url=/opt/docker-images/boot2docker.iso
slice.interface.physical.internet=wlan0
```
Należy tutaj skonfigurować kilka rzeczy:
* `spring.jpa.hibernate.ddl-auto` - przed pierwszym uruchomieniem należy zmienić wartość na `create`. Spowoduje to że Hibernate sam pozakłada niezbędne tabelki w bazie. Należy pamiętać żeby przed kolejnym restartem aplikacji znów zmienić na `none`, inaczej przy każdym uruchomieniu struktura bazy będzie tworzona od nowa a dane czyszczone.
* `mysql.ip` - tutaj wstawić wartość odczytanego wcześniej `IPv4Address`
* `slice.machine.image.boot2Docker.url` - tutaj jest url do specjalnego zdokeryzowanego obrazu linuxa _Boot2Docker_. Może to być zarówno adres sieciowy jak i na lokalnym dysku. Ja pobrałem na dysk gdyż przy zasobie sieciowym obraz pobierany jest za każdym razem z Internetu przy każdym tworzeniu slice - oszczędza to czas. W moim projekcie wykorzystana została wersja v17.05.0-ce. (https://github.com/boot2docker/boot2docker/releases/download/v17.05.0-ce/boot2docker.iso) 
* `slice.interface.physical.internet` - interfejs sieciowy fizycznego hosta **do którego to podpięta jest sieć w której będą znajdować się urządzenia podłączające się do slice (np. smartfony)** U mnie np. był to wlan0 bo w domu korzystam z WiFi, a moje testowe urządzenia znajdowały się w tej sieci lokalnej. 
15. Otworzyć `pass.properties` znajdujący się w tym samym katalogu, uzupełnić wg podanych tam komentarzy.
17. Wrócić do głównego katalogu repo (`Horizontal-Slicing`)
18. Zbudować aplikację: `mvn clean install`
19. Przejść do katalogu `manager`. Uruchomić managera `mvn spring-boot:run` 
20. Aplikacja dostępna jest z poziomu przeglądarki internetowej: `localhost:8080`
