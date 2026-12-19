# Urban Grocers | API Testing con Postman

## Descripción del proyecto

Este proyecto tiene como objetivo evaluar la funcionalidad de la API REST de Urban Grocers, una aplicación destinada a la gestión de productos, kits y servicios de entrega.

Mediante el diseño y la ejecución de pruebas manuales de API, se verificó el comportamiento de diferentes endpoints, validando las respuestas del servidor, las reglas de negocio y el manejo de datos válidos e inválidos, de acuerdo con los requisitos funcionales establecidos.

## Objetivos del proyecto

- Validar el funcionamiento de los endpoints de la API REST.
- Verificar los códigos de estado HTTP y los cuerpos de respuesta.
- Comprobar el cumplimiento de las reglas de negocio.
- Evaluar el comportamiento del sistema ante datos válidos e inválidos.
- Identificar y documentar defectos.
- Diseñar pruebas que permitan reproducir los escenarios evaluados.

## Alcance de las pruebas

- Gestión de productos dentro de los kits.
- Validación del límite de productos únicos por kit.
- Validación de identificadores de productos y kits.
- Verificación de las condiciones de los servicios de entrega.
- Validación de parámetros relacionados con horarios, cantidades y peso de los productos.
- Manejo de errores y validación de respuestas del servidor.

## Tecnologías y herramientas utilizadas

| Herramienta | Aplicación |
|---|---|
| Postman | Diseño y ejecución de solicitudes HTTP. |
| API REST | Validación de servicios y endpoints. |
| JSON | Estructuración de solicitudes y respuestas. |
| ApiDoc | Consulta de la documentación de la API. |
| Jira | Documentación y seguimiento de defectos. |
| Excel | Diseño de casos de prueba y registro de resultados. |
| Git | Control de versiones. |
| GitHub | Almacenamiento y documentación del proyecto. |

## Técnicas de diseño de pruebas

- Partición de clases de equivalencia.
- Análisis de valores límite.
- Pruebas positivas y negativas.
- Pruebas funcionales.
- Validación de reglas de negocio.
- Validación de códigos de estado HTTP.

## Estructura del repositorio

- `Proyecto Sprint 4.postman_collection.json`: colección de solicitudes HTTP utilizadas durante las pruebas.
- `README.md`: documentación general e instrucciones de ejecución del proyecto.

## Instrucciones para ejecutar las pruebas

1. Descargar o clonar este repositorio de GitHub.
2. Abrir la aplicación Postman.
3. Seleccionar la opción **Import**.
4. Importar el archivo `Proyecto Sprint 4.postman_collection.json`.
5. Configurar la URL base del servidor de pruebas y las variables necesarias, según corresponda.
6. Seleccionar la solicitud HTTP que se desea ejecutar.
7. Presionar el botón **Send**.
8. Verificar el código de estado HTTP y el contenido de la respuesta.
9. Comparar los resultados obtenidos con los resultados esperados.

**Nota:** Para reproducir las pruebas es necesario disponer de acceso a un servidor activo de Urban Grocers.

## Competencias desarrolladas

- Análisis de requisitos funcionales.
- Interpretación de documentación de API.
- Diseño y ejecución de pruebas de software.
- Validación de solicitudes y respuestas HTTP.
- Identificación y documentación de defectos.
- Pensamiento analítico y atención al detalle.

## Conclusiones

El desarrollo de este proyecto permitió aplicar técnicas de aseguramiento de calidad en servicios API REST, evaluando el comportamiento del sistema mediante diferentes escenarios de prueba y fortaleciendo las competencias relacionadas con la validación funcional, el análisis de respuestas y la identificación de defectos.

## Autor

**Alexis Misael Quiroz Rodríguez**

QA Engineer | Manual Testing | API Testing | Postman

Proyecto desarrollado como parte del programa de formación de QA Engineer de TripleTen.