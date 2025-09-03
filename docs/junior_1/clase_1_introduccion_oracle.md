# Clase 1: Introducción a Oracle Database

## 📚 Descripción de la Clase
Esta clase introduce los conceptos fundamentales de Oracle Database, su arquitectura, instalación y configuración inicial. Aprenderás qué es Oracle Database, por qué es importante en el mundo empresarial, y cómo configurar tu entorno de desarrollo.

## 🎯 Objetivos de Aprendizaje
Al finalizar esta clase, serás capaz de:
- Comprender qué es Oracle Database y su importancia
- Entender la arquitectura básica de Oracle
- Instalar Oracle Database 21c XE
- Crear tu primera conexión a la base de datos
- Conocer los conceptos básicos: instancia, base de datos, esquemas

## ⏱️ Duración Estimada
**3-4 horas** (incluyendo instalación y configuración)

## 📋 Prerrequisitos
- Windows 10/11, Linux Ubuntu 20.04+, o macOS 10.15+
- Mínimo 8GB RAM (recomendado 16GB)
- 50GB de espacio libre en disco
- Conexión a internet

---

## 🏗️ ¿Qué es Oracle Database?

### **Definición**
Oracle Database es un sistema de gestión de bases de datos relacionales (RDBMS) desarrollado por Oracle Corporation. Es una de las bases de datos más utilizadas en el mundo empresarial para aplicaciones críticas.

### **Características Principales**
- **Escalabilidad**: Maneja desde pequeñas aplicaciones hasta sistemas empresariales masivos
- **Confiabilidad**: Garantiza la integridad y disponibilidad de los datos
- **Seguridad**: Ofrece múltiples capas de seguridad y auditoría
- **Performance**: Optimizado para alto rendimiento y concurrencia
- **Compatibilidad**: Soporta múltiples plataformas y lenguajes

### **Casos de Uso Comunes**
- **Sistemas ERP**: SAP, Oracle EBS, PeopleSoft
- **Aplicaciones Financieras**: Sistemas bancarios, trading
- **E-commerce**: Amazon, eBay (en sus inicios)
- **Aplicaciones Gubernamentales**: Sistemas de impuestos, registros civiles
- **Data Warehousing**: Almacenamiento y análisis de grandes volúmenes de datos

---

## 🏛️ Arquitectura de Oracle Database

### **Componentes Principales**

#### **1. Instancia de Oracle**
```
┌─────────────────────────────────────┐
│           Oracle Instance           │
├─────────────────────────────────────┤
│  System Global Area (SGA)          │
│  ├─ Shared Pool                    │
│  ├─ Database Buffer Cache          │
│  ├─ Redo Log Buffer               │
│  └─ Large Pool                    │
├─────────────────────────────────────┤
│  Background Processes              │
│  ├─ PMON (Process Monitor)        │
│  ├─ SMON (System Monitor)         │
│  ├─ DBWn (Database Writer)        │
│  ├─ LGWR (Log Writer)             │
│  └─ CKPT (Checkpoint)             │
└─────────────────────────────────────┘
```

#### **2. Base de Datos**
```
┌─────────────────────────────────────┐
│         Oracle Database            │
├─────────────────────────────────────┤
│  Data Files (.dbf)                 │
│  ├─ System Tablespace             │
│  ├─ User Tablespaces              │
│  └─ Temporary Tablespaces         │
├─────────────────────────────────────┤
│  Control Files (.ctl)              │
├─────────────────────────────────────┤
│  Redo Log Files (.log)             │
└─────────────────────────────────────┘
```

### **Conceptos Clave**

#### **Instancia vs Base de Datos**
- **Instancia**: Procesos en memoria que acceden a la base de datos
- **Base de Datos**: Archivos físicos que contienen los datos

#### **Esquemas**
- **Definición**: Colección de objetos de base de datos (tablas, vistas, procedimientos)
- **Ejemplo**: El esquema HR contiene tablas como EMPLOYEES, DEPARTMENTS

#### **Tablespaces**
- **Definición**: Unidades lógicas de almacenamiento
- **Tipos**: SYSTEM, SYSAUX, USERS, TEMP

---

## 💾 Instalación de Oracle Database 21c XE

### **Paso 1: Descarga**

