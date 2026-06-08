# ValidadorPaciente — Taller de Pruebas con TDD

## Descripción del sistema
Sistema de validación de registro de pacientes para un contexto 
de salud epidemiológica en Colombia. Implementado en C# con .NET 9 
bajo Clean Architecture — el dominio es completamente independiente 
de bases de datos, frameworks y servicios externos.

El dominio replica la lógica de validación del sistema AMM 
(Administración de Medicamentos), enfocándose en las reglas de 
negocio del proceso de registro de pacientes en comunidades 
vulnerables de Colombia.

## Arquitectura

ValidadorPaciente/
├── src/
│   ├── Domain/          → Reglas de negocio puras + IPacienteRepository
│   ├── Infrastructure/  → PacienteRepository con EF Core InMemory
│   └── Api/             → PacienteController POST /api/paciente/registrar
└── tests/
├── Domain.Tests/       → 23 pruebas unitarias MSTest
└── Integration.Tests/  → 13 pruebas integración

## Integrantes

* Astrid Carolina Rodríguez Cristancho
* Maestría en Arquitectura de Software
* Universidad de La Sabana
* Testing y Validación de Software - 2026

## Repositorio
https://github.com/acrc1626/ValidadorPaciente-TDD

## Resultados generales
| Unidad | Pruebas | Cobertura |
|---|---|---|
| U3 — Unitarias | 23 | 100% |
| U4 — Integración | 13 | 97% |
| **Total** | **36** | **97%** |

## Cómo ejecutar
```bash
# Todas las pruebas
dotnet test

# Con cobertura
dotnet test --collect:"XPlat Code Coverage"
```