# Cómo leer los datos de Tornado Cash

[English](README.md) · [简体中文](README.zh-CN.md) · [Español](README.es.md) · [Français](README.fr.md) · [Русский](README.ru.md) · [Türkçe](README.tr.md) · [Українська](README.uk.md)

Consulta recibos, volumen de transferencias de TORN y votaciones de la DAO sin conectar tu cartera.

**[Cómo leer los datos de Tornado Cash ↗](https://tornadocash.vip/guides/es/)** · [Telegram](https://t.me/SBWBOT) · [@duyuesheng](https://t.me/duyuesheng)

## [Consultar una transacción](https://tornadocash.vip/tools/)

Elige la red de origen. Si falta el recibo, la transacción podría seguir pendiente o la red podría ser incorrecta. Comprueba el número de bloque en el explorador de esa red.

## [Volumen de TORN](https://tornadocash.vip/monitor/#torn-flow)

A envía 10 TORN a B y B los reenvía a C. Se cuentan dos transferencias por un total de 20 TORN. El saldo de B queda igual.

### Ejemplo práctico

| | A | B | C |
|---|---:|---:|---:|
| A → B | −10 | +10 | 0 |
| B → C | 0 | −10 | +10 |
| Δ TORN | −10 | 0 | +10 |

En estas dos transferencias aparecen tres direcciones. Una persona podría controlar las tres. Contarlas no permite saber cuántas personas usaron el sitio.

## [Propuestas de la DAO](https://tornadocash.vip/governance/)

Al cerrar la votación, comprueba el número de propuesta y el plazo. Busca el registro de ejecución por separado. Una propuesta aprobada puede seguir sin ejecutarse.

## [Diagnóstico](https://tornadocash.vip/diagnostics/)

Si la gráfica se queda plana, comprueba la hora de actualización y la altura de la cadena antes de asumir que no hubo actividad.

> Guía comunitaria independiente. Nunca compartas tu frase de recuperación, clave privada ni Tornado Note.
