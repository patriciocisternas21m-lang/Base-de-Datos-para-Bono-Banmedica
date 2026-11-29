# Sistema de Gestión y Reporte de Bonos Médicos (Banmédica)

Proyecto de base de datos relacional desarrollado para **Oracle Database / Oracle SQL Developer** que modela la emisión y detalle de bonos de atención médica de una institución de salud previsional (Isapre Banmédica). El script abarca la definición de estructuras (DDL), la inserción de datos de muestreo (DML) y un proceso de consolidación hacia una tabla de reportes (`REPORTE`) aplicando reglas de transformación de negocio.

## Tecnologías Utilizadas

* **Motor de Base de Datos:** Oracle Database
* **Entorno de Desarrollo:** Oracle SQL Developer
* **Lenguaje:** SQL (DDL, DML, funciones de cadena, fecha, agregación y lógica condicional)

---

## Estructura del Modelo de Datos

El esquema operacional consta de **6 tablas relacionales** normalizadas y **1 tabla de reporte consolidado**:

| Tabla | Tipo | Clave Primaria (PK) | Claves Foráneas (FK) | Descripción y Volumen de Muestra |
| :--- | :--- | :--- | :--- | :--- |
| `PRESTADOR` | Catálogo | `Rut_prestador` | — | Clínicas, hospitales y laboratorios en convenio (10 registros). |
| `PRESTACION` | Catálogo | `cod_prestacion` | — | Consultas médicas, exámenes de laboratorio e imagenología (10 registros). |
| `BENEFICIARIO` | Entidad | `Rut_beneficiario` | — | Pacientes beneficiarios y su vínculo con el `Rut_cotizante` titular (10 registros). |
| `TARIFA_PRESTACION` | Intermedia | `Rut_prestador`, `cod_prestacion` | `Rut_prestador`, `cod_prestacion` | Arancel o precio pactado por prestación según cada prestador (20 registros). |
| `BONO` | Transaccional | `correlativo_bono` | `Rut_beneficiario`, `Rut_Prestador` | Cabecera de bonos emitidos con plan, fecha, modalidad y sucursal (10 registros). |
| `DETALLE_BONO` | Transaccional | `correlativo_bono`, `cod_prestacion` | `correlativo_bono`, `cod_prestacion` | Desglose de prestaciones, valor total, bonificación y cantidades por bono (20 registros). |
| `REPORTE` | Reporte / ETL | — | — | Tabla consolidada generada mediante `INSERT INTO ... SELECT` (10 registros). |

---

## Requerimientos y Reglas de Transformación (`REPORTE`)

Para poblar la tabla `REPORTE` desde el sistema transaccional (`BONO`, `BENEFICIARIO` y `DETALLE_BONO`), el script ejecuta las siguientes reglas de negocio directamente en SQL:

1. **Identificación del Bono (`NRO_BONO`):** Traspaso directo del identificador único `correlativo_bono`.
2. **Separación de RUT y Dígito Verificador (`RUT`, `DIGITO_VERIFICADOR`):** Mediante las funciones `SUBSTR` e `INSTR`, se divide el identificador nacional (`Rut_beneficiario`) tomando el guion (`-`) como delimitador:
   * `RUT`: Cuerpo numérico previo al guion.
   * `DIGITO_VERIFICADOR`: Carácter posterior al guion.
3. **Normalización de Nombre Completo (`NOMBRE`):** Concatenación ordenada de `Primer_Nombre`, `Segundo_Nombre`, `Primer_Apellido` y `Segundo_Apellido` separados por espacios.
4. **Generación de Correo Corporativo (`EMAIL`):** Construcción automática en minúsculas (`LOWER`) combinando la inicial del primer nombre, un punto, el primer apellido y el dominio `@oracle.com` (formato: `inicial.apellido@oracle.com`).
5. **Extracción del Año de Emisión (`ANNO_BONO`):** Obtención del año calendario a partir de `Fecha_emision` usando `EXTRACT(YEAR FROM ...)`.
6. **Categorización de Volumen de Prestaciones (`CANTIDAD`):** Agrupación por bono (`GROUP BY`) y suma de prestaciones (`SUM(cantidad_prestaciones)`) traducida a etiquetas textuales mediante `CASE`:
   * `1` → `'UNO'`
   * `2` → `'DOS'`
   * `3` → `'TRES'`
   * Mayor a `3` → `'MÁS DE TRES'`
7. **Confirmación Transaccional:** Persistencia de los registros cargados mediante `COMMIT`.

---

## Vista Previa de Resultados (`REPORTE`)

Al ejecutar el script completo sobre el set de datos de prueba, la tabla `REPORTE` produce la siguiente salida consolidada:

| NRO_BONO | RUT | DIGITO_VERIFICADOR | NOMBRE | EMAIL | ANNO_BONO | CANTIDAD |
| :---: | :---: | :---: | :--- | :--- | :---: | :--- |
| 80501 | 15123456 | 7 | Carlos Luis Guzman Farias | c.guzman@oracle.com | 2026 | MÁS DE TRES |
| 80502 | 17345678 | 9 | Miguel Angel Rios Tapia | m.rios@oracle.com | 2026 | DOS |
| 80503 | 18456789 | 0 | Valeria Paz Campos Lagos | v.campos@oracle.com | 2026 | DOS |
| 80504 | 19567890 | 1 | Diego Alonso Reyes Molina | d.reyes@oracle.com | 2026 | DOS |
| 80505 | 20678901 | 2 | Camila Fernanda Osorio Salinas | c.osorio@oracle.com | 2026 | DOS |
| 80506 | 21789012 | 3 | Felipe Ignacio Vargas Rojas | f.vargas@oracle.com | 2026 | DOS |
| 80507 | 22890123 | 4 | Natalia Belen Cordero Pinto | n.cordero@oracle.com | 2026 | DOS |
| 80508 | 23901234 | 5 | Matias Nicolas Vergara Araya | m.vergara@oracle.com | 2026 | UNO |
| 80509 | 24012345 | 6 | Daniela Alejandra Poblete Rivas | d.poblete@oracle.com | 2026 | UNO |
| 80510 | 16234567 | 8 | Laura Andrea Guzman Soto | l.guzman@oracle.com | 2026 | UNO |

---

## Cómo Ejecutar el Script

1. Abrir **Oracle SQL Developer** y conectarse a una instancia o esquema de usuario con permisos de creación de tablas (`CREATE TABLE`).
2. Traspasar el code dentro del archivo `Bono Banmedica.txt` a un archivo `.sql` en una hoja de trabajo SQL (*SQL Worksheet*).
3. Ejecutar el script completo como script (`F5`) para crear las tablas, poblar los registros de muestreo y generar la tabla `REPORTE`.
4. Verificar la carga ejecutando:
   ```sql
   SELECT * FROM REPORTE ORDER BY NRO_BONO;

---

## Autores

* **Patricio Cisternas**
* **Benjamin Soto**
* **Diego Valenzuela**


