# AGENTS.md – Java 21 + Spring Boot 4 + Vaadin 25

## Projektübersicht & Arbeitsweise
- **Ziel**: Entwicklung einer Webanwendung auf Basis von **Java 21**, **Spring Boot 4.x** und **Vaadin 25** (Vaadin Flow).
- **Sauberes Repository**: Keine externen Dokumentationsdateien oder temporären LLM-Artefakte in das Projektverzeichnis kopieren.
- **Abhängigkeiten**: Neue Maven- oder npm-Abhängigkeiten nur nach Rücksprache hinzufügen.

---

## Technologie-Stack & Build-Befehle
- **Java**: 21 (LTS)
- **Backend**: Spring Boot 4.x, Spring Data JPA, Flyway
- **Frontend**: Vaadin 25 (Flow, Lumo Theme)
- **Datenbank**: Oracle (Produktion), H2 In-Memory (Tests & `localdev`)
- **Tests**: JUnit 5, Vaadin TestBench

### Build- und Testbefehle
- **Kompilieren**: `./mvnw test-compile` (unter Windows `cmd`/PowerShell: `mvnw.cmd test-compile`)
- **Unit-Tests ausführen**: `./mvnw test` (unter Windows: `mvnw.cmd test`)
- **Integrationstests ausführen**: `./mvnw verify -Pit` (unter Windows: `mvnw.cmd verify -Pit`)

Nach jeder relevanten Code-Änderung mindestens `./mvnw test` bzw. `mvnw.cmd test` ausführen, um Kompilierbarkeit und Tests zu prüfen.

---

## Projektstruktur
Basis-Package: `de.nrw.tasklist`

```text
project-root/
├── AGENTS.md
├── mvnw
├── mvnw.cmd
├── pom.xml
├── src/
│   ├── main/
│   │   ├── frontend/                  # Vaadin 25 Frontend-Ressourcen & CSS
│   │   ├── java/de/nrw/tasklist/
│   │   │   ├── Application.java       # Spring Boot Einstiegspunkt
│   │   │   ├── config/                # Spring- & Security-Konfiguration
│   │   │   ├── data/
│   │   │   │   ├── entities/          # JPA-Entities
│   │   │   │   └── repositories/      # Spring Data JPA Repositories
│   │   │   ├── services/              # Geschäftslogik & Transaktionsgrenzen
│   │   │   ├── components/            # Wiederverwendbare Vaadin-UI-Komponenten
│   │   │   └── views/                 # Vaadin-Views (@Route)
│   │   └── resources/
│   │       ├── db/migration/          # Flyway SQL-Migrationen
│   │       ├── application.properties
│   │       └── application-localdev.properties
│   └── test/
│       └── java/de/nrw/tasklist/      # Unit- (*Test.java) und Integrationstests (*IT.java)
└── README.md