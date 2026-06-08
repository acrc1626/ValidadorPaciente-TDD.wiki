# Unidad 3 — TDD y Pruebas Unitarias

## Dominio y reglas de negocio

ValidadorPaciente implementa 4 reglas en orden de prioridad:

1. **Documento válido** — no nulo, no vacío, no numéricamente negativo
2. **Edad válida** — rango [0, 120] años inclusive
3. **Paciente vivo** — Vivo = true obligatorio
4. **Sin duplicados** — documento único en el sistema

La etnia es campo opcional y no afecta el registro.

## TDD — Red → Green → Refactor

### Iteración 1: Registro exitoso
**RED** — prueba que falla esperando `Exitoso` con método vacío  
**GREEN** — `return ResultadoRegistro.Exitoso` sin validaciones  
**REFACTOR** — se identificó que falta validar reglas de negocio

### Iteración 2: Documento inválido
**RED** — prueba espera `DocumentoInvalido` con documento nulo  
**GREEN** — `if (IsNullOrWhiteSpace) return DocumentoInvalido`  
**REFACTOR** — extraer a método privado `DocumentoEsValido()`

### Iteración 3: Orden de validaciones
**RED** — prueba espera `PacienteFallecido` con `Vivo=false`  
**GREEN** — `if (!paciente.Vivo) return PacienteFallecido`  
**REFACTOR** — orden definitivo: doc → edad → vida → duplicados. Constantes `EdadMinima=0`, `EdadMaxima=120`

## Patrón AAA

```csharp
[TestMethod]
public void Registrar_DocumentoDuplicado_RetornaDocumentoDuplicado()
{
    // Arrange
    var paciente1 = CrearPacienteValido();
    var paciente2 = CrearPacienteValido();
    _servicio.Registrar(paciente1);

    // Act
    var resultado = _servicio.Registrar(paciente2);

    // Assert
    Assert.AreEqual(ResultadoRegistro.DocumentoDuplicado, resultado);
}
```

## BDD - Given, When, Then
Escenario: Registro exitoso
Given  paciente vivo de 30 años con documento "11111111"
When   se llama a Registrar()
Then   resultado debe ser Exitoso
Escenario: Documento duplicado
Given  paciente con documento "11111111" ya registrado
When   se intenta registrar otro con el mismo documento
Then   resultado debe ser DocumentoDuplicado
Escenario: Prioridad de validaciones
Given  paciente con documento vacío y edad negativa
When   se llama a Registrar()
Then   resultado debe ser DocumentoInvalido (primera regla)

## Clases de equivalencia y valores límite

| Entrada | Resultado esperado | Tipo | Test |
|---|---|---|---|
| Edad=30, Doc="11111111", Vivo=true | Exitoso | Camino feliz | Registrar_PacienteValido_RetornaExitoso |
| Edad=0 | Exitoso | Valor límite | Registrar_EdadCero_LimiteInferiorValido |
| Edad=120 | Exitoso | Valor límite | Registrar_Edad120_LimiteSuperiorValido |
| Edad=-1 | EdadInvalida | Clase inválida | Registrar_EdadNegativa_RetornaEdadInvalida |
| Edad=121 | EdadInvalida | Clase inválida | Registrar_EdadMayorA120_RetornaEdadInvalida |
| Documento=null | DocumentoInvalido | Clase inválida | Registrar_DocumentoNulo |
| Documento="" | DocumentoInvalido | Clase inválida | Registrar_DocumentoVacio |
| Documento="-1" | DocumentoInvalido | Clase inválida | Registrar_DocumentoNumericoNegativo |
| Documento="0" | Exitoso | Valor límite | Registrar_DocumentoCero_EsValido |
| Vivo=false | PacienteFallecido | Clase inválida | Registrar_PacienteFallecido |
| Mismo doc dos veces | DocumentoDuplicado | Unicidad | Registrar_DocumentoDuplicado |
| Etnia=null | Exitoso | Campo opcional | Registrar_PacienteSinEtnia |

## Cobertura — Coverlet

| Clase | Lines | Branches | % |
|---|---|---|---|
| Domain.Models.Paciente | 5/5 | N/A | 100% |
| Domain.Services.RegistroPaciente | 24/24 | 16/16 | 100% |
| **Total** | **29/29** | **16/16** | **100%** |

Ver reporte completo: [coverage-report/index.html](../blob/main/coverage-report/index.html)

## Gestión de defectos

| ID | Descripción | Causa | Estado |
|---|---|---|---|
| DEF-001 | Documento "0" rechazado incorrectamente | Comparación `<= 0` en vez de `< 0` | ✅ Cerrado |
| DEF-002 | Orden incorrecto de validaciones | Edad se validaba antes que Documento | ✅ Cerrado |

## Reflexión

**¿Qué escenarios no se cubrieron?**
Concurrencia — dos hilos registrando el mismo documento simultáneamente. El repositorio en memoria no es thread-safe.

**¿Qué defectos detectaron los tests?**
DEF-001 y DEF-002 fueron detectados por las pruebas antes de completar el código, confirmando el valor del ciclo TDD.

**¿Cómo mejorarías RegistroPaciente?**
Inyectar `IPacienteRepository` mediante DIP para desacoplar el servicio del mecanismo de almacenamiento.