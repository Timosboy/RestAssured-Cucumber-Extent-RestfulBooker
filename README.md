# Restful-Booker — Rest Assured + JUnit + Cucumber + Extent

## Requisitos

- Java 17 o 21
- Maven 3.9+
- IntelliJ IDEA (recomendado)

## Cómo ejecutar

```bash
mvn clean test
```

## Reportes

- `target/extent/html/index.html`
- `target/extent/spark/index.html`
- `target/extent/pdf/extent.pdf`

## Estructura breve

- `src/test/java/steps/` — Step Definitions
- `src/test/java/hooks/` — Hooks
- `src/test/java/runners/` — Runner(s)
- `src/test/java/support/` — Utils/payloads
- `src/test/resources/features/` — Features Gherkin
- `src/test/resources/extent.properties` — Config de reportes