1. **Acceder al sitio oficial**:
   - Visita: [Oracle Database Downloads](https://www.oracle.com/database/technologies/oracle-database-software-downloads.html)
   - Selecciona "Oracle Database 21c Express Edition"

2. **Crear cuenta Oracle** (si no tienes una):
   - Registro gratuito en oracle.com
   - Acepta los términos de licencia

3. **Descargar archivos**:
   - **Windows**: `OracleXE213_Win64.zip`
   - **Linux**: `oracle-database-xe-21c-1.0-1.x86_64.rpm`

### **Paso 2: Instalación en Windows**

#### **2.1 Preparación del Sistema**
```powershell
# Verificar memoria RAM
Get-ComputerInfo | Select-Object TotalPhysicalMemory

# Verificar espacio en disco
Get-WmiObject -Class Win32_LogicalDisk | 
Where-Object {$_.DeviceID -eq "C:"} | 
Select-Object @{Name="FreeSpace(GB)";Expression={[math]::Round($_.FreeSpace/1GB,2)}}
```

#### **2.2 Proceso de Instalación**
1. **Extraer el archivo ZIP** en `C:\oracle\database`
2. **Ejecutar como Administrador**:
   ```cmd
   cd C:\oracle\database
   setup.exe
   ```

3. **Configuración del instalador**:
   ```
   Oracle Home: C:\oracle\product\21c\dbhomeXE
   Database Name: XE
   Password para SYS/SYSTEM: [TuPasswordSeguro]
   Character Set: AL32UTF8
   Memory: 2GB (ajustar según tu RAM)
   ```

4. **Completar instalación** (30-45 minutos)

### **Paso 3: Instalación en Linux (Ubuntu)**

#### **3.1 Preparación**
```bash
# Actualizar sistema
sudo apt update && sudo apt upgrade -y

# Instalar dependencias
sudo apt install -y wget curl unzip libaio1 bc

# Crear usuario oracle
sudo groupadd -g 54321 oinstall
sudo groupadd -g 54322 dba
sudo useradd -u 54321 -g oinstall -G dba oracle

# Crear directorios
sudo mkdir -p /opt/oracle
sudo chown -R oracle:oinstall /opt/oracle
```

#### **3.2 Instalación**
```bash
# Descargar Oracle XE
wget https://download.oracle.com/otn-pub/otn_software/db-express/oracle-database-xe-21c-1.0-1.x86_64.rpm

# Convertir RPM a DEB
sudo apt install alien -y
sudo alien --to-deb oracle-database-xe-21c-1.0-1.x86_64.rpm
sudo dpkg -i oracle-database-xe-21c_1.0-2_amd64.deb

# Configurar base de datos
sudo /etc/init.d/oracle-xe-21c configure
```

---

## 🔧 Configuración Inicial

### **Variables de Entorno (Windows)**
```cmd
# Agregar al PATH del sistema
setx ORACLE_HOME "C:\oracle\product\21c\dbhomeXE"
setx ORACLE_SID "XE"
setx TNS_ADMIN "%ORACLE_HOME%\network\admin"
setx PATH "%PATH%;%ORACLE_HOME%\bin"
```

### **Variables de Entorno (Linux)**
```bash
# Agregar al .bashrc
echo 'export ORACLE_HOME=/opt/oracle/product/21c/dbhomeXE' >> ~/.bashrc
echo 'export ORACLE_SID=XE' >> ~/.bashrc
echo 'export PATH=$ORACLE_HOME/bin:$PATH' >> ~/.bashrc
echo 'export LD_LIBRARY_PATH=$ORACLE_HOME/lib:$LD_LIBRARY_PATH' >> ~/.bashrc

# Recargar configuración
source ~/.bashrc
```

### **Configuración de TNS**
Crear archivo `tnsnames.ora` en `$ORACLE_HOME/network/admin/`:
```ora
XE =
  (DESCRIPTION =
    (ADDRESS = (PROTOCOL = TCP)(HOST = localhost)(PORT = 1521))
    (CONNECT_DATA =
      (SERVER = DEDICATED)
      (SERVICE_NAME = XE)
    )
  )
```

---

## 🔌 Primera Conexión

### **Usando SQL*Plus**
```cmd
# Conectar como SYSTEM
sqlplus system/[TuPassword]@XE

# Conectar como SYS (DBA)
sqlplus sys/[TuPassword]@XE as sysdba
```

### **Comandos Básicos de SQL*Plus**
```sql
-- Ver versión de Oracle
SELECT * FROM v$version WHERE rownum = 1;

-- Ver servicios disponibles
SELECT name, status FROM v$services;

-- Ver tablespaces
SELECT tablespace_name, status FROM dba_tablespaces;

-- Salir de SQL*Plus
EXIT;
```

### **Crear Usuario de Práctica**
```sql
-- Conectar como SYS
sqlplus sys/[TuPassword]@XE as sysdba

-- Crear usuario para el curso
CREATE USER curso_oracle IDENTIFIED BY oracle123;

-- Otorgar privilegios básicos
GRANT CONNECT, RESOURCE TO curso_oracle;
GRANT CREATE SESSION TO curso_oracle;
GRANT CREATE TABLE TO curso_oracle;
GRANT CREATE PROCEDURE TO curso_oracle;

-- Conectar con el nuevo usuario
CONNECT curso_oracle/oracle123@XE;
```

---

## 🛠️ Herramientas de Desarrollo

### **Oracle SQL Developer**
1. **Descarga**: [Oracle SQL Developer](https://www.oracle.com/database/sqldeveloper/)
2. **Instalación**: Ejecutar el archivo .exe
3. **Configuración de conexión**:
   - Host: `localhost`
   - Port: `1521`
   - SID: `XE`
   - Username: `curso_oracle`
   - Password: `oracle123`

### **Verificación de la Instalación**
```sql
-- Verificar conexión
SELECT 'Conexión exitosa a Oracle Database' AS mensaje FROM dual;

-- Ver información del usuario actual
SELECT user FROM dual;

-- Ver fecha y hora del servidor
SELECT SYSDATE FROM dual;
```

---

## 📝 Ejercicios Prácticos

### **Ejercicio 1: Verificación de Instalación**
```sql
-- 1. Conectar a la base de datos
-- 2. Ejecutar las siguientes consultas y documentar los resultados

-- Ver versión de Oracle
SELECT * FROM v$version WHERE rownum = 1;

-- Ver información del usuario actual
SELECT user, sysdate FROM dual;

-- Ver tablespaces disponibles
SELECT tablespace_name, status FROM user_tablespaces;
```

### **Ejercicio 2: Exploración de la Base de Datos**
```sql
-- 1. Ver todas las tablas del esquema HR (si está disponible)
SELECT table_name FROM all_tables WHERE owner = 'HR';

-- 2. Ver información de la instancia
SELECT instance_name, host_name, version FROM v$instance;

-- 3. Ver parámetros de la base de datos
SELECT name, value FROM v$parameter WHERE name IN ('db_name', 'db_domain');
```

### **Ejercicio 3: Crear Primera Tabla**
```sql
-- 1. Crear una tabla simple
CREATE TABLE mi_primera_tabla (
    id NUMBER PRIMARY KEY,
    nombre VARCHAR2(50),
    fecha_creacion DATE DEFAULT SYSDATE
);

-- 2. Insertar algunos datos
INSERT INTO mi_primera_tabla (id, nombre) VALUES (1, 'Mi primer registro');
INSERT INTO mi_primera_tabla (id, nombre) VALUES (2, 'Segundo registro');

-- 3. Consultar los datos
SELECT * FROM mi_primera_tabla;

-- 4. Eliminar la tabla
DROP TABLE mi_primera_tabla;
```

---

## 🎯 Resumen de la Clase

### **Conceptos Clave Aprendidos**
✅ **Oracle Database**: Sistema RDBMS empresarial
✅ **Arquitectura**: Instancia, base de datos, esquemas
✅ **Instalación**: Oracle Database 21c XE
✅ **Configuración**: Variables de entorno, TNS
✅ **Conexión**: SQL*Plus, SQL Developer
✅ **Usuarios**: Creación y privilegios básicos

### **Habilidades Desarrolladas**
- Instalar Oracle Database
- Configurar el entorno de desarrollo
- Conectar a la base de datos
- Usar herramientas básicas
- Crear usuarios y otorgar privilegios

---

## 🚀 Próximos Pasos

**Siguiente clase**: [Clase 2: Herramientas de Desarrollo](clase_2_herramientas_desarrollo.md)

**Temas a cubrir**:
- Oracle SQL Developer avanzado
- SQL*Plus y comandos útiles
- Oracle Forms Builder
- Configuración del entorno de desarrollo

---

## 📚 Recursos Adicionales

### **Documentación Oficial**
- [Oracle Database Documentation](https://docs.oracle.com/en/database/)
- [Oracle Database Concepts](https://docs.oracle.com/en/database/oracle/oracle-database/19/cncpt/)

### **Tutoriales**
- [Oracle Learning Library](https://apexapps.oracle.com/pls/apex/f?p=44785:1:0)
- [Oracle Tutorials](https://docs.oracle.com/en/database/oracle/oracle-database/19/tutorial/)

### **Comunidad**
- [Oracle Community](https://community.oracle.com/)
- [Stack Overflow - Oracle](https://stackoverflow.com/questions/tagged/oracle)

---

## ❓ Preguntas de Repaso

1. **¿Qué es Oracle Database y cuáles son sus principales características?**
2. **Explica la diferencia entre instancia y base de datos en Oracle**
3. **¿Qué es un esquema en Oracle?**
4. **¿Cuáles son los pasos principales para instalar Oracle Database 21c XE?**
5. **¿Cómo se configura una conexión TNS en Oracle?**
6. **¿Qué privilegios básicos necesita un usuario para desarrollar aplicaciones?**

---

**¡Felicitaciones! Has completado la introducción a Oracle Database. Ahora estás listo para explorar las herramientas de desarrollo.** 🎉
