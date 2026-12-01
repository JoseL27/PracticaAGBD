# 1. Creacion de usuarios y roles
### Usuario gestor (Gohan)

```sql
CREATE ROLE IF NOT EXISTS 'gestor';

GRANT SELECT, INSERT, UPDATE, DELETE ON PracABD1.* TO 'gestor' 	WITH GRANT OPTION;
GRANT CREATE USER, ROLE_ADMIN ON *.* TO 'gestor';

CREATE USER IF NOT EXISTS 'gohan' IDENTIFIED BY 'gohanpass';

GRANT 'gestor' TO 'gohan';
SET DEFAULT ROLE 'gestor' TO 'gohan';
```
### Compradores de juegos (Vegeta y Videl)

```sql
CREATE ROLE IF NOT EXISTS 'CompradorJuegos';

GRANT SELECT ON PracABD1.* TO 'CompradorJuegos';
GRANT INSERT ON PracABD1.Juegos TO 'CompradorJuegos';

CREATE USER IF NOT EXISTS 'vegeta' IDENTIFIED BY 'vegetapass';
CREATE USER IF NOT EXISTS 'videl' IDENTIFIED BY 'videlpass';

GRANT 'CompradorJuegos' TO 'vegeta';
GRANT 'CompradorJuegos' TO 'videl';

SET DEFAULT ROLE 'CompradorJuegos' TO 'vegeta';
SET DEFAULT ROLE 'CompradorJuegos' TO 'videl';
```

## Dependientes (Trunks y Goku)
```sql
CREATE ROLE IF NOT EXISTS 'Dependiente';

GRANT SELECT ON PracABD1.* TO 'Dependiente';
GRANT INSERT, UPDATE ON PracABD1.Clientes TO 'Dependiente';
GRANT INSERT ON PracABD1.Clientes_Juegos TO 'Dependiente';

CREATE USER IF NOT EXISTS 'goku' IDENTIFIED BY 'gokupass';
CREATE USER IF NOT EXISTS 'trunks' IDENTIFIED BY 'trunkspass';

GRANT 'Dependiente' TO 'goku';
GRANT 'Dependiente' TO 'trunks';

SET DEFAULT ROLE 'Dependiente' TO 'goku';
SET DEFAULT ROLE 'Dependiente' TO 'trunks';
```

# Comprobacion de privilegios
Gestor:
![[docs_imagenes/Pasted image 20261201190738.png]]

![[docs_imagenes/Pasted image 20261201191120.png]]

Comprador:
![[docs_imagenes/Pasted image 20261201190857.png]]

![[docs_imagenes/Pasted image 20261201191136.png]]


Dependiente:
![[docs_imagenes/Pasted image 20261201190929.png]]

![[docs_imagenes/Pasted image 20261201191151.png]]

Vemos que en la interfaz de mysql workbench los permisos se ven con menos detalle que a través de SHOW GRANTS.
### Operaciones de  Comprador
![[docs_imagenes/Pasted image 20261112184201.png]]

![[docs_imagenes/Pasted image 20261112184329.png]]

### Operaciones de Dependiente

![[docs_imagenes/Pasted image 20261112185115.png]]

![[docs_imagenes/Pasted image 20261112185314.png]]


## Revocar privilegios a Goku

```sql
REVOKE 'Dependiente' FROM goku;
GRANT SELECT ON PracABD1.* TO goku;
```

![[docs_imagenes/Pasted image 20261123180338.png]]


# 2. Creación de vistas y asignación de privilegios

## Creación del usuario Freezer

```sql
CREATE USER IF NOT EXISTS 'freezer'@'%' IDENTIFIED BY 'freezerpass';

GRANT SELECT, INSERT ON PracABD1.vista_clientes        TO 'freezer'@'%';
GRANT SELECT, INSERT ON PracABD1.vista_juegos_gameboy  TO 'freezer'@'%';

```
## A.
### Consultas
```sql
USE PracABD1;

-- Ver datos de clientes ordenados por provincia
SELECT Nombre, Apellidos
FROM Clientes
ORDER BY Provincia;

-- Ver numero de clientes de Sevilla
SELECT COUNT(*)
FROM Clientes
WHERE Provincia LIKE 'Sevilla';

-- Ver email de clientes de Barcelona
SELECT Email
FROM Clientes
WHERE Provincia LIKE 'Barcelona';

-- Insertar nuevos clientes
INSERT INTO Clientes(ClienteID, DNI, Nombre, Apellidos, Genero, Direccion, Localidad, Provincia, CodPostal, Telefono, Canal, FechaNacimiento, FechaContacto, Email)
VALUES (100000, '01234567A', 'TestInsert', '2.2A', 'H', 'C/Test 45', 'Madrid', 'Madrid', 28001, '123456789', 0, '1998-05-5', '2025-04-6', 'test@test.com');
```

