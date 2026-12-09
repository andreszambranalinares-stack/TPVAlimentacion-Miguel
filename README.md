# Alimentación Miguel: TPV e inventario

Punto de venta e inventario para una tienda de alimentación de barrio: productos con código de barras, pantalla de caja para teclado y lector, control de stock con trazabilidad e informes.

Estado: en desarrollo. El lector de códigos de barras y la impresora de tickets todavía no se han probado con hardware real, solo en el navegador.

## Estructura

```text
backend/    Java 21 y Spring Boot 3 (Web, Data JPA, Validation, Flyway, springdoc)
frontend/   React 18, Vite, TypeScript y Tailwind CSS
```

## Instalación en el ordenador de la tienda

El PC solo necesita Java 21 o posterior y PostgreSQL. No necesita Node, porque la pantalla va compilada dentro del programa.

1. Instalar [Java 21 (Temurin)](https://adoptium.net) y [PostgreSQL](https://www.postgresql.org/download/). Hay que anotar la contraseña del usuario `postgres`, que pedirá el paso siguiente.
2. Ejecutar `preparar-pc` (`.bat` en Windows, `.command` en macOS) una sola vez. Comprueba Java, crea la base de datos, compila el programa en `tpv.jar` y crea los accesos directos del escritorio.
3. Desde entonces se usan `arrancar-tpv` y `parar-tpv`.

| Script | Función |
| --- | --- |
| `preparar-pc` | Preparación inicial. Si falta algo, indica qué descargar. |
| `arrancar-tpv` | Arranca PostgreSQL y el programa, espera a que responda y abre el navegador. |
| `parar-tpv` | Cierra el programa y hace antes una copia de seguridad automática. |
| `copia-seguridad` | Copia manual en `copias/tpv_<fecha>.sql`. Descarta las de más de 60 días. |
| `copia-seguridad-automatica` | Versión silenciosa que usa `parar-tpv`. |
| `crear-accesos-directos.bat` | Recrea los accesos directos en Windows. |

Cada arranque, cierre y copia queda anotado con fecha y hora en `.registros/actividad.log`.

### Antes de abrir la tienda

1. Cambiar las contraseñas por defecto (`admin/admin123` y `caja/caja123`) desde la pantalla Empleados, con el usuario admin.
2. Comprobar que el servidor solo escucha en el propio equipo (`server.address: 127.0.0.1` en `application.yml`). Viene así de fábrica.
3. Importar el catálogo real desde Productos, Importar CSV, y confirmar que no quedan productos de prueba.
4. Probar el lector y la impresora de tickets con el hardware de la tienda.
5. Guardar las copias de seguridad fuera del ordenador, en un pendrive o en la nube, porque una copia en el mismo disco no protege de un fallo del disco.

## Desarrollo

Requisitos: Java 21, Maven 3.9 o posterior, Node 20 o posterior y PostgreSQL 14 o posterior. Los tests usan H2 en memoria y no necesitan PostgreSQL.

Base de datos para el perfil `dev`:

```sql
CREATE USER tpv WITH PASSWORD 'tpv';
CREATE DATABASE tpv OWNER tpv;
```

Con Docker:

```sh
docker run -d --name tpv-postgres -p 5432:5432 \
  -e POSTGRES_USER=tpv -e POSTGRES_PASSWORD=tpv -e POSTGRES_DB=tpv \
  postgres:16
```

Las migraciones de Flyway (`backend/src/main/resources/db/migration`) se aplican al arrancar.

```sh
cd backend
mvn spring-boot:run   # perfil dev, con PostgreSQL local
mvn test              # perfil test, con H2 en memoria

cd frontend
npm install
npm run dev           # http://localhost:5173, con proxy de /api a :8080
npm run build         # compila TypeScript y genera dist/
npm run test          # Vitest y React Testing Library
```

La API REST está en `http://localhost:8080/api` y la documentación Swagger en `http://localhost:8080/swagger-ui.html`.

### Empaquetado en un solo programa

```sh
cd backend
./mvnw -Pcompleto clean package -DskipTests
java -jar target/tpv-backend-0.1.0-SNAPSHOT.jar   # todo en http://localhost:8080
```

El perfil `completo` usa `frontend-maven-plugin`, que descarga su propia copia de Node en `target/` solo para compilar. Es un perfil aparte para que `mvn test` no compile el frontend. `PantallaConfig` sirve los ficheros estáticos y redirige las rutas de React Router a `index.html`, excepto `/api/**`, que sigue devolviendo 404 cuando no existe.

### Perfiles

| Perfil | Base de datos | Uso |
| --- | --- | --- |
| `dev` | PostgreSQL local (`jdbc:postgresql://localhost:5432/tpv`) | Desarrollo, activo por defecto. |
| `test` | H2 en memoria en modo PostgreSQL | Tests automáticos. |
| `prod` | Se combina con `dev` o con un perfil de datos propio | Desactiva Swagger y exige cookies solo por HTTPS. Se activa con `SPRING_PROFILES_ACTIVE=prod,dev`. |

## Usuarios y roles

La API exige sesión (`/api/auth/login`). Flyway crea dos usuarios con contraseña en BCrypt, que deben cambiarse en producción.

| Usuario | Contraseña | Rol | Permisos |
| --- | --- | --- | --- |
| `admin` | `admin123` | ADMIN | Catálogo, proveedores, informes, cierre de caja y ajustes manuales de stock. |
| `caja` | `caja123` | CAJERO | Cobrar, consultar productos y registrar entradas y mermas de stock. |

El login se bloquea 15 minutos tras 5 intentos fallidos con el mismo usuario.

## Pantalla de caja

- El foco permanece en el buscador. El lector de códigos teclea el código y su Enter final añade el producto al carrito.
- Al escribir texto se busca por nombre. Las flechas arriba y abajo eligen y Enter añade.
- F2 cobra en efectivo, F3 con tarjeta y F4 vacía el carrito.
- Al terminar la venta se muestra el ticket en formato térmico de 58 u 80 mm. Enter inicia la venta siguiente.

## Fiabilidad y seguridad

- Bloqueo optimista del stock (`Producto.version`). Si dos operaciones concurrentes tocan el mismo producto, la segunda recibe un 409 `CONFLICTO_CONCURRENCIA` y no sobrescribe el stock.
- El ajuste manual de stock exige rol ADMIN. Las entradas y las mermas están abiertas a cualquier usuario.
- Los rangos de fechas de `/api/ventas` y `/api/informes/*` están limitados a 366 días.

## Cierre de caja y exportación

- El cierre de caja (`/api/cierres-caja`) guarda el efectivo contado y la diferencia con lo esperado según las ventas. Solo se admite un cierre por fecha.
- Los informes se exportan en CSV (`/api/informes/ventas.csv` y `/api/informes/inventario.csv`), listos para Excel: separador `;`, decimales con coma y UTF-8 con BOM.

## Estado del proyecto

- [x] Monorepo, configuración, esquema Flyway, entidades JPA y repositorios.
- [x] Servicios y controladores de productos y categorías, con Swagger y tests.
- [x] Ventas con validación y descuento de stock.
- [x] Frontend: estructura y gestión de productos.
- [x] Frontend: pantalla de caja para teclado y lector.
- [x] Informes, control de stock y ticket imprimible.
- [x] Autenticación con roles, cierre de caja diario y exportación CSV.
- [x] Revisión: bloqueo optimista de stock, permisos de ajuste, límite de intentos de login y correcciones de uso en caja.
- [ ] Pruebas con lector de códigos de barras e impresora reales.
