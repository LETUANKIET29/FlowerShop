# FlowerShop

A Java Servlet/JSP learning project for an online ornamental-plant shop. It contains customer catalog, shopping-cart and ordering screens together with administration screens for accounts, plants, categories and orders.

## Technology

- Java 8 source/target; Java EE 7 Web Profile; JSP, JSTL and Servlets.
- NetBeans project, Ant build and an Apache Tomcat server configuration.
- Microsoft SQL Server/JDBC; `flowershop.sql` is the tracked database setup script.

## Project layout

- `src/java/`: servlets, DAOs, DTOs and database utilities.
- `web/`: JSP pages, styles, images and deployment descriptor.
- `nbproject/` and `build.xml`: NetBeans/Ant configuration.
- `lib/`: legacy libraries.
- `build/`: previously generated files; not proof of a fresh successful build.

## Local development

1. Open the project in a compatible NetBeans installation equipped with JDK 8, Ant and a Tomcat server using the `javax.servlet` API.
2. Review the database setup script before using it in a new local test database. Configure development-only connections and credentials; do not execute existing database scripts on a live server.
3. Resolve server and library references; use the NetBeans Clean and Build action or `ant -f build.xml` to generate a WAR. Deploy only to an isolated development instance.

## Validation and status

Source inspection and XML parsing completed on 2027-01-01 (`build.xml`, NetBeans project, web deployment descriptor). All 39 Java source files compiled successfully with Temurin JDK 17, `javac --release 8 -proc:none` and verified Java EE dependencies from Maven Central. This validates Java compilation only. A fresh WAR build and application test were not performed because the required NetBeans/Tomcat runtime and database fixture are unavailable. No database or mail operation was run. This is a legacy coursework project.
