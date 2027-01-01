# Cómo leer los datos de Tornado Cash

[Cómo leer los datos de Tornado Cash](data-guide/README.es.md)

[English](README.md) · [简体中文](README.zh-CN.md) · [Español](README.es.md) · [Français](README.fr.md) · [Русский](README.ru.md) · [Türkçe](README.tr.md) · [Українська](README.uk.md)

Consulta recibos, volumen de transferencias de TORN y votaciones de la DAO sin conectar tu cartera.

**[Cómo leer los datos de Tornado Cash ↗](https://tornadocash.vip/guides/es/?utm_source=github&utm_medium=referral&utm_campaign=tornado_guide)** · [Telegram](https://t.me/SBWBOT) · [@duyuesheng](https://t.me/duyuesheng)

## Centro de datos de Tornado Cash

Esta guía comunitaria es independiente y no oficial. Puedes consultar los datos públicos sin conectar tu cartera.

- En [Mi panel](https://tornadocash.vip/center/es/dashboard/?utm_source=github&utm_medium=referral&utm_campaign=tornado_guide), elige qué ver. Prueba los controles con datos de ejemplo en [Modo de práctica](https://tornadocash.vip/center/es/demo/?utm_source=github&utm_medium=referral&utm_campaign=tornado_guide).
- Compara [Precio de TORN](https://tornadocash.vip/center/es/price/?utm_source=github&utm_medium=referral&utm_campaign=tornado_guide) con [Historial de redes](https://tornadocash.vip/center/es/history/?utm_source=github&utm_medium=referral&utm_campaign=tornado_guide) en las mismas fechas. El precio por sí solo no explica los cambios de actividad.
- Comprueba el número en [Seguimiento de propuestas](https://tornadocash.vip/center/es/governance/?utm_source=github&utm_medium=referral&utm_campaign=tornado_guide) antes de guardar la fecha límite desde [Calendario de votaciones](https://tornadocash.vip/center/es/calendar/?utm_source=github&utm_medium=referral&utm_campaign=tornado_guide). Si se amplía el plazo, actualiza la cita.
- Consulta los avisos en [Noticias de la comunidad](https://tornadocash.vip/center/es/news/?utm_source=github&utm_medium=referral&utm_campaign=tornado_guide). Si las cifras parecen desactualizadas, revisa las demoras y la recuperación en [Estado del servicio](https://tornadocash.vip/center/es/status/?utm_source=github&utm_medium=referral&utm_campaign=tornado_guide).
- En [Verificar dominio](https://tornadocash.vip/center/es/security/?utm_source=github&utm_medium=referral&utm_campaign=tornado_guide), introduce solo el dominio público. En [Directorio de contratos](https://tornadocash.vip/center/es/contracts/?utm_source=github&utm_medium=referral&utm_campaign=tornado_guide), comprueba la red y la dirección completa. Una coincidencia no garantiza la seguridad.

### Interpretar las cifras

Abre [Informes del protocolo](https://tornadocash.vip/center/es/reports/?utm_source=github&utm_medium=referral&utm_campaign=tornado_guide) y revisa las fechas. Los periodos móviles abarcan aproximadamente 1, 7 y 30 días. Un informe parcial puede cubrir menos tiempo. Si falta un valor, el resultado se desconoce.

Por ejemplo, si el contador acumulado pasa de 1200 a 1218, hubo 18 depósitos. Una persona puede hacer varios. Las cifras abarcan la actividad del protocolo desde distintas interfaces e incluyen estimaciones de retiros. No indican cuántas personas usaron este sitio.

## [Consultar una transacción](https://tornadocash.vip/tools/?utm_source=github&utm_medium=referral&utm_campaign=tornado_guide)

Elige la red de origen. Si falta el recibo, la transacción podría seguir pendiente o la red podría ser incorrecta. Comprueba el número de bloque en el explorador de esa red.

## [Volumen de TORN](https://tornadocash.vip/monitor/?utm_source=github&utm_medium=referral&utm_campaign=tornado_guide#torn-flow)

A envía 10 TORN a B y B los reenvía a C. Se cuentan dos transferencias por un total de 20 TORN. El saldo de B queda igual.

### Ejemplo práctico

| | A | B | C |
|---|---:|---:|---:|
| A → B | −10 | +10 | 0 |
| B → C | 0 | −10 | +10 |
| Δ TORN | −10 | 0 | +10 |

En estas dos transferencias aparecen tres direcciones. Una persona podría controlar las tres. Contarlas no permite saber cuántas personas usaron el sitio.

## [Propuestas de la DAO](https://tornadocash.vip/governance/?utm_source=github&utm_medium=referral&utm_campaign=tornado_guide)

Al cerrar la votación, comprueba el número de propuesta y el plazo. Busca el registro de ejecución por separado. Una propuesta aprobada puede seguir sin ejecutarse.

## [Diagnóstico](https://tornadocash.vip/diagnostics/?utm_source=github&utm_medium=referral&utm_campaign=tornado_guide)

Si la gráfica se queda plana, comprueba la hora de actualización y la altura de la cadena antes de asumir que no hubo actividad.

> Guía comunitaria independiente. Nunca compartas tu frase de recuperación, clave privada ni Tornado Note.

## ¿Por qué difieren los totales de dos paneles?

Compara la misma red y el mismo intervalo UTC. Las últimas 24 horas no equivalen al día de hoy. Revisa el último bloque sincronizado antes de interpretar un dato ausente como cero.

[Historial por red ↗](https://tornadocash.vip/center/es/history/?utm_source=github&utm_medium=referral&utm_campaign=tornado_guide)
