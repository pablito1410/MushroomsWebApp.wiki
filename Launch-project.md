## Uruchomienie projektu

Zainstalować Node.js:
* [Node](https://nodejs.org/en/)

Zainstalować Mavena w wersji co najmniej 3.1:
* [Maven](https://maven.apache.org/download.cgi)

Poniższe polecenia wykonujemy w konsoli.

* Zainstalować Angulara CLI:
```bash
npm install -g @angular/cli
```

* Projekt kompilujemy i uruchamiamy (polecenia wykonujemy w głównym folderze, gdzie znajduje się projekt):
```bash
mvn clean install
cd backend
mvn spring-boot:run
```