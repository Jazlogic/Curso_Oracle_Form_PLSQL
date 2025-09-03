# 🔧 Guía Completa de Instalación - Oracle Forms PL/SQL

## 📋 Tabla de Contenidos

1. [Requisitos del Sistema](#requisitos-del-sistema)
2. [Instalación de Oracle Database](#instalación-de-oracle-database)
3. [Instalación de Oracle Forms](#instalación-de-oracle-forms)
4. [Configuración del Entorno](#configuración-del-entorno)
5. [Verificación de la Instalación](#verificación-de-la-instalación)
6. [Configuración de Herramientas Adicionales](#configuración-de-herramientas-adicionales)
7. [Solución de Problemas Comunes](#solución-de-problemas-comunes)
8. [Recursos y Enlaces Útiles](#recursos-y-enlaces-útiles)

---

## 🖥️ Requisitos del Sistema

### **Requisitos Mínimos**
- **Sistema Operativo**: Windows 10/11, Linux (Ubuntu 20.04+), macOS 10.15+
- **Procesador**: Intel Core i5 o AMD equivalente
- **Memoria RAM**: 8GB (mínimo), 16GB (recomendado)
- **Espacio en Disco**: 50GB libres
- **Red**: Conexión a internet para descargas

### **Requisitos Recomendados**
- **Sistema Operativo**: Windows 11, Linux Ubuntu 22.04 LTS
- **Procesador**: Intel Core i7 o AMD Ryzen 7
- **Memoria RAM**: 32GB
- **Espacio en Disco**: 100GB libres (SSD recomendado)
- **Red**: Conexión estable de alta velocidad

---

## 🗄️ Instalación de Oracle Database

### **Paso 1: Descarga de Oracle Database**

1. **Acceder al sitio oficial de Oracle**:
   - Visita: [Oracle Database Downloads](https://www.oracle.com/database/technologies/oracle-database-software-downloads.html)
   - Crea una cuenta gratuita si no tienes una

2. **Seleccionar la versión**:
   - **Oracle Database 21c Express Edition (XE)** - Recomendado para aprendizaje
   - **Oracle Database 19c Enterprise Edition** - Para uso profesional

3. **Descargar los archivos**:
   - Para Windows: `OracleXE213_Win64.zip`
   - Para Linux: `oracle-database-xe-21c-1.0-1.x86_64.rpm`

### **Paso 2: Instalación en Windows**

#### **2.1 Preparación**
```powershell
# Verificar que tienes al menos 8GB de RAM
Get-ComputerInfo | Select-Object TotalPhysicalMemory

# Verificar espacio en disco
Get-WmiObject -Class Win32_LogicalDisk | Select-Object DeviceID, @{Name="Size(GB)";Expression={[math]::Round($_.Size/1GB,2)}}, @{Name="FreeSpace(GB)";Expression={[math]::Round($_.FreeSpace/1GB,2)}}
```

#### **2.2 Instalación**
1. **Extraer el archivo ZIP** descargado
2. **Ejecutar como Administrador**:
   ```cmd
   # Navegar al directorio extraído
   cd C:\oracle\database
   
   # Ejecutar el instalador
   setup.exe
   ```

3. **Configuración del instalador**:
   - **Oracle Home**: `C:\oracle\product\21c\dbhomeXE`
   - **Database Name**: `XE`
   - **Password para SYS/SYSTEM**: `[TuPasswordSeguro]`
   - **Character Set**: `AL32UTF8`
   - **Memory**: `2GB` (ajustar según tu RAM)

4. **Completar la instalación** (aproximadamente 30-45 minutos)

#### **2.3 Verificación**
```cmd
# Conectar a la base de datos
sqlplus sys/[TuPassword]@localhost:1521/XE as sysdba

# Verificar versión
SELECT * FROM v$version WHERE rownum = 1;
```

### **Paso 3: Instalación en Linux (Ubuntu)**

#### **3.1 Preparación del Sistema**
```bash
# Actualizar el sistema
sudo apt update && sudo apt upgrade -y

# Instalar dependencias
sudo apt install -y wget curl unzip libaio1 bc

# Crear usuario oracle
sudo groupadd -g 54321 oinstall
sudo groupadd -g 54322 dba
sudo groupadd -g 54323 oper
sudo useradd -u 54321 -g oinstall -G dba,oper oracle

# Crear directorios
sudo mkdir -p /opt/oracle
sudo chown -R oracle:oinstall /opt/oracle
```

#### **3.2 Instalación**
```bash
# Descargar Oracle Database XE
wget https://download.oracle.com/otn-pub/otn_software/db-express/oracle-database-xe-21c-1.0-1.x86_64.rpm

# Instalar usando alien (convierte RPM a DEB)
sudo apt install alien -y
sudo alien --to-deb oracle-database-xe-21c-1.0-1.x86_64.rpm
sudo dpkg -i oracle-database-xe-21c_1.0-2_amd64.deb

# Configurar la base de datos
sudo /etc/init.d/oracle-xe-21c configure
```

#### **3.3 Configuración del Entorno**
```bash
# Agregar al .bashrc
echo 'export ORACLE_HOME=/opt/oracle/product/21c/dbhomeXE' >> ~/.bashrc
echo 'export PATH=$ORACLE_HOME/bin:$PATH' >> ~/.bashrc
echo 'export LD_LIBRARY_PATH=$ORACLE_HOME/lib:$LD_LIBRARY_PATH' >> ~/.bashrc
echo 'export ORACLE_SID=XE' >> ~/.bashrc

# Recargar configuración
source ~/.bashrc
```

---

## 🎨 Instalación de Oracle Forms

### **Paso 1: Descarga de Oracle Forms**

1. **Acceder al sitio de Oracle**:
   - Visita: [Oracle Forms Downloads](https://www.oracle.com/middleware/technologies/forms.html)
   - Descarga: **Oracle Forms 12c (12.2.1.4.0)**

2. **Archivos necesarios**:
   - `fmw_12.2.1.4.0_infrastructure_Disk1_1of2.zip`
   - `fmw_12.2.1.4.0_infrastructure_Disk1_2of2.zip`
   - `fmw_12.2.1.4.0_forms_Disk1_1of1.zip`

### **Paso 2: Instalación de Oracle WebLogic**

#### **2.1 Preparación**
```cmd
# Crear directorio de instalación
mkdir C:\oracle\middleware
cd C:\oracle\middleware

# Extraer archivos de Infrastructure
# Extraer Disk1_1of2.zip y Disk1_2of2.zip en el mismo directorio
```

#### **2.2 Instalación de Infrastructure**
```cmd
# Ejecutar el instalador
java -jar fmw_12.2.1.4.0_infrastructure.jar

# Configuración:
# - Oracle Home: C:\oracle\middleware\oracle_common
# - Installation Type: Infrastructure
# - JDK: Usar JDK incluido
```

#### **2.3 Instalación de Forms**
```cmd
# Extraer archivo de Forms
# Ejecutar instalador
java -jar fmw_12.2.1.4.0_forms.jar

# Configuración:
# - Oracle Home: C:\oracle\middleware\oracle_common
# - Installation Type: Forms
```

### **Paso 3: Configuración del Dominio**

#### **3.1 Crear Dominio de WebLogic**
```cmd
# Navegar al directorio de configuración
cd C:\oracle\middleware\oracle_common\common\bin

# Ejecutar Configuration Wizard
config.cmd
```

#### **3.2 Configuración del Dominio**
- **Domain Name**: `forms_domain`
- **Domain Location**: `C:\oracle\middleware\user_projects\domains\forms_domain`
- **Administrator Username**: `weblogic`
- **Administrator Password**: `[TuPasswordSeguro]`
- **Domain Mode**: `Production`
- **JDK**: Usar JDK incluido

#### **3.3 Configuración de Forms**
- **Forms Services**: Habilitado
- **Reports Services**: Habilitado
- **Database Connection**: `localhost:1521:XE`
- **Database User**: `SYSTEM`
- **Database Password**: `[TuPassword]`

---

## ⚙️ Configuración del Entorno

### **Variables de Entorno (Windows)**

```cmd
# Agregar al PATH del sistema
setx ORACLE_HOME "C:\oracle\product\21c\dbhomeXE"
setx ORACLE_SID "XE"
setx TNS_ADMIN "%ORACLE_HOME%\network\admin"
setx PATH "%PATH%;%ORACLE_HOME%\bin"

# Para Oracle Forms
setx MW_HOME "C:\oracle\middleware"
setx WL_HOME "%MW_HOME%\wlserver"
setx ORACLE_COMMON_HOME "%MW_HOME%\oracle_common"
```

### **Variables de Entorno (Linux)**

```bash
# Agregar al .bashrc
cat >> ~/.bashrc << 'EOF'
# Oracle Database
export ORACLE_HOME=/opt/oracle/product/21c/dbhomeXE
export ORACLE_SID=XE
export TNS_ADMIN=$ORACLE_HOME/network/admin
export PATH=$ORACLE_HOME/bin:$PATH
export LD_LIBRARY_PATH=$ORACLE_HOME/lib:$LD_LIBRARY_PATH

# Oracle Forms
export MW_HOME=/opt/oracle/middleware
export WL_HOME=$MW_HOME/wlserver
export ORACLE_COMMON_HOME=$MW_HOME/oracle_common
export PATH=$MW_HOME/oracle_common/common/bin:$PATH
EOF

# Recargar configuración
source ~/.bashrc
```

### **Configuración de TNS**

#### **Crear archivo tnsnames.ora**
```bash
# Ubicación: $ORACLE_HOME/network/admin/tnsnames.ora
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

## ✅ Verificación de la Instalación

### **Verificar Oracle Database**

```sql
-- Conectar a la base de datos
sqlplus system/[TuPassword]@XE

-- Verificar versión
SELECT * FROM v$version WHERE rownum = 1;

-- Verificar servicios
SELECT name, status FROM v$services;

-- Crear usuario de prueba
CREATE USER curso_oracle IDENTIFIED BY oracle123;
GRANT CONNECT, RESOURCE TO curso_oracle;
GRANT CREATE SESSION TO curso_oracle;
```

### **Verificar Oracle Forms**

```cmd
# Iniciar el servidor de WebLogic
cd C:\oracle\middleware\user_projects\domains\forms_domain
startWebLogic.cmd

# Verificar en el navegador
# http://localhost:7001/console
# Usuario: weblogic
# Password: [TuPassword]
```

### **Verificar Forms Builder**

```cmd
# Iniciar Forms Builder
cd C:\oracle\middleware\oracle_common\bin
formsbuilder.cmd
```

---

## 🛠️ Configuración de Herramientas Adicionales

### **Oracle SQL Developer**

1. **Descarga**: [Oracle SQL Developer](https://www.oracle.com/database/sqldeveloper/)
2. **Instalación**: Ejecutar el archivo .exe
3. **Configuración**:
   - Crear nueva conexión
   - Host: `localhost`
   - Port: `1521`
   - SID: `XE`
   - Username: `SYSTEM`
   - Password: `[TuPassword]`

### **Oracle Reports Builder**

```cmd
# Iniciar Reports Builder
cd C:\oracle\middleware\oracle_common\bin
reportsbuilder.cmd
```

### **Oracle JDeveloper (Opcional)**

1. **Descarga**: [Oracle JDeveloper](https://www.oracle.com/application-development/technologies/jdeveloper.html)
2. **Instalación**: Ejecutar el instalador
3. **Configuración**: Integrar con Oracle Database

---

## 🔧 Solución de Problemas Comunes

### **Problema 1: Error de Memoria Insuficiente**

**Síntomas**: La instalación falla con error de memoria
**Solución**:
```cmd
# Aumentar memoria virtual
# Panel de Control > Sistema > Configuración avanzada del sistema
# Rendimiento > Configuración > Avanzado > Memoria virtual
# Cambiar a: Tamaño personalizado (8192 MB inicial, 16384 MB máximo)
```

### **Problema 2: Puerto 1521 en Uso**

**Síntomas**: Error "Port 1521 is already in use"
**Solución**:
```cmd
# Verificar qué proceso usa el puerto
netstat -ano | findstr :1521

# Terminar el proceso (reemplazar PID)
taskkill /PID [PID_NUMBER] /F

# O cambiar el puerto en la configuración
```

### **Problema 3: Error de Permisos en Linux**

**Síntomas**: "Permission denied" durante la instalación
**Solución**:
```bash
# Cambiar permisos
sudo chown -R oracle:oinstall /opt/oracle
sudo chmod -R 755 /opt/oracle

# Verificar grupos del usuario
groups oracle
```

### **Problema 4: Forms no se Inicia**

**Síntomas**: Error al iniciar Forms Builder
**Solución**:
```cmd
# Verificar variables de entorno
echo %ORACLE_HOME%
echo %MW_HOME%

# Reiniciar servicios
net stop OracleServiceXE
net start OracleServiceXE

# Verificar logs
# C:\oracle\middleware\user_projects\domains\forms_domain\servers\AdminServer\logs
```

### **Problema 5: Conexión a Base de Datos Fallida**

**Síntomas**: "ORA-12541: TNS:no listener"
**Solución**:
```cmd
# Verificar que el listener esté ejecutándose
lsnrctl status

# Iniciar listener si es necesario
lsnrctl start

# Verificar configuración de tnsnames.ora
```

---

## 📚 Recursos y Enlaces Útiles

### **Documentación Oficial**
- [Oracle Database Documentation](https://docs.oracle.com/en/database/)
- [Oracle Forms Documentation](https://docs.oracle.com/en/middleware/developer-tools/forms/)
- [PL/SQL Documentation](https://docs.oracle.com/en/database/oracle/oracle-database/19/lnpls/)

### **Herramientas de Desarrollo**
- [Oracle SQL Developer](https://www.oracle.com/database/sqldeveloper/)
- [Oracle JDeveloper](https://www.oracle.com/application-development/technologies/jdeveloper.html)
- [Oracle Reports](https://www.oracle.com/middleware/technologies/reports.html)

### **Comunidad y Soporte**
- [Oracle Community](https://community.oracle.com/)
- [Stack Overflow - Oracle](https://stackoverflow.com/questions/tagged/oracle)
- [Oracle Learning Library](https://apexapps.oracle.com/pls/apex/f?p=44785:1:0)

### **Cursos y Tutoriales**
- [Oracle University](https://education.oracle.com/)
- [Oracle LiveLabs](https://apexapps.oracle.com/pls/apex/f?p=133:1:0)
- [Oracle Tutorials](https://docs.oracle.com/en/database/oracle/oracle-database/19/tutorial/)

---

## 🎯 Próximos Pasos

Una vez completada la instalación:

1. **Verificar todas las instalaciones** siguiendo la sección de verificación
2. **Crear un usuario de práctica** para el curso
3. **Explorar las herramientas** instaladas
4. **Comenzar con el [Módulo 1: Fundamentos de Oracle y PL/SQL](junior_1/README.md)**

---

## 📞 Soporte

Si encuentras problemas durante la instalación:

1. **Revisa la sección de solución de problemas**
2. **Consulta la documentación oficial de Oracle**
3. **Busca en la comunidad de Oracle**
4. **Verifica que cumples todos los requisitos del sistema**

---

**¡Felicitaciones! Has completado la instalación de Oracle Forms PL/SQL. Ahora estás listo para comenzar tu viaje de aprendizaje.** 🚀✨
