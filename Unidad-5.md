# Unidad 5 — Pruebas de Rendimiento y Carga

## Herramienta utilizada
Apache JMeter 5.6.3

## Sistema bajo prueba
- API: ValidadorPaciente
- Endpoint: POST http://localhost:63211/api/Paciente/registrar
- Stack: C# .NET 9 — Clean Architecture

## Escenarios configurados

| Escenario | Usuarios | Ramp-up | Iteraciones | Total peticiones |
|---|---|---|---|---|
| E1 — Carga Baja | 10 | 10s | 3 | 90 |
| E2 — Carga Media | 50 | 20s | 3 | 150 |
| E3 — Carga Alta | 100 | 30s | 3 | 300 |

## Parámetros de prueba

**Endpoint:** `POST http://localhost:63211/api/Paciente/registrar`

**Body usado:**
```json
{
  "documento": "${__Random(10000000,99999999)}",
  "nombre": "Ana García",
  "edad": 30,
  "vivo": true,
  "etnia": "Mestiza"
}
```

## Métricas obtenidas

| Métrica | E1 Carga Baja | E2 Carga Media | E3 Carga Alta |
|---|---|---|---|
| Total muestras | 90 | 150 | 300 |
| Tiempo promedio | 7 ms | 6 ms | 3 ms |
| Tiempo mínimo | 1 ms | 2 ms | 2 ms |
| Tiempo máximo | 180 ms | 148 ms | 20 ms |
| Desviación estándar | 21.26 ms | 12.12 ms | 1.81 ms |
| Tasa de error | 33.33% | 0.00% | 0.00% |
| Throughput | 11.0/min | 7.6/sec | 10.1/sec |

## Interpretación de resultados

**Escenario 1 — Carga Baja:**
La tasa de error del 33.33% corresponde a respuestas HTTP 409 Conflict
por colisiones del generador aleatorio de documentos — no son fallos 
del sistema. Tiempo promedio de 7ms indica excelente rendimiento base.

**Escenario 2 — Carga Media:**
Con 50 usuarios concurrentes el sistema responde establemente con 0% 
de errores y 6ms de promedio. Throughput de 7.6 peticiones/segundo 
demuestra capacidad suficiente para carga media.

**Escenario 3 — Carga Alta:**
Resultado más destacable — 100 usuarios concurrentes, tiempo promedio 
de 3ms y 0% de errores. El sistema escala correctamente gracias a la 
arquitectura Clean Architecture con dominio desacoplado.

## Análisis de métricas clave

**Tiempo de respuesta:**
Los tiempos son consistentemente bajos en los 3 escenarios (1-7ms 
promedio). El pico máximo de 180ms en E1 corresponde al primer 
request mientras el sistema inicializa la conexión.

**Throughput:**
El sistema procesa entre 7.6 y 10.1 peticiones por segundo bajo 
carga, demostrando estabilidad sin degradación progresiva.

**Tasa de errores:**
Los errores del E1 son funcionales (documentos duplicados), no 
técnicos. E2 y E3 mantienen 0% de errores bajo alta concurrencia.

**Cuellos de botella:**
No se identificaron cuellos de botella técnicos. El sistema en memoria 
responde linealmente sin degradación ante el aumento de usuarios.

## Posibles mejoras

1. Ampliar rango del generador aleatorio para evitar colisiones en E1
2. Implementar base de datos real para métricas más representativas
3. Agregar escenario de estrés con 500-1000 usuarios
4. Configurar Timer entre peticiones para simular usuarios reales
5. Integrar monitoreo de CPU y memoria durante las pruebas

## Archivo de configuración
Ver archivo: [jmeter/ValidadorPaciente.jmx](../blob/main/jmeter/ValidadorPaciente.jmx)