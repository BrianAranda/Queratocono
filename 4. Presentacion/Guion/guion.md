<!-- LTeX: enabled=false -->
# Guion de la presentación del proyecto

La presentación dura 40 minutos y no tiene límite de diapositivas. Este guion está pensado para unos 38 minutos de exposición. Así quedan unos 2 minutos de margen para los cambios de diapositiva, mostrar el QR y alguna pregunta durante la exposición. Uno de los docentes no es técnico, por eso cada término técnico se explica en una frase la primera vez que aparece.

## Tiempos

| N.º | Diapositiva | Tiempo | Quién (sugerido) |
|---|---|---|---|
| 1 | Portada | 0:30 | Brian |
| 2 | Contenidos | 0:45 | Brian |
| 3 | El problema | 1:45 | Brian |
| 4 | Qué mide el equipo | 1:45 | Fabricio |
| 5 | Qué es KERALYTIX | 1:45 | Fabricio |
| 6 | Objetivos | 1:15 | Brian |
| 7 | Justificación | 2:15 | Brian |
| 8 | Marco teórico | 2:30 | Fabricio |
| 9 | Metodología | 1:45 | Fabricio |
| 10 | Desarrollo: estado actual de las fases | 1:00 | Brian |
| 11 | Desarrollo: Fase 1, conjunto de datos | 1:15 | Brian |
| 12 | Desarrollo: Fase 1, revisión de los datos | 1:30 | Brian |
| 13 | Desarrollo: Fase 1, qué dicen los datos clínicos | 1:15 | Fabricio |
| 14 | Desarrollo: datos locales | 1:45 | Brian |
| 15 | Desarrollo: Fase 2, cómo funciona el modelo | 1:45 | Fabricio |
| 16 | Desarrollo: Fase 3, la aplicación web | 1:15 | Fabricio |
| 17 | Resultados: primeros resultados | 1:45 | Fabricio |
| 18 | Resultados: dónde miró el modelo | 1:30 | Fabricio |
| 19 | Resultados: dónde se equivoca el modelo | 1:15 | Fabricio |
| 20 | Resultados: prototipo de la aplicación web | 1:15 | Fabricio |
| 21 | Seguimiento de objetivos | 1:30 | Brian |
| 22 | Estudio financiero: precio y flujo de caja | 2:00 | Brian |
| 23 | Estudio financiero: rentabilidad | 2:15 | Brian |
| 24 | Próximos pasos | 1:30 | Fabricio |
| 25 | Preguntas | 0:15 | Fabricio |
| 26 | Agradecimientos | 0:30 | Fabricio |
| | **Total** | **37:45** | |

El reparto es una sugerencia y deja unos 17 minutos y medio a cada uno. Brian presenta el problema, la justificación, los datos y el estudio financiero. Fabricio presenta el marco teórico, la metodología, el modelo y la aplicación web, que es lo que desarrolla. El bloque largo de Fabricio empieza en la diapositiva 15, justo donde arranca la fase 2.

## 1. Portada (0:30)

Buenas tardes. Somos Brian Aranda y Fabricio Wlodeck, y nuestro tutor es el ingeniero Matías Krujoski. Vamos a presentar KERALYTIX, un sistema que ayuda al oftalmólogo a detectar el queratocono en sus primeras etapas usando inteligencia artificial.

## 2. Contenidos (0:45)

La presentación tiene tres partes. Primero vamos a contar el problema, qué es KERALYTIX, qué nos propusimos y por qué. Después, en qué se apoya el proyecto y cómo lo organizamos. Por último, los resultados de cada fase, el estudio financiero y lo que falta hacer.

## 3. El problema: detectar el queratocono a tiempo (1:45)

El queratocono es una enfermedad de la córnea, la parte transparente y curva del frente del ojo. La córnea se adelgaza y se deforma hasta tomar forma de cono, como se ve en la imagen de abajo comparada con la de arriba.

Aparece en personas jóvenes y avanza rápido. Al principio se confunde con miopía o astigmatismo, así que muchas veces se detecta tarde. Incluso con las herramientas de inteligencia artificial que existen hoy, uno de cada diez casos iniciales pasa desapercibido. Si se detecta tarde, el paciente puede terminar necesitando un trasplante de córnea.

