# Sistema de Gestión Empresarial

Aplicación de escritorio desarrollada en C# y Windows Forms para gestionar usuarios, recursos humanos y legajos de empleados. Incluye un módulo de autenticación conectado a MySQL, formularios de registro y recuperación de cuenta, captura de firma digital y distintas interfaces CRUD para la gestión interna.

> Proyecto académico / en desarrollo. Algunas operaciones de la interfaz todavía requieren completar su integración con la base de datos.

## Funcionalidades

- Inicio de sesión mediante usuarios almacenados en MySQL.
- Registro de cuentas desde la interfaz gráfica.
- Recuperación de contraseña.
- Captura y exportación de firmas dibujadas con el mouse.
- Menú principal para acceder a los módulos del sistema.
- Módulo de gestión de personal: altas, modificaciones y eliminaciones.
- Módulo de legajos de empleados: alta, consulta, modificación y eliminación.
- Interfaz con un estilo visual personalizado basada en controles WinForms.

## Tecnologías

- **C#**
- **.NET Framework 4.7.2**
- **Windows Forms**
- **MySQL**
- **MySql.Data 9.1.0**
- **NuGet** para la gestión de paquetes

## Arquitectura y estructura

```text
SistemaGestionLab3/
├── Clases/
│   └── ConexionBD.cs          Acceso a MySQL y operaciones de usuarios
├── ModRrHh/
│   ├── GestPers/              Formularios de gestión de personal
│   └── LegEmpl/               Formularios de legajos de empleados
├── Properties/                Recursos y configuración del proyecto
├── App.config                 Configuración .NET Framework
├── ConexionDB.cs              Clase auxiliar en desarrollo
├── frmLogin.cs               Autenticación y navegación
├── frmRegistrarse.cs         Registro y dibujo de firma
├── frmMenuPrincipal.cs       Menú principal
├── frmRecuContra.cs          Recuperación de contraseña
├── Program.cs                Punto de entrada de la aplicación
├── SistemaGestionLab.sln     Solución de Visual Studio
└── SistemaGestionLab.csproj   Definición del proyecto y dependencias
```

## Funcionamiento

`Program.cs` inicia la aplicación mostrando `frmLogin`. Desde el formulario de inicio de sesión se puede:

1. Validar un usuario contra la tabla `Usuarios` de MySQL.
2. Abrir el formulario de registro.
3. Abrir la recuperación de contraseña.

La clase `Clases/ConexionBD.cs` utiliza `MySqlConnection` y consultas parametrizadas para verificar y registrar usuarios. Los módulos de RRHH están organizados en subdirectorios con formularios separados para agregar, modificar, consultar y eliminar registros.

## Requisitos

- Windows 10 u 11
- Visual Studio 2019 o superior
- .NET Framework Developer Pack 4.7.2
- MySQL Server
- Paquete NuGet `MySql.Data`

## Instalación y ejecución

1. Clonar el repositorio:

```bash
git clone https://github.com/danicardon/SistemaGestionLab3.git
cd SistemaGestionLab3
```

2. Abrir `SistemaGestionLab.sln` con Visual Studio.

3. Restaurar los paquetes NuGet:

```text
Herramientas > Administrador de paquetes NuGet > Administrar paquetes NuGet para la solución
```

4. Crear la base de datos y un usuario con los campos utilizados por la aplicación:

```sql
CREATE DATABASE sistema_gestion_empresarial;
USE sistema_gestion_empresarial;

CREATE TABLE Usuarios (
    id INT AUTO_INCREMENT PRIMARY KEY,
    nombre VARCHAR(100) NOT NULL,
    apellido VARCHAR(100),
    email VARCHAR(150),
    contraseña VARCHAR(255),
    contrasena VARCHAR(255),
    rol_id INT,
    fecha_registro DATETIME
);
```

> La aplicación contiene una cadena de conexión configurada en `Clases/ConexionBD.cs` para:
> `server=localhost`, usuario `root`, contraseña `root` y base `sistema_gestion_empresarial`.

5. Modificar la cadena de conexión si tu servidor o credenciales son diferentes.

6. Compilar la solución y ejecutar el proyecto con Visual Studio.

## Seguridad y mejoras pendientes

- Mover las credenciales de la base de datos a una configuración protegida o variables de entorno.
- Reemplazar credenciales en texto plano por secreto cifrado o autenticación gestionada.
- Unificar los nombres de contraseña utilizados en las consultas SQL.
- Aplicar hashing seguro para almacenar contraseñas.
- Completar las operaciones CRUD y validaciones de los módulos de personal y legajos.
- Añadir mensajes de validación y manejo consistente de errores.
- Incorporar controles de permisos según el rol del usuario.
- Añadir pruebas unitarias y automatizadas.

## Estado del proyecto

El proyecto cuenta con una arquitectura inicial de escritorio, formularios funcionales y conexión parcial a MySQL. Actualmente es una base de desarrollo para profundizar en aplicaciones empresariales y en la integración entre Windows Forms y bases de datos.

## Autor

**Daniel Cardon**  
GitHub: [@danicardon](https://github.com/danicardon), [@TomasGervasoni](https://github.com/TomasGervasoni)   

## Texto sugerido para el CV

**Sistema de Gestión Empresarial | Proyecto académico**  
Desarrollo de una aplicación de escritorio en C# y Windows Forms con módulos de autenticación, registro de usuarios, recursos humanos y legajos de empleados. Integración con MySQL mediante MySql.Data, consultas parametrizadas y formularios organizados por módulos. Implementación de una interfaz personalizada y captura de firmas digitales.