### Creacion de vista

```sql
USE PracABD1;

CREATE OR REPLACE VIEW vista_clientes AS
SELECT
    ClienteID,
    DNI,
    Nombre,
    Apellidos,
    Provincia,
    Email
FROM Clientes;
```
**Se incluye el DNI para que se puedan insertar datos, si no se incluyera saltaría un error al intentar insertar, ya que al ser único no se puede insertar sin valor**

### Consultas con Freezer

```sql
-- A1: nombres y apellidos ordenados por provincia
SELECT Nombre, Apellidos, Provincia
FROM PracABD1.vista_clientes
ORDER BY Provincia;

-- A2: número de clientes de Sevilla
SELECT COUNT(*) AS clientes_sevilla
FROM PracABD1.vista_clientes
WHERE Provincia = 'Sevilla';

-- A3: emails de clientes de Barcelona
SELECT Email
FROM PracABD1.vista_clientes
WHERE Provincia = 'Barcelona';

-- A4: insertar un nuevo cliente
INSERT INTO PracABD1.vista_clientes
    (ClienteID, DNI, Nombre, Apellidos, Provincia, Email)
VALUES
    (100000, '00000000T', 'Cliente', 'Prueba', 'Madrid', 'cliente.prueba@example.com');
```
### B.
### Consultas

```sql
USE PracABD1;

-- Ver información de juegos ordenados por tamaño
SELECT JuegoID, Titulo, Tamanio, Editor
FROM Juegos
ORDER  BY Tamanio;

-- Ver numero de juegos editados por nintendo
SELECT COUNT(*)
FROM Juegos
WHERE Consola LIKE 'Nintendo' OR Editor LIKE 'Nintendo';

-- Insertar Nuevos juegos
INSERT INTO Juegos(JuegoID, Titulo, Consola, Tamanio, Editor)
VALUES (17820, 'JuegoTest', 'ConsolaTest', 123456, 'EditorTest');
```
**Se mira la consola en lugar del editor porque todos los juegos de las consolas de Nintendo van editados por Nintendo, la solución mas limpia sería añadir el dato a la tabla**

### Creación de vista

```sql
CREATE OR REPLACE VIEW vista_juegos_gameboy AS
SELECT
    JuegoID,
    Titulo,
    Consola,
    Tamanio,
    Editor
FROM Juegos
WHERE Consola = 'GameBoy'
WITH CHECK OPTION;
```
**Se incluye la consola para poder insertar, el WITH CHECK OPTION evita que se inserte con consola distinta de gameboy**

### Consultas con Freezer

```sql
-- B1: videojuegos de GameBoy ordenados por tamaño
SELECT JuegoID, Titulo, Tamanio, Editor
FROM PracABD1.vista_juegos_gameboy
ORDER BY Tamanio;

-- B2: número de videojuegos de GameBoy editados por Nintendo
SELECT COUNT(*) 
FROM PracABD1.vista_juegos_gameboy
WHERE Editor LIKE 'Nintendo%';

-- B3: insertar un nuevo videojuego de GameBoy
INSERT INTO PracABD1.vista_juegos_gameboy
    (JuegoID, Titulo, Consola, Tamanio, Editor)
VALUES
    (99000, 'Juego de prueba', 'GameBoy', 4194304, 'Nintendo');
```


## Freezer operando sobre tablas?

Freezer no puede operar directamente sobre las tablas 
![[docs_imagenes/Pasted image 20261125181449.png]]![[docs_imagenes/Pasted image 20261125181500.png]]

##  Partición

Eliminamos los valores nulos de Provincia sustituyendolos por 'SIN ESPECIFICAR':

```sql
UPDATE Clientes SET Provincia = 'SIN ESPECIFICAR' WHERE Provincia IS NULL;
```

Modificamos la clave primaria para que incluya la provincia:

```sql
ALTER TABLE Clientes DROP PRIMARY KEY, ADD PRIMARY KEY (ClienteID, Provincia);
```