Por eso el foco del proyecto no está en la enfermedad en sí. Está en detectarla a tiempo.

## 4. Qué mide el equipo (1:45)

Para diagnosticar el queratocono, el oftalmólogo usa un equipo que mide la forma de la córnea. Este esquema muestra un corte de una córnea con queratocono. La línea punteada es la forma ideal y la línea llena es la córnea real.

El equipo mide tres cosas principales. La primera es la curvatura máxima, llamada K max, que marca el punto donde la córnea está más curva. Se mide en dioptrías, la misma unidad que la graduación de los anteojos. La segunda es el espesor mínimo, el espesor en el punto más delgado, medido en micrones. La tercera es la elevación, es decir, cuánto sobresale cada cara de la córnea respecto de la forma ideal.

A la derecha se ve la córnea de frente, con la ubicación del punto más delgado. Todos estos valores son los datos con los que trabaja nuestro sistema.

## 5. Qué es KERALYTIX (1:45)

KERALYTIX es una herramienta web que le da al oftalmólogo una segunda opinión sobre el estudio. El diagrama se lee de izquierda a derecha.

Recibe dos cosas. Los cuatro mapas de la córnea que exporta el equipo, que son imágenes, y los datos del paciente, que son números en una tabla. Como combina estos dos tipos de datos, decimos que el modelo es multimodal.

El modelo de inteligencia artificial analiza las imágenes y los datos juntos. Entrega un informe que dice si el ojo es normal o tiene queratocono, con qué confianza lo dice y un mapa de calor. El mapa de calor marca qué zonas de la córnea llevaron a ese resultado, así el médico puede ver en qué se basó el sistema. La decisión final es siempre del médico.

## 6. Objetivos (1:15)

El objetivo general es desarrollar este sistema de soporte a la decisión clínica, basado en inteligencia artificial sobre mapas corneales y datos clínicos, y accesible desde una aplicación web.

Para eso nos planteamos cuatro objetivos específicos. El primero es analizar un conjunto de datos público con mapas y variables clínicas. El segundo, construir el modelo que combina las dos cosas. El tercero, integrar la explicación visual con el mapa de calor. El cuarto, desarrollar la aplicación web donde el médico carga el estudio y consulta el informe. Más adelante vamos a mostrar cuánto avanzamos en cada uno.

## 7. Justificación (2:15)

¿Por qué vale la pena hacer KERALYTIX? Por tres razones.

La primera es que es accesible. Trabaja con los mapas que ya exportan los equipos que tienen los centros de salud, así que no hace falta comprar ningún equipo nuevo.

La segunda es que no depende de un fabricante. Las marcas que venden estos equipos incluyen su propio programa de análisis, pero ese programa solo funciona con sus equipos. KERALYTIX recibe los mapas como imágenes, así que puede adaptarse a distintos equipos sin que el centro cambie el que ya tiene.

La tercera es la necesidad local. Un oftalmólogo de Oberá contó en una nota periodística que antes atendía un caso por año y ahora tres por mes. Además, los equipos de diagnóstico están en pocas ciudades de la provincia, y en el país no hay una herramienta específica para el queratocono.

A la derecha está el impacto económico, con los valores del nomenclador nacional de prácticas oftalmológicas de octubre de 2025. Una topografía de los dos ojos cuesta unos 150.000 pesos. El *cross-linking*, que endurece la córnea con gotas de vitamina B2 y luz ultravioleta, o el implante de anillos cuestan entre 2,9 y 3,2 millones por ojo. Un trasplante cuesta entre 9,2 y 14,7 millones por ojo. En verde está lo que cuesta diagnosticar y en rojo lo que cuesta tratar: tratar cuesta entre 20 y casi 100 veces más.

El *cross-linking* es el único tratamiento que demostró frenar la enfermedad. Por eso detectarla a tiempo permite indicarlo antes de que avance, y así evitar o retrasar el trasplante.

## 8. Marco teórico (2:30)

Esta diapositiva resume en qué se apoya el proyecto. Se lee como una cadena. Primero cómo se mide la córnea, después cómo se analiza y por último cómo llega el resultado al médico. Todo eso ocurre dentro de un marco de normas, que es la zona gris.

