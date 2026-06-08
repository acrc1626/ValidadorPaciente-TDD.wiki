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

## BDD — Given, When, Then