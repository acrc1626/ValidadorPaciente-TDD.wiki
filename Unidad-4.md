# Unidad 4 — Pruebas de Integración y CI/CD

## Arquitectura extendida

Domain/          → Reglas de negocio + IPacienteRepository
Infrastructure/  → PacienteRepository con EF Core InMemory
Api/             → PacienteController POST /api/paciente/registrar
tests/
Domain.Tests/       → 23 pruebas unitarias MSTest
Integration.Tests/  → 13 pruebas de integración

## Tipos de prueba implementadas

| Tipo | Framework | Cantidad |
|---|---|---|
| Unitarias | MSTest | 23 |
| Integración con BD | EF Core InMemory | 5 |
| Mocks | Moq | 5 |
| HTTP end-to-end | WebApplicationFactory | 3 |
| **Total** | | **36** |

## Pruebas de integración — EF Core InMemory

Cada prueba crea una BD nueva con GUID único para garantizar aislamiento total.

```csharp
// Given: repositorio con BD en memoria aislada
// When: se registra un paciente válido
// Then: persiste correctamente y retorna Exitoso
var options = new DbContextOptionsBuilder<PacienteDbContext>()
    .UseInMemoryDatabase(Guid.NewGuid().ToString())
    .Build();
var repo = new PacienteRepository(new PacienteDbContext(options));
var servicio = new RegistroPaciente(repo);
```

## Pruebas con Mocks — Moq

```csharp
// Given: repositorio simulado que indica documento ya existe
// When: se intenta registrar el mismo documento
// Then: retorna Duplicado y nunca llama a Guardar()
var repo = new Mock<IPacienteRepository>();
repo.Setup(r => r.ExisteDocumento("12345678")).ReturnsAsync(true);
// verify(repo, never()).Guardar(...)
repo.Verify(r => r.Guardar(It.IsAny<Paciente>()), Times.Never);
```

## Pruebas de sistema HTTP — WebApplicationFactory

```csharp
// Given: API levantada con WebApplicationFactory
// When: POST /api/paciente/registrar con datos válidos
// Then: responde 200 OK con body "Exitoso"
var response = await _client.PostAsync("/api/paciente/registrar",
    new StringContent(json, Encoding.UTF8, "application/json"));
response.StatusCode.Should().Be(HttpStatusCode.OK);
```

## Matriz de pruebas

| Caso | Entrada | Resultado | Tipo | Test |
|---|---|---|---|---|
| Paciente válido | Edad=30, Doc="12345678", Vivo=true | Exitoso | EF InMemory | RegistrarPacienteValido_PersisteDatos |
| Documento duplicado | Mismo doc dos veces | DocumentoDuplicado | EF InMemory | RegistrarDocumentoDuplicado_Rechaza |
| Edad inválida | Edad=-1 | EdadInvalida | EF InMemory | RegistrarEdadNegativa_Rechaza |
| Paciente fallecido | Vivo=false | PacienteFallecido | EF InMemory | RegistrarPacienteFallecido_Rechaza |
| Documento vacío | Documento="" | DocumentoInvalido | EF InMemory | RegistrarDocumentoVacio_Rechaza |
| Duplicado mock | ExisteDocumento=true | DocumentoDuplicado | Mock | DocumentoDuplicado_NuncaLlamaGuardar |
| Mock no llama Guardar | Doc inválido | DocumentoInvalido | Mock | DocumentoInvalido_NuncaLlamaGuardar |
| Excepción repositorio | Mock lanza excepción | Propaga error | Mock | RepositorioFalla_PropagaExcepcion |
| Registro válido mock | No duplicado | Exitoso | Mock | PacienteValido_LlamaGuardar |
| HTTP registro válido | POST JSON válido | 200 Exitoso | HTTP | PostRegistrar_PacienteValido_Retorna200 |
| HTTP doc inválido | POST doc="" | 400 Bad Request | HTTP | PostRegistrar_DocumentoInvalido_Retorna400 |
| HTTP fallecido | POST Vivo=false | 400 Bad Request | HTTP | PostRegistrar_PacienteFallecido_Retorna400 |

## Pipeline CI/CD

| Paso | Descripción |
|---|---|
| Checkout | Clona el repositorio |
| Setup .NET 9 | Instala el SDK |
| Restore | Dependencias NuGet |
| Build | Compila en Release |
| Test con cobertura | Ejecuta todos los tests |
| Verificar umbral | Mínimo 80% cobertura |

El pipeline bloquea merges mediante **Branch Protection Rules** en GitHub. Ningún código puede llegar a `main` sin pasar todos los tests.

## Cobertura — Coverlet + ReportGenerator

| Módulo | Line | Branch | Method |
|---|---|---|---|
| Api | 100% | 100% | 100% |
| Domain | 96.77% | 87.5% | 100% |
| Infrastructure | 91.66% | 100% | 85.71% |
| **Total** | **97.26%** | **87.5%** | **96.87%** |

Ver reporte completo: [coverage-report/index.html](../blob/main/coverage-report/index.html)

## Registro de defectos

| ID | Descripción | Tipo | Causa | Estado |
|---|---|---|---|---|
| DEF-001 | Documento "0" rechazado | Unitaria | Comparación `<= 0` en vez de `< 0` | ✅ Cerrado |
| DEF-002 | Orden incorrecto validaciones | Unitaria | Edad antes que Documento | ✅ Cerrado |
| DEF-003 | HTTP retornaba 200 con doc inválido | Sistema | Faltaba mapear errores a HTTP 400 | ✅ Cerrado |

## Conclusiones y Reflexión

**¿Qué diferencias encontraste entre pruebas unitarias y de integración?**
Las pruebas unitarias validan la lógica aislada del dominio sin dependencias externas. Las de integración verifican que las capas se comunican correctamente — requieren más configuración pero dan mayor confianza en el comportamiento real del sistema.

**¿Qué capa presentó más desafíos?**
Infrastructure — configurar EF Core InMemory con GUID único por prueba para garantizar aislamiento total entre tests fue el punto más complejo.

**¿Cómo se simularon los componentes externos?**
Con Moq para aislar la lógica de negocio, y con EF Core InMemory cuando se necesitaba verificar la persistencia real de datos.

**¿Qué defectos se detectaron en la capa REST?**
DEF-003 — el controlador retornaba siempre HTTP 200 sin mapear los errores de dominio a códigos HTTP correctos (400, 409).

**¿Qué aprendiste al ejecutar pruebas de sistema completas?**
Que el valor del pipeline CI/CD no está solo en correr los tests, sino en bloquear automáticamente cualquier código que los rompa. Con Branch Protection Rules configurado, la calidad de `main` se protege sin intervención manual.