Empecemos por los principios físicos. El equipo de nuestro conjunto de datos es el Orbscan. Proyecta una hendidura de luz que barre la córnea y un disco de Placido, que son anillos de luz concéntricos. Si la córnea está deformada, los anillos reflejados se ven deformados. Otros equipos, como el Pentacam y el Sirius, usan una cámara de Scheimpflug, que fotografía la córnea en cortes. En los dos casos el resultado son cuatro mapas: curvatura, elevación de la cara anterior, elevación de la cara posterior y espesor.

En los algoritmos usamos redes neuronales convolucionales, que son modelos pensados para imágenes. Partimos de una red ya entrenada con millones de fotos, ResNet50, y la adaptamos a los mapas. Eso se llama aprendizaje por transferencia. La fusión conjunta combina en una sola red los mapas y los datos clínicos. Y Grad-CAM es la técnica que genera el mapa de calor.

En las bases tecnológicas, el modelo se entrena en Python con Google Colab, un servicio de cómputo en la nube. La aplicación usa React para la página y FastAPI para el servidor, y se publica en un servidor virtual privado.

Abajo están las normas. KERALYTIX es un *software* que se usa con fines médicos sin formar parte de un equipo, lo que la red internacional de reguladores llama *software* como producto médico. En Argentina lo regula la ANMAT, la Administración Nacional de Medicamentos, Alimentos y Tecnología Médica. Según sus disposiciones 9688 de 2019 y 2318 de 2002, KERALYTIX es un producto médico de Clase II, en una escala que va de la I a la IV según el riesgo. Por eso tiene que inscribirse antes de usarse con pacientes. Los datos de pacientes se tratan según la Ley 25.326 de protección de datos personales. Por último, el sistema ABCD de Belin es la clasificación clínica de referencia para las etapas del queratocono. Nuestro conjunto de datos no trae todo lo que necesita, así que queda como línea futura.

## 9. Metodología (1:45)

Para organizar el trabajo usamos CRISP-DM, un proceso estándar para proyectos de datos, combinado con un desarrollo incremental. El esquema muestra sus seis etapas.

Primero se entiende el problema y los datos. Después se preparan los datos, se arma el modelo y se evalúa. Si la evaluación no da bien, se vuelve a preparar los datos o a modelar. Esa es la flecha de arriba, las nuevas iteraciones. Recién cuando el modelo funciona se despliega en la aplicación. Por eso decimos que el proyecto avanza en ciclos y no en cascada.

Las llaves de abajo muestran cómo se reparten las etapas en las tres fases del proyecto. El PFI va de agosto a diciembre de 2026, con enero de 2027 como reserva por si hay retrasos. Después del PFI siguen dos fases más para llegar al producto, la validación clínica y la certificación y el lanzamiento.

## 10. Desarrollo: estado actual de las fases (1:00)

Empezamos con el desarrollo. Acá se ven las tres fases en el calendario. La primera, de comprensión y selección de datos, se hizo en agosto y cubre el objetivo 1. La segunda es el modelado, de septiembre a noviembre, y cubre los objetivos 2 y 3. La tercera es la aplicación web, que se superpone con el final del modelado y va de noviembre a diciembre.

La línea roja marca dónde estamos hoy, a comienzos de diciembre. La primera fase está terminada, estamos cerrando la segunda y la tercera, la aplicación web, ya está en curso.

## 11. Desarrollo: Fase 1, conjunto de datos (1:15)

Arrancamos con la primera fase. Elegimos CornOrb, un conjunto de datos público con 1.454 registros de ojos de 744 pacientes y 5.628 imágenes de mapas corneales.

Lo elegimos porque cada ojo trae sus cuatro mapas y sus datos clínicos juntos, que es justo lo que necesita un modelo multimodal. Además, el diagnóstico de cada ojo lo asignaron oftalmólogos, así que sabemos cuál es la respuesta correcta para entrenar y evaluar el modelo.

Con esto damos por alcanzado el objetivo 1.

## 12. Desarrollo: Fase 1, revisión de los datos (1:30)

Antes de entrenar revisamos los datos. Este análisis se llama exploratorio. El gráfico muestra que el 61 % de los registros son ojos normales y el 39 % ojos con queratocono. Hay más casos normales, pero la diferencia no es extrema.