Limpiamos filas con caracter de control:
```sql
UPDATE Clientes
SET Provincia = REGEXP_REPLACE(Provincia, '[[:cntrl:]]', '')
WHERE Provincia REGEXP '[[:cntrl:]]';
```

Ejecutamos el particionado:

```sql
ALTER TABLE Clientes
PARTITION BY LIST COLUMNS(Provincia) (
  PARTITION pBarcelona VALUES IN ('BARCELONA'),
  PARTITION pResto VALUES IN (
    'ALAVA', 'ALBACETE', 'ALICANTE', 'ALMERIA', 'ASTURIAS', 'AVILA',
    'BADAJOZ', 'BALEARES', 'BIZKAIA', 'BURGOS', 'CACERES', 'CADIZ',
    'CANTABRIA', 'CASTELLON', 'CIUDAD REAL', 'CORDOBA', 'CORUÑA',
    'CUENCA', 'GIPUZKOA', 'GIRONA', 'GRANADA', 'GUADALAJARA',
    'HUELVA', 'HUESCA', 'JAEN', 'LA RIOJA', 'LAS PALMAS', 'LEON',
    'LUGO', 'LLEIDA', 'MADRID', 'MALAGA', 'MURCIA', 'NAVARRA',
    'OURENSE', 'PALENCIA', 'PONTEVEDRA', 'SALAMANCA',
    'SANTA CRUZ DE TENERIFE', 'SEGOVIA', 'SEVILLA', 'SIN ESPECIFICAR',
    'SORIA', 'TARRAGONA', 'TERUEL', 'TOLEDO', 'VALENCIA',
    'VALLADOLID', 'ZAMORA', 'ZARAGOZA'
  )
);
```

Vemos que además de la clave primaria, la clave de particionado debe estar incluida en todos los indices.
Para solucionarlo:
```sql
USE PracABD1;

-- 1) Quitar la FK (si no, no puedes borrar el índice ClienteID)
ALTER TABLE Clientes_Juegos DROP FOREIGN KEY Clave_Clientes;

-- 2) Eliminar el UNIQUE de ClienteID
ALTER TABLE Clientes DROP INDEX ClienteID;

-- 3) Rehacer el UNIQUE de DNI incluyendo Provincia
ALTER TABLE Clientes
  DROP INDEX DNI,
  ADD UNIQUE KEY DNI (DNI, Provincia);
```

Otro error al tener la tabla en un tablespace compartido.
Para solucionarlo:
```sql
ALTER TABLE Clientes TABLESPACE = innodb_file_per_table;
```

**Tal cual está ahora, se pierde la unicidad global en ClienteID y en DNI, siendo únicos solo por provincias**

Para mantener la integridad referencial correspondiente a la foreign key que hemos perdido y la unicidad del ClienteID y el DNI, usamos una tabla auxiliar y triggers.

```sql
USE PracABD1;

-- 1) Tabla auxiliar de IDs (no particionada)
CREATE TABLE Clientes_ID (
    ClienteID INT NOT NULL PRIMARY KEY,
    DNI CHAR(9) NOT NULL UNIQUE
) ENGINE=InnoDB;

INSERT INTO Clientes_ID (ClienteID, DNI)
SELECT ClienteID,DNI FROM Clientes;

-- 2) FK real del hijo a la tabla de IDs
ALTER TABLE Clientes_Juegos
  ADD CONSTRAINT Clave_Clientes
  FOREIGN KEY (ClienteID) REFERENCES Clientes_ID(ClienteID)
  ON DELETE RESTRICT
  ON UPDATE RESTRICT;
  -- Se pone el delete y el update en restrict (no permitir las operaciones si 
  -- hay alguna referencia a la fila que se pretende borrar o actualizar) para 
  -- mantener el comportamiento original, en caso de querer borrado y/o
  -- actualizacion en cascada, habria que sustituir RESTRICT por CASCADE

-- 3) Triggers para mantener Clientes_ID sincronizada
DELIMITER $$

CREATE TRIGGER trg_clientes_ai
AFTER INSERT ON Clientes
FOR EACH ROW
BEGIN
    INSERT INTO Clientes_ID (ClienteID,DNI) VALUES (NEW.ClienteID,NEW.DNI);
END$$

CREATE TRIGGER trg_clientes_au
AFTER UPDATE ON Clientes
FOR EACH ROW
BEGIN
    IF NEW.ClienteID <> OLD.ClienteID THEN
        UPDATE Clientes_ID
        SET ClienteID = NEW.ClienteID
        WHERE ClienteID = OLD.ClienteID;
    END IF;
    IF NEW.DNI <> OLD.DNI THEN
        UPDATE Clientes_ID
        SET DNI = NEW.DNI
        WHERE DNI = OLD.DNI;
    END IF;
END$$

CREATE TRIGGER trg_clientes_ad
AFTER DELETE ON Clientes
FOR EACH ROW
BEGIN
    DELETE FROM Clientes_ID WHERE ClienteID = OLD.ClienteID;
END$$

DELIMITER ;
```


