# Fish Audio es de paga: ¿cuánto cuesta, qué incluye el plan gratis y cuándo conviene pasar a Plus? (tabla de planes y cuentas de créditos)

Fish Audio es de paga solo cuando necesitas las voces para algo comercial o quieres voces privadas. El plan Free existe de forma permanente, no es una prueba temporal: 8.000 créditos al mes, unos 7 minutos de audio, 500 caracteres por generación y tres ranuras de voz públicas, sin tarjeta de crédito. El primer plan de pago es Plus, **15 $/mes o 132 $/año** (11 $/mes en facturación anual), y es el que habilita el uso comercial.

Lo que sigue responde tres cosas concretas: hasta dónde llega realmente el plan gratis, cómo se convierten los créditos en minutos (aquí hay un error repetido en casi todas las comparativas en español) y qué plan no deberías comprar aunque puedas pagarlo.

> **La decisión en una línea:** si vas a publicar en un canal monetizado o trabajar para un cliente, necesitas Plus. Si solo haces pruebas, el plan gratis te alcanza. Si sois tres o más personas o pasas de 200 minutos al mes, Pro. Max solo tiene sentido por encima de 1.620 minutos mensuales.

👉 [Ver los cuatro planes y sus precios actuales](https://fish.audio/plan?fpr=updths)

## ¿Cuánto cuesta Fish Audio? Los cuatro planes, sin adornos

La página oficial de precios muestra hoy cuatro planes: Free, Plus, Pro y Max. El plan Enterprise que aparece en algunas fichas de terceros ya no está listado públicamente, así que no lo incluimos en la tabla.

| Plan | Precio | Créditos y minutos | Diferencias clave | Contratar |
| --- | --- | --- | --- | --- |
| Free | 0 $ (sin tarjeta) | 8.000 créditos/mes · hasta 7 min | 500 caracteres por generación, 3 voces públicas, solo uso personal | [Empezar gratis](https://fish.audio/plan?fpr=updths) |
| Plus | 15 $/mes · 132 $/año (11 $/mes) | 250.000 créditos/mes · hasta 200 min | Voces públicas ilimitadas + 10 privadas, Voice Design, 1 voz profesional, uso comercial | [Contratar Plus](https://fish.audio/plan?fpr=updths) |
| Pro | 100 $/mes · 900 $/año (75 $/mes) | 2.000.000 créditos/mes · hasta 1.620 min | 3 asientos de equipo, 5 voces profesionales, garantía de devolución de 7 días | [Contratar Pro](https://fish.audio/plan?fpr=updths) |
| Max | 999 $/mes · 8.988 $/año (749 $/mes) | 25.000.000 créditos/mes · hasta 20.000 min | 10 asientos de equipo, 15 voces profesionales | [Ver el plan Max](https://fish.audio/plan?fpr=updths) |

Dos detalles de la tabla que suelen pasar desapercibidos. El primero: los caracteres por generación suben de 500 en Free a 15.000 en Plus y 30.000 en Pro, lo que cambia por completo el flujo de trabajo si pegas guiones largos. El segundo: Plus incluye una "voz profesional" y Pro cinco, una categoría distinta de las ranuras privadas normales.

Sobre el plan Max, circula una cifra de 6.250 minutos en comparativas antiguas. La página oficial dice 20.000, y esa cifra cuadra con la conversión de créditos que explico más abajo.

## Qué puedes hacer de verdad con el plan gratis

El plan Free te deja generar hasta unos 7 minutos de audio al mes, con un máximo de 500 caracteres por tanda, usando tres ranuras de voz públicas y velocidad de generación estándar. No caduca: los créditos se reponen cada mes y no hace falta tarjeta. Para probar la calidad de una voz de la biblioteca comunitaria o comprobar si tu micrófono sirve para clonar, alcanza.

Los límites que importan son otros tres, y están en la letra pequeña:

- **Solo uso personal y no comercial.** El FAQ y los términos lo dicen con claridad. Un vídeo monetizado, un anuncio o un encargo de cliente quedan fuera del plan gratis.
- **Tus voces del plan Free van a ranuras públicas.** Cualquiera puede verlas y usarlas. No hay opción de mantenerlas privadas sin pagar.
- **"Enhanced voice cloning" y "Commercial use" aparecen en la página de precios como características no disponibles en Free.** Se listan para que veas qué falta, no porque las tengas.

Para desarrolladores hay una puerta de entrada aparte: la API se factura por uso y no requiere suscripción. La documentación lista el modelo `s2.1-pro-free` a 0 $ y el `s2.1-pro` completo a 15 $ por millón de bytes UTF-8, así que puedes integrar y medir latencia antes de decidir nada.

👉 [Crear la cuenta gratis y probar el plan Free](https://fish.audio/plan?fpr=updths)

## Cuántos minutos son 8.000 créditos: la cuenta que casi nadie hace bien

El FAQ oficial lo explica en una frase: **cada minuto de generación cuesta unos 1.250 créditos**, porque la voz consume 1 crédito por byte UTF-8 del texto y un minuto de habla en inglés ronda los 1.250 bytes.

Aplica esa cifra a los cuatro planes y todo encaja:

- 8.000 ÷ 1.250 = 6,4 minutos, que la empresa redondea a "hasta 7"
- 250.000 ÷ 1.250 = 200 minutos
- 2.000.000 ÷ 1.250 = 1.620 minutos
- 25.000.000 ÷ 1.250 = 20.000 minutos

Muchas comparativas en español siguen diciendo que un minuto cuesta entre 600 y 625 créditos. Con ese número, el plan Plus daría unos 400 minutos, el doble de lo que promete la propia página del proveedor. La tabla oficial y la cifra de 1.250 son consistentes entre sí; la otra no.

Un matiz útil si escribes en español: el consumo se calcula sobre los bytes del texto de entrada, no sobre la duración del audio resultante. Una letra con tilde o una eñe ocupa dos bytes en UTF-8, así que un guion muy acentuado puede salir algo más caro que el mismo número de caracteres en inglés. La diferencia es pequeña, pero conviene saber de dónde sale.

## Uso comercial: por qué el plan gratis no te sirve para monetizar

El FAQ de Fish Audio limita a los usuarios gratuitos a proyectos personales y no comerciales, y reserva el uso comercial para suscriptores de pago que utilicen voces propias y verificadas. Los términos del servicio repiten la misma restricción. Si tu plan es subir vídeos con anuncios, locutar publicidad o entregar audio a un cliente, el plan Free no cubre ese uso.

Hay dos cláusulas que conviene leer antes de subir cualquier grabación, y que rara vez aparecen en las comparativas:

1. **Los datos de uso y el contenido pueden emplearse para desarrollar, entrenar o mejorar sus modelos de IA.** La política de privacidad no describe ninguna opción para excluirse de ese entrenamiento.
2. **Se concede a la empresa una licencia libre de regalías, perpetua y de alcance mundial sobre el contenido que subes.** La misma política indica que no vende datos personales, pero la licencia sobre lo que subes sigue ahí.

La consecuencia práctica es sencilla: clona tu propia voz o una voz cuyo dueño te haya dado permiso explícito y por escrito. En el plan de pago, además, la voz debe estar verificada como tuya para poder usarla comercialmente.

👉 [Pasar a Plus y habilitar el uso comercial](https://fish.audio/plan?fpr=updths)

## El coste real: primer año, renovación y qué pasa si te arrepientes

La facturación anual equivale a tres meses gratis en los tres planes de pago. Las cuentas del primer año:

- **Plus:** 132 $ al año frente a 180 $ pagando mes a mes. Ahorras 48 $.
- **Pro:** 900 $ al año frente a 1.200 $. Ahorras 300 $.
- **Max:** 8.988 $ al año frente a 11.988 $. Ahorras 3.000 $.

Ese ahorro conviene mirarlo con perspectiva, porque **el 6 de noviembre de 2026 los precios anuales subieron bastante**: Plus pasó de 5,50 $/mes a 11 $/mes, Pro de 37,50 $ a 75 $ y Max de 374,50 $ a 749 $. Quien contrate ahora paga el doble que quien contrató antes de esa fecha. No hay garantía de que el precio se mantenga, así que el cálculo de "lo amortizo en unos meses" funciona mejor con el precio mensual como referencia y el anual como descuento, no al revés.

Sobre devoluciones, hay una asimetría que decide compras: **solo Pro anuncia garantía de devolución de 7 días**, y se solicita escribiendo al soporte dentro de esos siete días desde el cargo. Plus, Max y Free no la tienen. En esos planes, cancelar detiene la siguiente renovación y conservas el acceso hasta el final del periodo pagado, pero los términos no contemplan reembolso de lo ya abonado ni devolución prorrateada. Los créditos tampoco se acumulan de un mes a otro.

Si compraste desde la app de iOS, el reembolso lo gestiona Apple y no la empresa. Y ojo con las webs que imitan el dominio oficial: no gestionan suscripciones reales de Fish Audio.

👉 [Contratar Pro con la garantía de 7 días](https://fish.audio/plan?fpr=updths)

## Qué plan te corresponde según lo que vas a hacer

**Solo estás probando o haces proyectos personales sin ánimo de lucro.** Free. Los 7 minutos mensuales dan para varios clips cortos y para decidir si la calidad te convence.

**Publicas en un canal monetizado, trabajas para clientes o necesitas que tus voces no sean públicas.** Plus a 15 $/mes. Es el salto mínimo que resuelve las tres limitaciones del plan gratis a la vez: uso comercial, voces privadas y caracteres suficientes por generación.

**Sois un equipo de tres personas o producís más de 200 minutos al mes.** Pro. Los asientos incluidos y los 1.620 minutos marcan la frontera. Añade además la garantía de devolución, que en un plan de 100 $/mes no es un detalle menor.

**Produces más de 1.620 minutos al mes de forma sostenida.** Max. Por debajo de esa cifra, pagar 999 $/mes no se justifica: el plan Pro ya cubre el volumen y la diferencia se va en capacidad que no vas a usar.

## Para quién no es la mejor opción

Tres cosas concretas que conviene saber antes de pagar:

- **La interfaz solo está en inglés.** Genera audio en más de 30 idiomas con una misma voz, pero los menús, la configuración y los mensajes de error están en inglés.
- **El refinamiento emocional está por debajo de los competidores premium.** Las etiquetas de emoción funcionan, aunque quien necesite matices muy finos suele encontrarse más cómodo en ElevenLabs, cuyo plan gratuito ronda los 10 minutos al mes con uso no comercial y precios más altos en los planes de pago.
- **El soporte tiene fama irregular.** Hay usuarios que reportan respuestas lentas o inexistentes por correo. Si tu proyecto depende de una respuesta rápida en fin de semana, es un riesgo a tener en cuenta, sobre todo porque solo Pro tiene garantía de devolución.

Otras alternativas habituales, en orden de especialización: Murf AI si el equipo viene del mundo corporativo y no quiere complicaciones técnicas, aunque su API es más limitada; Resemble AI si necesitas control emocional avanzado y proyectos comerciales serios; Azure Speech Services si ya trabajas sobre infraestructura de Microsoft y necesitas SSML.

Precios en euros, solo como referencia: Plus ronda los 14 €/mes o 10 €/mes en anual, y Pro los 92 €/mes o 69 €/mes en anual. Son aproximaciones; el cambio, los impuestos y las promociones alteran la cifra final.

## Preguntas frecuentes

**¿Fish Audio es gratis?**
Sí, tiene un plan gratuito permanente con 8.000 créditos al mes, unos 7 minutos de audio, 500 caracteres por generación y tres voces públicas. No requiere tarjeta y no caduca.

**¿Puedo usar Fish Audio gratis para un proyecto comercial?**
No. El plan Free está limitado a uso personal y no comercial. Para monetizar necesitas Plus o superior, y la voz debe ser tuya y estar verificada.

**¿Cuántos minutos son 8.000 créditos?**
Alrededor de 6,4 minutos, que la empresa presenta como "hasta 7". El cálculo oficial es de 1.250 créditos por minuto, no los 600-625 que repiten muchas webs.

**¿La API es gratis?**
No necesita suscripción y se factura por uso, aparte de los planes. Hay un modelo `s2.1-pro-free` a 0 $ para pruebas y el modelo completo cuesta 15 $ por millón de bytes UTF-8.

**¿Puedo cancelar o pedir un reembolso?**
Puedes cancelar cuando quieras y mantener el acceso hasta el final del periodo pagado. Solo Pro tiene garantía de devolución de 7 días; en los demás planes no hay reembolso de lo ya pagado ni devolución prorrateada.

## Antes de pagar, confirma dos cosas

La primera: ¿el audio va a generar ingresos o va dentro de un encargo? Si la respuesta es sí, el plan Free queda descartado por contrato y el punto de partida es Plus a 15 $/mes.

La segunda: ¿necesitas que tus voces sean privadas? Si vas a clonar tu propia voz para un proyecto de marca, también necesitas Plus, porque en Free todo va a ranuras públicas.

Con esas dos respuestas claras, la elección se reduce a una línea: Free para probar, Plus para trabajar, Pro cuando hay equipo y volumen, Max cuando el volumen supera los 1.620 minutos al mes. Y si el volumen es alto, valora Pro antes que Max por la garantía de devolución: es el único plan que te permite recuperar el dinero si el resultado no encaja.

👉 [Comparar los cuatro planes en la página de precios de Fish Audio](https://fish.audio/plan?fpr=updths)