Lo positivo es que no faltan datos ni imágenes y que los ojos de un mismo paciente nunca quedan repartidos entre entrenamiento y prueba. Esto es importante porque, si no, el modelo se evaluaría con un paciente que ya conoce y el resultado parecería mejor de lo que es.

También encontramos cosas para corregir. Hay 46 ojos medidos más de una vez y un código de paciente mal escrito.

## 13. Desarrollo: Fase 1, qué dicen los datos clínicos (1:15)

Después medimos cuánto se relaciona cada dato clínico con el diagnóstico. Cuanto más larga es la barra, más se relaciona.

Los ojos con queratocono tienen una córnea más curva, de 53 dioptrías frente a 44, más delgada, de 428 micrones frente a 521, y con más astigmatismo. Esto coincide con lo que describe la medicina sobre la enfermedad.

Estos datos ya separan bastante los dos grupos. Por eso el modelo los combina con las imágenes en vez de usar solo una de las dos cosas.

## 14. Desarrollo: datos locales (1:45)

CornOrb viene de pacientes de Argelia. Para comprobar que KERALYTIX funciona con pacientes de nuestra región, necesitamos estudios locales.

Contactamos nueve centros y profesionales de Misiones, Córdoba, Buenos Aires y Perú. Además, por medio del programador, el señor Gonzalo Pozzo, llegamos a Roberto Albertazzi, expresidente de la Sociedad Internacional de Queratocono. Tuvimos una charla con él sobre la posibilidad de conseguir estudios para validar el modelo.

Hoy estamos en el trámite del convenio legal con la Facultad de Ingeniería. Ya tenemos el modelo del convenio. Define cómo se entregan los estudios, que tienen que llegar anonimizados, es decir, sin datos que permitan identificar al paciente, y cómo se borran al terminar el trabajo. Firmado el convenio, el paso siguiente es recibir esos estudios. Por eso este punto figura en proceso.

## 15. Desarrollo: Fase 2, cómo funciona el modelo (1:45)

*(Cambio de orador.)*

Pasamos a la segunda fase, el modelo. El modelo tiene dos ramas, y cada una se especializa en un tipo de dato.

La rama de imágenes recibe los mapas y aprende a reconocer las formas que aparecen en ellos. Es la red convolucional que mencionamos en el marco teórico. La rama de datos recibe los valores numéricos del paciente. Después, la fusión junta lo que encontró cada rama y aprovecha la relación entre ambas. El resultado es la clasificación, normal o queratocono, con su nivel de confianza.

Arriba está Grad-CAM, la técnica que genera el mapa de calor. Mira la rama de imágenes y marca qué zonas pesaron más en el resultado.

## 16. Desarrollo: Fase 3, la aplicación web (1:15)

La tercera fase es la aplicación web. A la izquierda está lo que hace el oftalmólogo, en tres pasos. Primero carga el PDF del estudio, uno por ojo. Después el modelo analiza los cuatro mapas y los datos clínicos. Por último ve el informe, con el resultado, el mapa de calor y la córnea reconstruida en 3D.

A la derecha está lo que pasa por detrás. La página web se hace con React. Se comunica con un servidor hecho con FastAPI, que recibe los estudios, ejecuta el modelo y controla qué usuarios pueden entrar según su suscripción. Esta fase se desarrolla junto con el cierre del modelo.

## 17. Resultados: primeros resultados (1:45)

Pasamos a los resultados. Para la rama de imágenes comparamos tres redes base. Son modelos que ya fueron entrenados con millones de imágenes y que se adaptan a los mapas corneales, así no hay que entrenar todo desde cero. En esta primera prueba, con el 20 % de los datos, ResNet50 y EfficientNet-B7 empataron, y elegimos ResNet50 por ser más liviana. Todavía seguimos probando otras redes y estrategias.

La prueba se hizo con 46 ojos que el modelo nunca vio durante el entrenamiento, 23 sanos y 23 con queratocono. Detectó 21 de los 23 ojos con queratocono, un 91 %, y no dio ninguna falsa alarma en los 23 ojos sanos.

Un modelo que usa solo los datos clínicos da resultados parecidos. Por eso el paso que sigue es combinar las dos cosas en un solo modelo.

## 18. Resultados: dónde miró el modelo (1:30)

Esta es la evidencia del objetivo 3. A la izquierda está el mapa de la cara posterior de la córnea y a la derecha el mapa de calor que genera Grad-CAM, para dos ojos de prueba.

