# EANlookupboot — Spring Boot product lookup with Open Food Facts

EANlookupboot is a legacy Java application prototype that explores product information retrieval from the Open Food Facts API and persistence of product records through Spring Data JPA. It combines a Spring Boot REST backend with a small AngularJS catalogue interface.

The repository is useful as a learning example for developers exploring **Spring Boot REST APIs, barcode-oriented product data, Open Food Facts, JPA repositories and AngularJS**. It is an older prototype, not a current production-ready barcode lookup service.

## Technology stack

- Java 8
- Spring Boot 1.4.2.RELEASE
- Spring Web, Spring Data JPA and Spring Data REST
- MySQL JDBC driver
- Maven
- AngularJS and UI-Router for the static frontend
- Open Food Facts API (https://world.openfoodfacts.org/)

## Implemented backend routes

| Method | Route | Current behavior |
|---|---|---|
| GET | /test | Returns a simple test response |
| GET | /produits?page={page}&size={size} | Returns a paginated product page from the JPA repository |
| GET | /produits/{id} | Retrieves a product by its database ID |
| POST | /produits | Persists a product supplied as JSON |
| PUT | /produits/{id} | Updates a product using the supplied JSON body and path ID |
| DELETE | /produits/{id} | Deletes a product by database ID |
| GET | /lookupByFileData?file={path} | Reads product codes from a local text file and queries Open Food Facts for each code |

The source contains commented-out name/description search methods and older frontend calls to those routes. They are not listed as active backend endpoints. The product entity currently exposes code, product_name, status and status_verbose; an explicit EAN-13 field is commented out in the entity source.

## Frontend

The AngularJS interface is under src/main/resources/static/ and defines the home, chercher and newProduit UI-Router views. It includes a catalogue shell and product form/search controllers. Some calls in the legacy JavaScript target lookup routes that are currently commented out in the backend, so frontend/backend compatibility should be reviewed before use.

## Configuration and local setup

The datasource is configured in src/main/resources/application.properties for a local MySQL database named productDB on port 3307. Configure a dedicated local database user and password before running the application; do not expose credentials in source control.

Build with Maven:

```bash
./mvnw test
./mvnw package
./mvnw spring-boot:run
```

The application needs a compatible MySQL instance and network access to Open Food Facts for the external lookup workflow. The exact runtime behavior has not been validated against current versions of those services.

## Maintenance status and limitations

This project uses Spring Boot 1.4.2 and older Spring Data APIs, including PageRequest and findOne. Treat it as a historical learning prototype. Upgrade and security-review dependencies, database settings, file-path handling and external API integration before deploying it or exposing it to untrusted users.

## Related resources

- [Open Food Facts API documentation](https://openfoodfacts.github.io/openfoodfacts-server/api/)
- [Spring Boot documentation](https://docs.spring.io/spring-boot/)
- [Spring Data JPA documentation](https://docs.spring.io/spring-data/jpa/reference/)

<!-- search-discovery-summary -->
