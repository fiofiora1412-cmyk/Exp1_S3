# Bank Batch

Aplicación desarrollada con **Spring Boot y Spring Batch** para la implementación de procesos batch asociados al sistema del Banco XYZ.

El proyecto procesa información proveniente de archivos CSV, aplica reglas de validación y transformación mediante componentes de Spring Batch y persiste los resultados procesados en **PostgreSQL**.

## Objetivo

Implementar tres procesos batch:

1. Procesamiento de transacciones diarias.
2. Cálculo de intereses mensuales.
3. Procesamiento de cuentas/estados de cuenta anuales.

La solución utiliza `Job`, `Step`, `ItemReader`, `ItemProcessor` e `ItemWriter`, separando lectura, procesamiento y persistencia.

## Tecnologías utilizadas

| Tecnología | Uso |
|---|---|
| Java 21 | Entorno utilizado en las ejecuciones |
| Spring Boot 4.0.8 | Framework base utilizado en el proyecto |
| Spring Batch | Implementación de los procesos batch |
| Maven | Compilación y ejecución |
| PostgreSQL | Persistencia de datos |
| Spring JDBC / JdbcTemplate | Escritura de resultados |
| CSV | Fuente de datos |

> Las ejecuciones documentadas muestran **Spring Boot 4.0.8** y **Java 21.0.10**.

## Arquitectura general

```text
CSV
 ↓
ItemReader
 ↓
ItemProcessor
 ↓
ItemWriter
 ↓
PostgreSQL
```

## Archivos de entrada

Los archivos CSV utilizados por los procesos se encuentran dentro de `src/main/resources/`.

- `transacciones.csv`: datos del proceso de transacciones diarias.
- `intereses.csv`: datos utilizados para el cálculo de intereses.
- `cuentas_anuales.csv`: movimientos utilizados para el procesamiento de estados de cuenta anuales.

Los CSV contienen datos anómalos, como valores vacíos o nulos, formatos de fecha diferentes, montos negativos o ausentes y otros registros que requieren validación. Los archivos fuente no se modifican para corregir estas anomalías.

# Jobs implementados

## 1. Procesamiento de transacciones diarias

**Job:** `procesarTransaccionesJob`

**Step:** `procesarTransaccionesStep`

```text
transacciones.csv
       ↓
   ItemReader
       ↓
  ItemProcessor
       ↓
   ItemWriter
       ↓
transacciones_procesadas
```

El Job lee las transacciones, aplica las validaciones y transformaciones correspondientes y persiste los resultados válidos en PostgreSQL, en `transacciones_procesadas`.

## 2. Cálculo de intereses mensuales

**Job:** `calcularInteresesJob`

**Step:** `calcularInteresesStep`

```text
intereses.csv
       ↓
   ItemReader
       ↓
  ItemProcessor
       ↓
   ItemWriter
       ↓
cuentas_intereses
```

El Job procesa los datos de intereses, aplica las reglas de negocio y persiste los resultados en `cuentas_intereses`.

## 3. Procesamiento de cuentas anuales

**Job:** `procesarCuentasAnualesJob`

**Step:** `procesarCuentasAnualesStep`

```text
cuentas_anuales.csv
       ↓
   ItemReader
       ↓
  ItemProcessor
       ↓
   ItemWriter
       ↓
estados_cuenta
```

El archivo `cuentas_anuales.csv` contiene **1000 registros de datos**, además del encabezado.

### ItemReader

El lector convierte:

- `cuenta_id` → `Integer`
- `fecha` → `LocalDate`
- `transaccion` → `String`
- `monto` → `BigDecimal`
- `descripcion` → `String`

Contempla los formatos:

```text
dd-MM-yyyy
dd/MM/yyyy
yyyy/MM/dd
yyyy-MM-dd
```

Las conversiones numéricas se realizan de forma segura. Los valores vacíos o inválidos pueden quedar como `null` para ser tratados posteriormente.

### ItemProcessor

Se validan los campos obligatorios:

- `cuenta_id`
- `fecha`
- `monto`
- `transaccion`

Se aceptan las transacciones:

```text
deposito
retiro
compra
```

