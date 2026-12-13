# Lab 1 · Decisión

## 1. Tabla de resultados
| Configuración | Aciertos | Inválidas | Tokens | Segundos | Costo estimado (USD) |
|---|---|---|---|---|---|
| cascada-armada | 19/20 | 0 | 18708 | 104.8 | 0.0 |
| nube-chico | 18/20 | 0 | 16201 | 60.3 | 0.0 |
| nube-grande | 20/20 | 0 | 5792 | 86.2 | 0.0 |


## 2. Gráfico
![Aciertos contra gasto](resultados/grafico.svg)
El modelo nube-grande obtuvo el mejor resultado, con 20/20
aciertos (100 %) y el menor consumo de tokens (5.792), frente
a los 16.201 de nube-chico y los 18.708 de la cascada.
Por lo tanto, fue la configuración más precisa y eficiente
en consumo de tokens, aunque nube-chico fue más rápido,
con 60,3 segundos frente a 86,2 segundos.
Las tres configuraciones tuvieron un costo monetario de USD 0.


## 3. Casos importantes
- Reclamo R07:Nube-chico y la cascada clasificaron
  incorrectamente el reclamo como `error_tecnico`.
  Nube-grande acertó con `reembolso_pendiente`, porque
  el cliente llevaba tres semanas esperando la acreditación
  de una devolución aceptada por el comercio.

- Reclamo R16:Nube-chico respondió `error_tecnico`,
  mientras que nube-grande y la cascada acertaron con
  `reembolso_pendiente`. El cliente esperaba una devolución
  desde hacía diez días y todavía figuraba el cobro original.

## 4. Regla de ruteo de modelos

| Tarea | Modelo o configuración | Por qué se elige | Riesgo y privacidad | Cuándo escalar |
|---|---|---|---|---|
| Clasificación de reclamos de LegacyPay | nube-grande | Obtuvo 20/20 aciertos y consumió 5.792 tokens, el menor consumo de las tres configuraciones. | Proteger los datos personales y financieros, anonimizar la información antes de enviarla al modelo y evitar decisiones automáticas sobre operaciones financieras. | Escalar a revisión humana ante sospechas de fraude, respuestas inválidas, confianza baja o reclamos ambiguos. |

## 5. Lo que el chequeo no verifica

En el reclamo R07, el modelo nube-chico clasificó incorrectamente
el caso como `error_tecnico` con confianza alta, cuando la
categoría esperada era `reembolso_pendiente`. Debido a esto,
la cascada no escaló la consulta al modelo grande y mantuvo
la respuesta incorrecta.

Esto demuestra que una confianza alta no garantiza que la
respuesta sea correcta. La cascada solamente logró corregir
uno de los dos errores cometidos por el modelo pequeño.

Como mejora, implementaría un chequeo adicional mediante
reglas de negocio que identifiquen contradicciones entre
el contenido del reclamo y la categoría asignada. Por ejemplo,
si el cliente menciona una devolución aprobada que todavía
no fue acreditada y el modelo responde `error_tecnico`,
se debería solicitar una segunda evaluación, incluso cuando
la confianza declarada sea alta.