Con esto, al particionar la tabla Clientes se pierde la foreign key de Clientes_Juegos, pero se emula su comportamiento a través de triggers y una tabla auxiliar.

## Creación y permisos de Krillin

Para poder asignarle permisos a Krillin solo sobre su partición, creamos una vista para los datos que contiene esta, ya que mysql no soporta la asignación de permisos sobre particiones.
```sql
CREATE OR REPLACE VIEW vista_clientes_namek AS
SELECT *
FROM Clientes
WHERE Provincia = 'BARCELONA'
WITH CHECK OPTION;
```

Creamos el usuario krillin y le asignamos permisos:
```sql
CREATE USER IF NOT EXISTS 'krillin' IDENTIFIED BY 'krillinpass';
CREATE ROLE IF NOT EXISTS 'delegado_namek';

GRANT SELECT, INSERT, UPDATE, DELETE
ON PracABD1.vista_clientes_namek
TO 'delegado_namek';

GRANT 'delegado_namek' TO 'krillin';
SET DEFAULT ROLE 'delegado_namek' TO 'krillin';
```
# 3. Transacciones, Backups y puesta en producción

## Transacciones

Para poder documentar  adecuadamente el uso de transacciones, primero desactivamos el autocommit, que convierte cada sentencia que ejecutamos en una transaccion. 
![[docs_imagenes/Pasted image 20261130121951.png]]

### Interbloqueo
Al provocar el interbloqueo (Tratando de escribir en dos sesiones distintas sobre filas en las que había una transacción activa escribiendo), vemos que mysql se queda en un estado bloqueado hasta que detecta el interbloqueo y anula una de las transacciones, manteniendo los efectos de la otra.
	
**Transaccion A**
![[docs_imagenes/Pasted image 20261130123938.png]]

**Transaccion B**
![[docs_imagenes/Pasted image 20261130124030.png]]


### Lectura sucia

Para poder causar lecturas sucias, tendremos que cambiar el nivel de aislamiento de la sesión a Lectura no confirmada (READ UNCOMMITED)

![[docs_imagenes/Pasted image 20261130125532.png]]


Estado previo:
![[docs_imagenes/Pasted image 20261130125743.png]]

Transacción A:
![[docs_imagenes/Pasted image 20261130125851.png]]

Transacción B:
![[docs_imagenes/Pasted image 20261130132617.png]]


Resultado en B (Antes de ejecutar  Rollback):
![[docs_imagenes/Pasted image 20261130132750.png]]


#### Niveles de aislamiento
El nivel de aislamiento por defecto de mysql es REPEATABLE_READ, así que hemos podido hacer el interbloqueo con escrituras sin problema, pero nos hemos visto obligados a modificarlo para poder  hacer la lectura sucia, con esto vemos que es importante configurar  un nivel de aislamiento adecuado para nuestra base de datos puede generar problemas de fiabilidad o rendimiento.

## Copias de seguridad

#### A través de la interfaz de MySQL workbench
Exportamos todas las tablas de la base de datos de la práctica, además de la tabla user de la base de datos mysql, que contiene a los usuarios y sus permisos, a través de  Server > Data export
![[docs_imagenes/Pasted image 20261130185714.png]]


#### A través de consola
Hacemos el  backup de los datos a traves del siguiente comando:
```shell
docker exec mysql-server mysqldump -uroot -proot \
  --default-character-set=utf8mb3 \
  --single-transaction 
  --routines --triggers \
  --set-gtid-purged=OFF --no-tablespaces \
  PracABD1 > ~/backups/PracABD1/backup_$(date +%F).sql
```
Usamos --routines para copiar tambien la  funcion normalizar_email, --triggers para copiar los triggers y set-gtid-purged=OFF y --no-tablespaces para  evitar errores
![[docs_imagenes/Pasted image 20261130201840.png]]

