# Automatización de Flujo de Compra en SauceDemo

Este proyecto automatiza el flujo de compra en https://www.saucedemo.com/ usando Serenity BDD, Screenplay y Cucumber.

## Requisitos
- Java 17+
- Maven 3.6+
- Navegador Chrome (o configura webdriver en serenity.conf)

## Instrucciones de Ejecución
1. Clona el repositorio o copia los archivos.
2. En la raíz del proyecto, ejecuta: `mvn clean install` para instalar dependencias.
3. Ejecuta las pruebas: `mvn clean verify`.
   - Esto corre el escenario de Cucumber y genera el reporte de Serenity en `target/site/serenity/index.html`.
4. Abre el reporte HTML en un navegador para ver los resultados (incluye capturas de pantalla y logs).
5. Para PDF: Usa una herramienta como Chrome's "Print to PDF" en el index.html, o adjunta el HTML directamente.

## Notas
- Credenciales: Usa "standard_user" / "secret_sauce".
- Producto: "Sauce Labs Backpack".
- Datos de checkout: First Name: "John", Last Name: "Doe", Zip: "12345".
- El reporte de Serenity valida que las pruebas pasen sin errores.