Los registros que no cumplen las condiciones son filtrados mediante `return null`. La transacción se normaliza a minúsculas y la descripción se limpia de espacios innecesarios.

### ItemWriter

El `ItemWriter` utiliza `JdbcTemplate` para insertar los registros procesados en PostgreSQL, en:

```text
estados_cuenta
```

La descripción puede persistirse como `NULL` cuando el campo de origen está vacío.

### Persistencia y evidencia

La persistencia fue comprobada mediante consultas SQL en PostgreSQL. Se verificó que los **1000 registros de entrada quedaron registrados en `estados_cuenta`**.

La ejecución también fue comprobada mediante los logs:

```text
Job: [SimpleJob: [name=procesarCuentasAnualesJob]]
Step: [procesarCuentasAnualesStep]
status: [COMPLETED]
BUILD SUCCESS
```

# Tolerancia a fallos y tratamiento de datos inválidos

El proyecto contempla tolerancia a fallos mediante **validación y filtrado de registros inválidos en el `ItemProcessor`**.

Cuando un registro presenta un campo obligatorio ausente, inválido o una transacción no permitida, el procesador devuelve:

```java
return null;
```

En Spring Batch, el elemento es filtrado y no se envía al `ItemWriter`.

No se implementó `retry`, debido a que los archivos CSV utilizados contienen **datos estáticos** y no existe una condición transitoria que justifique reintentar el mismo registro.

## Manejo de anomalías

Los CSV contienen, entre otros:

- campos vacíos o nulos;
- fechas en formatos diferentes;
- montos negativos;
- montos ausentes;
- tipos de transacción no válidos;
- datos que no cumplen las reglas de validación.

Estas condiciones se manejan durante la lectura y el procesamiento, sin modificar los archivos fuente.

# Base de datos

La aplicación utiliza PostgreSQL para almacenar los resultados de los procesos y los metadatos de ejecución de Spring Batch.

Tablas principales:

```text
transacciones_procesadas
cuentas_intereses
estados_cuenta
```

## Configuración

La conexión a PostgreSQL se configura en:

```text
src/main/resources/application.properties
```

Los datos sensibles de conexión deben mantenerse fuera de este README.

# Compilación

```powershell
.\mvnw.cmd clean compile
```

Una compilación correcta debe finalizar con:

```text
BUILD SUCCESS
```

# Ejecución

### Job 1

```powershell
.\mvnw.cmd spring-boot:run "-Dspring-boot.run.arguments=--spring.batch.job.name=procesarTransaccionesJob run.id=1"
```

### Job 2

```powershell
.\mvnw.cmd spring-boot:run "-Dspring-boot.run.arguments=--spring.batch.job.name=calcularInteresesJob run.id=1"
```

### Job 3

```powershell
.\mvnw.cmd spring-boot:run "-Dspring-boot.run.arguments=--spring.batch.job.name=procesarCuentasAnualesJob run.id=1"
```

Durante las pruebas se utilizaron distintos valores de `run.id` para crear ejecuciones identificables en los metadatos de Spring Batch.

# Verificación de resultados

La validación se realizó en dos niveles:

1. **Logs de ejecución:** se comprobó que los Jobs y Steps finalizaran con `COMPLETED` y que Maven mostrara `BUILD SUCCESS`.
2. **PostgreSQL:** se ejecutaron consultas sobre las tablas de resultados para comprobar la persistencia.

Para el Job 3 se comprobó específicamente la persistencia de los **1000 registros** de `cuentas_anuales.csv` en `estados_cuenta`.

# Conclusión

La implementación utiliza el flujo:

```text
ItemReader → ItemProcessor → ItemWriter
```

para los tres procesos definidos.

Los Jobs fueron ejecutados correctamente, sus resultados fueron persistidos en PostgreSQL y se realizaron consultas para verificar la información almacenada.

El tratamiento de datos anómalos se realiza durante el procesamiento mediante validaciones y filtrado, manteniendo los CSV originales sin modificaciones.

## Autor

**Nombre:** Bastián Conejeros

**Asignatura:** Desarrollo Backend III — PBY2203
