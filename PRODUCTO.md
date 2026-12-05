# QueDebo — Alcance y flujo de la primera versión

## ¿Para qué sirve QueDebo?

QueDebo es una aplicación web progresiva (PWA) para grupos de amigos que comparten gastos en una juntada, un viaje u otra actividad. Se usa desde el navegador y se puede instalar desde la web en dispositivos compatibles. La experiencia está pensada principalmente para celulares.

La primera versión busca que cada integrante pueda responder tres preguntas: **¿cuánto gastamos entre todos?, ¿qué parte me corresponde y a quién le debo?, ¿qué gastos ya quedaron saldados?**

## 1. Crear un contexto

Un **contexto** es el espacio donde un grupo organiza los gastos de una actividad. Un usuario puede participar en varios contextos y cada uno lleva sus propios gastos, integrantes y saldos.

Al crear un contexto, el usuario le da un nombre, puede agregar una descripción y selecciona las etiquetas que se usarán para clasificar los gastos. Elige esas etiquetas de un catálogo común.

Por ejemplo, Lucho crea **«Pileteada en casa»** y habilita **Bebida** y **Comida**. Esas son las dos categorías que podrán elegir los integrantes al cargar un gasto en esa pileteada.

El monto total del contexto empieza en **$0**. Si Lucho ya compró algo para la juntada, lo registra como el primer gasto.

## 2. Agregar integrantes

Lucho busca a Jere y a Agustín por su nombre de usuario y los agrega al contexto. Los tres pueden consultar los gastos y registrar compras para la pileteada.

La participación en el reparto se define **gasto por gasto**. Por ejemplo, Agustín puede compartir las bebidas con todo el grupo y quedar fuera de una comida si se fue antes de cenar.

## 3. Registrar un gasto

Al cargar un gasto, se indica:

- **Concepto e importe.** Qué se compró y cuánto costó.
- **Etiqueta.** Una de las categorías habilitadas en ese contexto.
- **Quién pagó.** El integrante que adelantó el dinero.
- **Entre quiénes se divide.** Los integrantes a quienes les corresponde una parte del importe.

El flujo previsto para la primera versión contempla **un pagador por gasto y un reparto en partes iguales entre los participantes seleccionados**. El pagador también puede participar del reparto. Si adelantó dinero para otras personas, puede quedar fuera de él.

Cuando se registra el gasto, su importe se suma **una sola vez** al total del contexto, independientemente de cuántas personas lo compartan.

## 4. Consultar los gastos y saldos

Desde el contexto, los integrantes pueden consultar el total gastado, el detalle de las compras y cuánto se gastó en cada etiqueta. Para cada gasto pueden ver quién pagó, quiénes participaron y cuánto le correspondió a cada persona.

Con esa información, QueDebo muestra quién tiene dinero por recuperar y quién tiene una parte pendiente. Cada integrante puede consultar los gastos que explican su saldo.

## 5. Registrar cuándo se salda una parte

Cuando un integrante devuelve el importe que le correspondía, su parte de ese gasto se marca como **saldada**. Si quien adelantó el dinero también participó del reparto, su propia parte ya está cubierta desde el inicio.

El gasto tiene dos estados:

- **No pagado.** Al menos uno de los participantes todavía debe su parte.
- **Pagado.** Todos los participantes ya cubrieron su parte.

El estado describe el reparto entre los integrantes. Registrar una devolución actualiza lo que queda pendiente y mantiene el total gastado en la actividad.

## Ejemplo completo: «Pileteada en casa»

Lucho crea el contexto, habilita **Bebida** y **Comida** y agrega a Jere y a Agustín. El total inicial es **$0**.

| Gasto | Etiqueta | Quién pagó | Quiénes lo comparten | Parte por persona |
|---|---|---|---|---:|
| Gaseosas, $12.000 | Bebida | Jere | Lucho, Jere y Agustín | $4.000 |
| Empanadas, $10.000 | Comida | Lucho | Lucho y Jere | $5.000 |

El contexto lleva **$22.000 gastados**. El detalle permite entender cada devolución:

- **Gaseosas.** Jere adelantó los $12.000 y cubrió su propia parte. Lucho y Agustín le deben $4.000 cada uno. Si Lucho le devuelve sus $4.000, el gasto sigue **No pagado** porque falta la parte de Agustín. Cuando Agustín también le devuelve $4.000, pasa a **Pagado**.
- **Empanadas.** Lucho adelantó los $10.000 y cubrió su propia parte. Jere le debe $5.000. Cuando se los devuelve, el gasto pasa a **Pagado**. Agustín queda fuera de este reparto.

Al final, ambos gastos están saldados y el total de la pileteada sigue siendo **$22.000**.