Restauramos el backup con:

```shell
docker exec mysql-server mysql -uroot -proot -e "
DROP DATABASE IF EXISTS recovery_30_11_2026;
CREATE DATABASE recovery_30_11_2026 CHARACTER SET utf8mb3 COLLATE utf8mb3_spanish2_ci;"

docker exec -i mysql-server mysql -uroot -proot --default-character-set=utf8mb3 \
  recovery_30_11_2026 < ~/backups/PracABD1/PracABD1_*.sql
```

Resultado:

![[docs_imagenes/Pasted image 20261130195428.png]]

![[docs_imagenes/Pasted image 20261130195410.png]]

#### Backup de usuarios
Para los usuarios, por  simplicidad almacenaremos manualmente un fichero con sus sentencias de creación

```sql
CREATE ROLE IF NOT EXISTS 'gestor';

GRANT SELECT, INSERT, UPDATE, DELETE ON PracABD1.* TO 'gestor' 	WITH GRANT OPTION;
GRANT CREATE USER, ROLE_ADMIN ON *.* TO 'gestor';

CREATE USER IF NOT EXISTS 'gohan' IDENTIFIED BY 'gohanpass';

GRANT 'gestor' TO 'gohan';
SET DEFAULT ROLE 'gestor' TO 'gohan';

CREATE ROLE IF NOT EXISTS 'CompradorJuegos';

GRANT SELECT ON PracABD1.* TO 'CompradorJuegos';
GRANT INSERT ON PracABD1.Juegos TO 'CompradorJuegos';

CREATE USER IF NOT EXISTS 'vegeta' IDENTIFIED BY 'vegetapass';
CREATE USER IF NOT EXISTS 'videl' IDENTIFIED BY 'videlpass';

GRANT 'CompradorJuegos' TO 'vegeta';
GRANT 'CompradorJuegos' TO 'videl';

SET DEFAULT ROLE 'CompradorJuegos' TO 'vegeta';
SET DEFAULT ROLE 'CompradorJuegos' TO 'videl';

CREATE ROLE IF NOT EXISTS 'Dependiente';

GRANT SELECT ON PracABD1.* TO 'Dependiente';
GRANT INSERT, UPDATE ON PracABD1.Clientes TO 'Dependiente';
GRANT INSERT ON PracABD1.Clientes_Juegos TO 'Dependiente';

CREATE USER IF NOT EXISTS 'goku' IDENTIFIED BY 'gokupass';
CREATE USER IF NOT EXISTS 'trunks' IDENTIFIED BY 'trunkspass';

GRANT 'Dependiente' TO 'trunks';

SET DEFAULT ROLE 'Dependiente' TO 'trunks';

GRANT SELECT ON PracABD1.* TO goku;

CREATE USER IF NOT EXISTS 'freezer'@'%' IDENTIFIED BY 'freezerpass';

GRANT SELECT, INSERT ON PracABD1.vista_clientes        TO 'freezer'@'%';
GRANT SELECT, INSERT ON PracABD1.vista_juegos_gameboy  TO 'freezer'@'%';

CREATE USER IF NOT EXISTS 'krillin' IDENTIFIED BY 'krillinpass';
CREATE ROLE IF NOT EXISTS 'delegado_namek';

GRANT SELECT, INSERT, UPDATE, DELETE
ON PracABD1.vista_clientes_namek
TO 'delegado_namek';

GRANT 'delegado_namek' TO 'krillin';
SET DEFAULT ROLE 'delegado_namek' TO 'krillin';
```

## Puesta  en  producción

Nos conectamos al servidor a través de mysql workbench y, después de eliminar algunas lineas (las creaciones de triggers) del backup ya que dan error, conseguimos cargar los datos que teníamos en nuestra base de datos.
![[docs_imagenes/Pasted image 20261201184834.png]]

![[docs_imagenes/Pasted image 20261201184724.png]]

Cabe recalcar que al no poder crear triggers, no podemos mantener la integridad referencial en la tabla particionada


No podemos crear los roles y usuarios ya que no tenemos los permisos necesarios

![[docs_imagenes/Pasted image 20261201192914.png]]

##### Transacciones en el servidor
Por  dificultades logísticas al no poder coordinarnos adecuadamente con el otro grupo no podremos realizar el apartado de transacciones en el servidor, pero suponemos que ocurriría de manera parecida a como es en local