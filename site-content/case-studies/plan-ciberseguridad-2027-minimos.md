---
title: "El plan de ciberseguridad 2027: mínimos, y por qué debió estar listo en octubre"
summary: "Una lista mínima para el plan de seguridad 2027 de cualquier organización, armada sobre NIST CSF 2.0, y una forma de mantenerlo vivo cuando los atacantes con IA, la regulación nueva y los plazos post-cuánticos siguen moviendo las prioridades."
type: "note"
status: "Al 23 de dic. de 2026 · en español"
date: 2026-12-23
region: ["Argentina", "Brazil", "LatAm"]
services: ["vCISO", "Regulatory coverage", "Threat-informed security programs", "Applied cryptography", "AI security"]
translation: "cybersecurity-plan-2027-minimums"
language: "Spanish"
featured: false
draft: false
---

El plan de seguridad 2027 debió estar aprobado en octubre de 2026. Es el momento en que se cierran los presupuestos, en que la agenda del directorio todavía tiene lugar y en que un equipo puede arrancar enero con responsables y fondos en vez de una hoja en blanco. Si el plan de tu organización no está listo, esta nota es una lista mínima para cerrarlo en las próximas semanas. Si ya está, sirve para encontrar los huecos.

El segundo punto pesa tanto como el primero. La realidad no espera al plan. Entre octubre y hoy, el FBI describió campañas de intrusión impulsadas por IA, el Banco Central argentino endureció sus reglas de fraude y tecnología, y el debate post-cuántico hizo más ruido del que justificaban los hechos. Un plan que no puede absorber eventos así es un documento, no un plan. Por eso los mínimos que siguen vienen con una regla para cambiarlos.

## Cómo leer esto

