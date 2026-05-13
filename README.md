# Hotel Manager

Una aplicación de escritorio desarrollada en C# con Avalonia para la gestión integral de hoteles.

## Descripción

Hotel Manager es una solución completa para administrar:
- **Clientes**: Registro y gestión de clientes del hotel
- **Habitaciones**: Control de disponibilidad y tipos de habitaciones
- **Reservas**: Sistema completo de reservas y disponibilidad
- **Comodidades**: Gestión de servicios y amenidades disponibles
- **Reportes gráficos**: Visualización de ocupación y estadísticas

## Características

- Interfaz gráfica moderna y amigable con Avalonia
- Gestión de clientes con información detallada
- Control de habitaciones y tipos de alojamiento
- Sistema de reservas con disponibilidad en tiempo real
- Gestión de comodidades y servicios adicionales
- Gráficos estadísticos:
  - Ocupación general del hotel
  - Ocupación por habitación
  - Ocupación por cliente
  - Análisis de comodidades

## Requisitos

- .NET 9.0 o superior
- Windows, Linux o macOS (multiplataforma con Avalonia)

## Instalación

1. Clonar el repositorio:
```bash
git clone https://github.com/tu-usuario/hotel-manager.git
cd hotel-manager/Hotel
```

2. Restaurar dependencias:
```bash
dotnet restore
```

3. Compilar el proyecto:
```bash
dotnet build
```

4. Ejecutar la aplicación:
```bash
dotnet run
```

## Datos

Los datos se almacenan en archivos XML:
- `clientes.xml` - Base de datos de clientes
- `habitaciones.xml` - Información de habitaciones
- `reservas.xml` - Registro de reservas
- `comodidades.xml` - Servicios y amenidades disponibles

## Tecnologías Utilizadas

- **C#** - Lenguaje de programación
- **.NET 9.0** - Framework
- **Avalonia** - Framework de interfaz gráfica multiplataforma
- **XML** - Almacenamiento de datos

**Última actualización**: Mayo 2026