En el ojo con queratocono, el calor cae sobre la zona deformada, y el modelo lo clasificó como queratocono con total confianza. En el ojo sano no marca la zona central de la córnea, y lo clasificó como sano.

Esto le permite al oftalmólogo comprobar en qué se basó cada resultado, en vez de recibir solo una respuesta sin explicación.

## 19. Resultados: dónde se equivoca el modelo (1:15)

Grad-CAM también sirve para encontrar errores. Este es el mapa de espesor de un ojo sano. El modelo lo clasificó bien, como sano, pero el calor cae en los bordes y en las esquinas, fuera de la córnea. Es decir, acertó por un motivo que no tiene que ver con la enfermedad.

Pasó en 2 de los 16 casos que revisamos, siempre en este mapa y en ojos sanos. Además, este mapa tiene números impresos sobre la córnea, y no descartamos que el modelo los esté leyendo.

Por eso un acierto no alcanza, hay que ver por qué acierta. Para corregirlo vamos a tapar los números impresos y todo lo que queda fuera de la córnea. Por eso el objetivo 3 sigue en proceso.

## 20. Resultados: prototipo de la aplicación web (1:15)

Este es el prototipo de la aplicación. Recorre el flujo completo. Se carga el estudio y la página muestra el resultado, con la probabilidad de queratocono, el mapa de calor y una reconstrucción en 3D de la córnea. Funciona en computadoras y en celulares.

Con el código QR pueden abrir la página en el celular y probarla con los estudios de ejemplo.

## 21. Seguimiento de objetivos (1:30)

*(Cambio de orador.)*

Esta tabla resume cada objetivo con lo que logramos y su estado.

El objetivo 1, analizar el conjunto de datos, está alcanzado. El objetivo 2, el modelo, está en proceso. Tenemos una primera prueba con los mapas que detecta el 91 % de los queratoconos sin falsas alarmas, y falta la fusión con los datos clínicos. El objetivo 3, la explicación visual, también está en proceso, porque Grad-CAM ya funciona en los mapas y en el prototipo, pero falta corregir los casos en que mira fuera de la córnea. El objetivo 4, la aplicación web, también está en proceso, con un prototipo que recorre el flujo completo, de la carga al informe. Y la validación con datos locales está en proceso, con el convenio en trámite.

## 22. Estudio financiero: precio y flujo de caja (2:00)

Ahora pasamos al estudio financiero. Analizamos si KERALYTIX puede sostenerse como producto en los primeros seis años.

Arriba están los tres datos clave. El precio es de 180.000 pesos por mes por suscriptor. Para financiar el desarrollo tomamos dos créditos Despegue Emprendedor del Fondo de Crédito Misiones, uno por integrante, por 12 millones en total, y sumamos un aporte propio de 8,5 millones. Con las cuotas de los créditos, el punto de equilibrio es de tres suscriptores. Es decir, con tres clínicas suscriptas los ingresos cubren todos los gastos.

Los gráficos muestran el flujo de caja, que es el dinero que entra y sale. A la izquierda está el primer año, mes a mes. El mes 1 concentra el ingreso de los créditos y la mayor compra, y el saldo, que es la línea negra, baja durante todo el año porque todavía no hay ventas. A la derecha están los seis años. El año 2 es el más exigente, porque dos suscriptores cubren los costos pero no las cuotas. El aporte propio está calculado para que la caja no quede negativa en ningún mes. Desde el año 3 el flujo neto es positivo.

## 23. Estudio financiero: rentabilidad (2:15)

Para saber si el proyecto conviene usamos tres indicadores.

La TREMA, la tasa de rendimiento mínima aceptable, es lo mínimo que tiene que rendir el proyecto para que un inversor lo elija. Es la suma del rendimiento del bono del Tesoro de Estados Unidos, el riesgo país y una prima por el riesgo propio del proyecto. Da 22,1 % anual.

El VAN, el valor actual neto, lleva todos los flujos futuros al valor de hoy usando la TREMA y les resta la inversión. Para el proyecto da 4,3 millones de pesos. Como es positivo, el proyecto recupera lo invertido, paga esa rentabilidad mínima y genera algo más.