Uso las seis funciones de [NIST CSF 2.0](https://www.nist.gov/cyberframework) como esqueleto: Gobernar, Identificar, Proteger, Detectar, Responder y Recuperar. Sirve cualquier marco. Lo que importa es que el plan cubra las seis, porque la falla habitual es un plan que es todo Proteger (herramientas) y casi nada de Gobernar, Responder y Recuperar.

## Los mínimos

**1. Gobernar: un responsable con nombre, un apetito de riesgo y un calendario.**
- Un ejecutivo responsable de la seguridad, con línea directa al directorio o a su comité de riesgos. En los mercados regulados esto muchas veces no es opcional: las normas brasileñas de diciembre de 2025 exigen un responsable designado, y el BCRA espera que el directorio apruebe y siga los marcos de tecnología y de fraude.
- Una declaración escrita de qué riesgos se aceptan, cuáles se transfieren y cuáles no se toleran. Sin ella, cada cambio de prioridad se vuelve una discusión.
- Un calendario de 12 meses con fechas regulatorias, ventanas de auditoría, renovaciones de certificaciones e informes al directorio. La sección siguiente completa la parte regulatoria.

**2. Identificar: saber qué hay, incluida la criptografía.**
- Inventario de activos con responsables: sistemas, datos, proveedores, cuentas de nube, servicios expuestos a internet, y las herramientas y agentes de IA que tocan producción.
- Inventario criptográfico: dónde viven RSA, ECC y las configuraciones TLS, qué claves son de larga vida y qué proveedores las custodian. Sirve para cumplimiento hoy y para la migración post-cuántica después.
- Registro de terceros ordenado por lo que cada proveedor puede tocar. Las reglas del BCRA para proveedores de servicios de pago ya alcanzan a los terceros delegados, y Brasil ahora trata la nube como infraestructura crítica.

**3. Proteger: identidad y secretos antes que nada exótico.**
- Autenticación multifactor resistente al phishing para administradores y para quien accede a producción, a movimiento de fondos o a datos de clientes.
- Secretos y credenciales de máquina: sin contraseñas escritas en el código, sin tokens de larga vida en pipelines, con rotación y revocación automáticas.
- Parcheo y gestión de exposición de lo que da a internet, con un plazo objetivo de corrección para las exposiciones que importan.
- Revisión de seguridad antes del lanzamiento para todo lo que se construye rápido, incluido el código escrito con herramientas de IA.

**4. Detectar: logs que se puedan leer a las 3 de la mañana.**
- Logs de identidad y de APIs con alertas para los comportamientos que importan: credenciales nuevas, cambios de privilegios, volumen inusual, accesos desde infraestructura nueva.
- Cobertura probada, no supuesta. Un ejercicio de detección por año, como mínimo.

**5. Responder y recuperar: practicado, no solo escrito.**
- Un plan de respuesta a incidentes con quienes deciden nombrados, los caminos de notificación a reguladores y clientes, y un contacto legal y de comunicación.
- Al menos dos ejercicios de mesa en el año, uno de ellos sobre un escenario rápido: una intrusión automatizada, un proveedor comprometido, una clave filtrada.
- Backups que se hayan restaurado de verdad, y objetivos de recuperación acordados con el negocio.

**6. Medir: pocos números que el directorio pueda usar.**
Tiempo de detección y contención, porcentaje de cuentas privilegiadas con autenticación fuerte, exposición a internet y tiempo de corrección, proveedores críticos revisados, ejercicios realizados, compromisos regulatorios al día. Entre cinco y ocho, revisados cada trimestre.

## El calendario regulatorio para fintech y cripto en LatAm

Esta es la parte del plan que no se puede improvisar, y este año cambió mucho. Mi [página de cobertura regulatoria](/regulatory-coverage) mantiene la matriz completa de Argentina, México y Brasil. Estos son los puntos que pondría en un calendario 2027.

**Argentina, BCRA.**
- La [Comunicación "A" 8398](https://www.marval.com/Publicacion/nuevas-obligaciones-para-psp-en-materia-de-ciberseguridad-17480) (5 de feb. de 2026) incorporó a los proveedores de servicios de pago registrados a los requisitos mínimos de riesgos de tecnología y seguridad de la información del BCRA, incluidos los terceros a quienes se delegaron procesos. Los proveedores que antes quedaban fuera de ese régimen ahora responden a él ([texto ordenado](https://www.bcra.gob.ar/archivos/Pdfs/Texord/t-rmgcti.pdf)).
- La [Comunicación "A" 8471](https://abogados.com.ar/nueva-regulacion-del-bcra-sobre-gestion-del-riesgo-de-fraude-com-a-8471/39964) (27 de ago. de 2026) exige un proceso integral de gestión del riesgo de fraude, con el directorio aprobando la estrategia y las políticas y recibiendo reportes como mínimo trimestrales.
- La [Comunicación "A" 8473](https://www.bcra.gob.ar/archivos/Pdfs/comytexord/A8473.pdf) (3 de sep. de 2026) crea un puntaje de riesgo de fraude que las entidades y los proveedores con cuentas de pago deben usar en el alta de clientes, el monitoreo transaccional y las revisiones periódicas. Los administradores de esquemas de transferencias inmediatas tienen 120 días corridos desde la publicación para entregarlo; entidades y proveedores tienen luego 60 a 90 días desde que los administradores entregan la documentación técnica. Según mi lectura, los plazos del lado de las entidades caen en 2027. Conviene confirmar las fechas exactas con asesoría legal.
- La Comunicación "A" 8482 (16 de sep. de 2026) introduce un informe de contador público independiente sobre el cumplimiento de los proveedores. No revisé su texto completo; hay que confirmar alcance y fechas.

**Argentina, CNV.** La [RG 1172/2026](https://abogados.com.ar/la-cnv-actualiza-el-regimen-aplicable-a-los-proveedores-de-servicios-de-activos-virtuales/40294) (14 de oct. de 2026) sustituyó todo el capítulo de proveedores de servicios de activos virtuales, vigente desde el 16 de octubre. Entre otras cosas, exige a quienes prestan custodia mantener los activos y fondos de los clientes segregados de los propios, y agrega un [régimen informativo mensual](https://siap.blogdelcontador.com.ar/?p=117961) de clientes, volumen y activos en custodia, aplicable desde el 1 de noviembre de 2026. Se apoya en la RG 1058/2025, cuyos requisitos de ciberseguridad y custodia ya estaban vigentes.

**Brasil.** La [Resolución CMN 5.274/2025 y la Resolución BCB 538/2025](https://www.bakermckenzie.com/en/insights/brazil-bcb-and-cmn-establish-additional-cyber-security-requirements) (18 de dic. de 2025) subieron el piso: prueba de intrusión anual, controles de credenciales y certificados, inteligencia de amenazas que incluye el monitoreo de la dark web, aislamiento de los entornos de Pix y STR, y nube tratada como crítica. El plazo de adecuación fue el 1 de marzo de 2026, así que para la mayoría de las instituciones 2027 es el primer año completo bajo estas reglas, con el supervisor en condiciones de pedir evidencia. Hay un [resumen en portugués de Convergência Digital](https://convergenciadigital.com.br/seguranca/banco-central-impoe-mais-governanca-responsabilidade-e-resiliencia-operacional-a-seguranca-cibernetica-nas-instituicoes-financeiras/).

**México.** La nueva ley de protección de datos personales rige desde marzo de 2025 y las autoridades anunciaron una actualización de la Ley Fintech. No encontré una norma nueva específica de ciberseguridad para fintech este año, así que es un punto a vigilar, no una fecha.

Dos advertencias. Muchas de las fechas anteriores corren desde la publicación o desde una entrega posterior de documentación, así que conviene confirmarlas contra el texto primario. Y las reglas del BCRA, la CNV y Brasil se solapan en temas (gobierno, terceros, fraude, pruebas), que es la razón por la que armé un [cruce entre la RG 1058 y la ISO 27001](/portfolio/regulatory-crosswalk-rg1058-iso27001) (en inglés): un solo conjunto de controles, mapeado a varios reguladores, cuesta menos que un programa por norma.

## Dos amenazas que tienen que estar en el plan

**Atacantes con IA.** La [alerta del FBI del 13 de noviembre](https://www.defconlevel.com/alert/2026-12-05-federal-bureau-of-investigation-public-service-announcement-details-super-intelligence-enabled-attacks-on-government-and-private-sector) sobre ARTEX, un framework de código abierto de pruebas de penetración autónomas, y su [seguimiento del 5 de diciembre](https://www.securitymagazine.com/articles/102766-fbi-releases-psa-regarding-ai-enabled-cyberattacks) describen campañas de actores maliciosos, activas desde al menos agosto y octubre de 2026 respectivamente, que automatizan el reconocimiento, la explotación de credenciales y la exfiltración. Los servicios financieros están entre los sectores afectados. Las [recomendaciones del FBI](https://bleepingcomputer.com/news/security/fbi-urges-automated-defenses-against-ai-powered-cyberattacks) son lo básico, hecho rápido: automatizar la revocación de credenciales comprometidas, tokens de vida corta en lugar de credenciales de máquina persistentes, monitoreo de logs de identidad, límites de tasa en las APIs, menos servicios expuestos a internet, escaneo continuo de secretos y aprobación humana para las operaciones sensibles de las herramientas internas de IA. Cubrí los puntos de entrada y un método de prueba en [la sección ARTEX de mi nota sobre seguridad de productos construidos con IA](/portfolio/ai-built-product-security-poc) (en inglés). Para el plan, la lección es de tiempo: si un intruso puede pasar del primer acceso al acceso privilegiado en horas, una revisión trimestral de la exposición es demasiado lenta, y la detección y la revocación tienen que ser automáticas.

**La transición post-cuántica.** Es un programa de varios años, no una emergencia de 2027, y los hechos son menos dramáticos que los titulares. El NIST IR 8547 final dice deprecar los algoritmos vulnerables a la computación cuántica después de 2030 y prohibirlos después de 2035. El mínimo para 2027 es chico y concreto: terminar el inventario criptográfico, retirar RSA-1024 y menores, pedir a los proveedores hojas de ruta PQC por escrito y empezar a evaluar servicios PQC. El detalle, con fuentes, está en mi nota [Criptografía post-cuántica: estado de situación](/portfolio/criptografia-post-cuantica-2026-12).

## El plan que sobrevive a los eventos

Los eventos van a cambiar tus prioridades. Conviene decidir de antemano cómo.

- **Reservar capacidad.** Dejar sin comprometer entre el 15 y el 20 por ciento del presupuesto y del tiempo del equipo. Un plan sin margen se rompe en el primer incidente.
- **Escribir los disparadores.** Para cada uno de estos, registrar de antemano qué se va a hacer: un regulador publica una norma nueva que te toca; se vulnera a un proveedor crítico; una agencia emite una alerta sobre una amenaza que coincide con tu exposición; aparece una ruptura práctica y creíble de un estándar criptográfico; un cliente importante cambia sus requisitos. Algunas respuestas van a ser "leer, evaluar, sin cambios". Dejarlo escrito es el objetivo.
- **Revisar por trimestre, no por año.** Cada trimestre: qué cambió, qué movimos, qué descartamos a propósito. Compartir las respuestas con el directorio en una página.
- **Separar ruido de señal.** Usar fuentes primarias (reguladores, organismos de estándares, agencias) como base para replanificar, y tratar los anuncios de proveedores e investigadores como insumos a verificar. Las semanas post-cuánticas de noviembre mostraron por qué.

## Qué haría en las próximas dos semanas

1. Nombrar al responsable y aprobar la declaración de apetito de riesgo, si falta alguno de los dos.
2. Armar el calendario regulatorio de los mercados donde se opera, con un responsable por punto.
3. Hacer un barrido de exposición de un día: servicios expuestos a internet, credenciales de larga vida, secretos en pipelines.
4. Agendar dos ejercicios de mesa, uno sobre una intrusión automatizada.
5. Empezar el inventario criptográfico.
6. Fijar ya las fechas de revisión trimestral, antes de que enero llene el calendario.

Si querés una segunda mirada sobre un plan, trabajo con equipos de fintech y cripto como [CISO fraccional](/services), en [cumplimiento regulatorio y de VASP en Argentina, México y Brasil](/regulatory-coverage), y en diseño de programas de seguridad y GRC.

## Fuentes

- [NIST Cybersecurity Framework 2.0](https://www.nist.gov/cyberframework), NIST
- [Nuevas obligaciones para PSP en materia de ciberseguridad](https://www.marval.com/Publicacion/nuevas-obligaciones-para-psp-en-materia-de-ciberseguridad-17480), Marval; [Requisitos mínimos para la gestión y control de los riesgos de tecnología y seguridad de la información](https://www.bcra.gob.ar/archivos/Pdfs/Texord/t-rmgcti.pdf), BCRA
- [Nueva regulación del BCRA sobre gestión del riesgo de fraude (Com. "A" 8471)](https://abogados.com.ar/nueva-regulacion-del-bcra-sobre-gestion-del-riesgo-de-fraude-com-a-8471/39964), abogados.com.ar; [Comunicación "A" 8473](https://www.bcra.gob.ar/archivos/Pdfs/comytexord/A8473.pdf), BCRA
- [Comunicación "A" 8518 (texto ordenado de proveedores de servicios de pago, vigente desde 05/12/2026)](https://www.bcra.gob.ar/archivos/Pdfs/comytexord/A8518.pdf), BCRA
- [La CNV actualiza el régimen aplicable a los PSAV](https://abogados.com.ar/la-cnv-actualiza-el-regimen-aplicable-a-los-proveedores-de-servicios-de-activos-virtuales/40294), abogados.com.ar; [CNV: nuevas reglas para PSAV y su informe mensual](https://siap.blogdelcontador.com.ar/?p=117961), Blog del Contador
- [Brazil: BCB and CMN establish additional cyber security requirements](https://www.bakermckenzie.com/en/insights/brazil-bcb-and-cmn-establish-additional-cyber-security-requirements), Baker McKenzie; [Banco Central impõe mais governança, responsabilidade e resiliência operacional](https://convergenciadigital.com.br/seguranca/banco-central-impoe-mais-governanca-responsabilidade-e-resiliencia-operacional-a-seguranca-cibernetica-nas-instituicoes-financeiras/), Convergência Digital; [Resolução CMN 5.274/2025](https://www.normasbrasil.com.br/norma/resolucao-5274-2025_488277.html)
- [Alerta I-120526-PSA del FBI, 5 de dic. de 2026](https://www.defconlevel.com/alert/2026-12-05-federal-bureau-of-investigation-public-service-announcement-details-super-intelligence-enabled-attacks-on-government-and-private-sector), reproducida por Defcon Level; [FBI Releases PSA Regarding AI-Enabled Cyberattacks](https://www.securitymagazine.com/articles/102766-fbi-releases-psa-regarding-ai-enabled-cyberattacks), Security Magazine; [FBI urges automated defenses against AI-powered cyberattacks](https://bleepingcomputer.com/news/security/fbi-urges-automated-defenses-against-ai-powered-cyberattacks), BleepingComputer

*Esta nota es información general, no asesoría legal. La voy a actualizar a medida que evolucionen las normas y el panorama de amenazas.*
