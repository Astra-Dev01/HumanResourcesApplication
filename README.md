# Human Resources Application

Aplicación backend que implementa el diseño para la gestión de recursos humanos.

## Estructura del repositorio

```
HumanResourcesApplication/
├── Controllers/                       # Controladores
├── DTOs/                              # Objetos de transferencia de datos
├── Data/                              # Acceso a datos
├── Factory/                           # Fábricas
├── Interfaces/                        # Interfaces
├── Migrations/                        # Migraciones
├── Models/                            # Modelos
├── Properties/                        # Propiedades del proyecto
├── Services/                          # Servicios
├── HumanResoursesApplication.csproj   # Archivo de proyecto .NET
├── Program.cs                         # Punto de entrada de la aplicación
├── appsettings.json                   # Configuración
└── appsettings.Development.json       # Configuración para desarrollo
```

### Descripción de las carpetas

Según los nombres de las carpetas y archivos, el proyecto se organiza así:

| Elemento | Rol según su nombre |
|---|---|
| `Controllers` | Controladores que reciben las solicitudes |
| `Services` | Servicios con la lógica de la aplicación |
| `Interfaces` | Interfaces (contratos) del proyecto |
| `Models` | Modelos del dominio |
| `DTOs` | Objetos de transferencia de datos |
| `Data` | Acceso a datos |
| `Migrations` | Migraciones de la base de datos |
| `Factory` | Fábricas de objetos |
| `Program.cs` | Punto de entrada |
| `appsettings*.json` | Configuración general y de desarrollo |

## Tecnologías

El repositorio contiene un archivo `.csproj`, un `Program.cs` y archivos `appsettings.json`, lo que indica un proyecto **.NET**. La versión de .NET, el gestor de base de datos y las librerías utilizadas no se pueden confirmar solo con la vista del repositorio.

## Requisitos y ejecución

> Esta sección se completará con datos confirmados de `HumanResoursesApplication.csproj` y `appsettings.json`.

Pasos generales:

1. Clonar el repositorio:
   ```bash
   git clone https://github.com/Astra-Dev01/HumanResourcesApplication.git
   ```
2. Abrir la carpeta en un entorno compatible con .NET.
3. Revisar la configuración (cadena de conexión, etc.) en `appsettings.json` y `appsettings.Development.json`.
4. Ejecutar el proyecto desde `Program.cs`.

## Información del proyecto

- **Autor / cuenta:** [Astra-Dev01](https://github.com/Astra-Dev01)
- **Rama principal:** `main`
- **Licencia:** no especificada en el repositorio