La TIR, la tasa interna de retorno, es la rentabilidad anual propia del proyecto. Da 29 %, por encima de la TREMA. Para el inversionista sube a 42,8 %, porque parte de la inversión se paga con créditos al 15 %, más baratos que la TREMA. La inversión se recupera en unos cuatro años.

A la derecha está el análisis de sensibilidad, que cambia un dato por vez. Si el precio baja a 150.000 pesos o los costos suben un 20 %, el proyecto queda justo en el límite de la TREMA. Con un suscriptor menos por año, o si el lanzamiento se demora seis meses, el VAN del proyecto se vuelve negativo, en rojo.

En conclusión, KERALYTIX es atractivo para el inversionista, porque la TIR supera a la TREMA y el VAN es positivo. El riesgo principal está en conseguir suscriptores y en cumplir los plazos.

## 24. Próximos pasos (1:30)

*(Cambio de orador.)*

Lo que falta lo agrupamos en cuatro líneas de trabajo.

La primera es el modelo. Vamos a repetir las pruebas con todos los datos, probar otras redes y estrategias, combinar los mapas con los datos clínicos en un solo modelo y llegar a detectar al menos el 95 % de los queratoconos.

La segunda es la explicación visual. Para corregir lo que vimos antes, vamos a tapar los números impresos y lo que queda fuera de la córnea, y a revisar Grad-CAM con más ojos.

La tercera es la aplicación web. Vamos a conectar el modelo final con la aplicación, generar el informe de forma automática, desplegarla en el servidor y probarla completa.

La cuarta son los datos locales. Vamos a firmar el convenio con la Facultad de Ingeniería y validar el modelo con estudios de pacientes de la región.

## 25. Preguntas (0:15)

Esto es todo lo que teníamos para contarles. ¿Tienen alguna pregunta?

## 26. Agradecimientos (0:30)

*(Después de las preguntas.)*

Queremos agradecer al equipo docente, a nuestro tutor, el ingeniero Matías Krujoski, y a quienes colaboraron con el proyecto, el señor Gonzalo Pozzo y el doctor Roberto Albertazzi. Muchas gracias.

## Preguntas probables

**¿Para qué usar imágenes si los datos clínicos solos dan un resultado parecido?** Por tres motivos. Las imágenes permiten mostrar el mapa de calor, que es la explicación visual del resultado. También automatizan el análisis, porque el modelo lee el mapa directamente. Y el objetivo es la fusión de las dos cosas, que todavía no está hecha. Esperamos que la combinación supere a cada una por separado.

**¿Por qué el 91 % si la meta es el 95 %?** Es el resultado de una primera prueba con solo 23 ojos con queratocono. Con tan pocos casos, el margen de esa medición va de 73 % a 98 %, así que todavía no se puede afirmar si la meta se cumple o no. Con las pruebas de otras redes y la fusión buscamos llegar al 95 %.

**¿Por qué 1.454 registros y no 1.454 ojos distintos?** Porque 46 ojos se midieron más de una vez. Los ojos distintos son 1.407, y las mediciones repetidas se tratan como un solo ojo.

**¿Funciona con pacientes de acá?** Todavía no lo sabemos, porque CornOrb viene de Argelia. Por eso buscamos estudios locales para validarlo, a través del convenio.

**¿Funciona con cualquier equipo?** El prototipo usa mapas del equipo Orbscan, que es el del conjunto de datos. El primer paso después del PFI es adaptarlo al Pentacam, que es el equipo más común en la provincia. Otros equipos, como el Sirius, quedan como línea futura.

**¿Por qué no clasifica las etapas del queratocono?** Porque cada ojo de CornOrb está etiquetado solo como normal o con queratocono. Para usar el sistema ABCD de Belin faltan datos que el conjunto no trae, como la curvatura alrededor del punto más delgado y la agudeza visual.

**¿Qué pasa si no consiguen tres suscriptores?** El año 2 es el punto más ajustado. Con un suscriptor menos por año el VAN del proyecto se vuelve negativo, aunque el del inversionista sigue positivo gracias a los créditos. Por eso el oftalmólogo colaborador se suma como primer suscriptor y apuntamos primero a las clínicas de Posadas, Oberá y Eldorado.

**¿El sistema reemplaza al médico?** No. Es una segunda opinión. La decisión siempre la toma el oftalmólogo.
