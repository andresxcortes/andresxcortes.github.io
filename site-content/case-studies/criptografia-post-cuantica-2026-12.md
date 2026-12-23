---
title: "Criptografía post-cuántica: estado de situación, diciembre de 2026"
summary: "Qué dicen realmente NIST, el NCSC, la UE y las agencias de EE. UU., qué mostraron y qué no las semanas más ruidosas de 2026, y un plan: retirar RSA-1024 ya y empezar a evaluar servicios PQC en 2027."
type: "note"
status: "As of Dec 23, 2026 · in Spanish"
date: 2026-12-23
region: ["LatAm"]
services: ["Applied cryptography", "Security architecture", "Regulatory coverage"]
translation: "post-quantum-state-of-play-2026-12"
language: "Spanish"
featured: false
draft: false
---

Nadie ha roto RSA-2048 y no existe una computadora cuántica capaz de hacerlo. Las dos afirmaciones siguieron siendo ciertas durante las semanas más ruidosas de 2026. Lo que sí cambió es que los plazos oficiales se acortaron y que algunos resultados de investigación reales llegaron junto con muchos rumores. Esta nota separa los estándares y las guías de las agencias del ruido, y termina con un plan.

## Qué dicen los organismos que fijan estándares

- **NIST.** El [IR 8547](https://nvlpubs.nist.gov/nistpubs/ir/2026/NIST.IR.8547.pdf) final (octubre de 2026) establece que NIST «deprecará todos los algoritmos de firma digital vulnerables a la computación cuántica después de 2030» (traducción propia) y que los prohibirá después de 2035, con el mismo calendario para el establecimiento de claves. Sus tablas cubren RSA, ECDSA, EdDSA y Diffie-Hellman con 112 bits de seguridad o más, lo que incluye RSA-2048 y RSA-3072. NIST agrega que pasar del estándar a la integración completa «puede tomar entre 10 y 20 años», y acepta esquemas híbridos en los que al menos un componente esté aprobado.
- **NCSC (Reino Unido).** Tres fechas: para 2028, descubrir qué se usa y armar un plan; para 2031, completar las migraciones de mayor prioridad; para 2035, todo lo demás ([NCSC](https://www.ncsc.gov.uk/guidance/pqc-migration-timelines)).
- **Unión Europea.** La [hoja de ruta](https://digital-strategy.ec.europa.eu/en/library/coordinated-implementation-roadmap-transition-post-quantum-cryptography) de los Estados miembros pide empezar a fines de 2026, migrar los casos de alto riesgo cuanto antes y a más tardar a fines de 2030, y el resto para 2035 en la medida de lo posible.
- **Estados Unidos.** La Orden Ejecutiva 14412 (junio de 2026) fija, para los activos federales de alto valor, el establecimiento de claves post-cuántico para el 31 de diciembre de 2030 y las firmas para el 31 de diciembre de 2031 ([Help Net Security](https://www.helpnetsecurity.com/2026/10/28/nist-post-quantum-cryptography-migration-roadmap/)). Esas fechas obligan a los sistemas federales, no a las empresas privadas.
- **América Latina.** En esta revisión no encontré una norma post-cuántica del BCRA, la CNBV ni el Banco Central do Brasil. El ITI de Brasil dice que ICP-Brasil debería comenzar su migración alrededor de 2028 y tiene un grupo de trabajo sobre el tema ([Let's Money](https://letsmoney.com.br/noticias/iti-icp-brasil-criptografia-pos-quantica-2028/)). Por ahora, las referencias prácticas son NIST, el NCSC y la UE.

## A qué distancia está el hardware

En mayo de 2025, una [estimación](https://arxiv.org/abs/2505.15917) de Google Quantum AI ubicó a RSA-2048 al alcance de menos de un millón de cúbits con ruido trabajando menos de una semana, frente a los 20 millones de la estimación de 2019. Es una estimación de recursos, no una máquina. El propio [blog](https://blog.google/security/tracking-cost-of-quantum-factori/?hl=en) de Google señaló que los dispositivos con tasas de error relevantes tenían entonces del orden de 100 a 1.000 cúbits. Las estimaciones siguen bajando y nadie puede fechar la máquina. Por eso la guía se construye sobre el tiempo de migración (una década o más) y no sobre una predicción.

Lo primero en riesgo es la confidencialidad: alguien puede grabar hoy tráfico cifrado y descifrarlo más adelante. Las firmas importan cuando la máquina exista, salvo las claves que deben seguir siendo confiables durante años, como el firmware y las claves raíz. El cifrado simétrico y los hashes no son el problema.

## Las semanas ruidosas, ordenadas

**«La IA rompió RSA-2048» (fines de noviembre).**
- *No establecido:* un paper, un número factorizado o una afirmación de algún laboratorio. La BSI alemana habría calificado los rumores de infundados.
- *Confirmado:* el 2 de diciembre la oficina de ciberseguridad de la Casa Blanca, la NSA y CISA [señalaron](https://www.whitehouse.gov/wp-content/uploads/2026/12/Encryption-Statement.pdf) que empresas de IA estadounidenses habían revelado hallazgos que afectan a parte de la criptografía en uso, y que los avances recientes «no presentan una amenaza inmediata y generalizada» (traducción propia).

**Los papers de Anthropic sobre retículos (30 de noviembre).**
- *Confirmado:* cuatro papers teóricos, producidos con ayuda de modelos Claude no publicados, describen un algoritmo cuántico para algunos problemas de retículos modulares, la familia detrás de ML-KEM y ML-DSA. El Cryptography Incident Review Group, 21 criptógrafos que conocieron el trabajo antes de su publicación, [concluyó](https://www.techzine.eu/news/security/146175/anthropic-cracks-the-math-behind-pqc-but-practical-security-remains-intact/) que está muy lejos de ser práctico y recomendó seguir con la migración. La mejora aparece cuando crece el grado del retículo, mientras que ML-KEM y ML-DSA aumentan la seguridad subiendo el rango y manteniendo el grado en 256.
- *No establecido:* ningún ataque práctico contra los estándares. La propia Anthropic dice que los resultados no tienen consecuencias prácticas hoy y sigue considerando a ML-KEM y ML-DSA dos de los algoritmos de clave pública más fuertes ([Mobile World Live](https://www.mobileworldlive.com/ai-cloud/anthropic-ai-model-exposes-encryption-weaknesses/)).
- *Para retener:* una nueva línea de ataque contra un estándar joven es una razón para construir la capacidad de cambiar de algoritmo, no para detenerse.

**RSA-1024 (septiembre y noviembre).**
- *Confirmado:* un récord de factorización de 896 bits en septiembre y un [resultado de DeepMind](https://www.securityweek.com/google-deepminds-ai-agents-make-1024-bit-rsa-keys-cheaper-to-attack/amp/) en noviembre que repitió un ataque de falsificación de firmas de 1024 bits con 3,5 veces menos tiempo de CPU. Las mejoras de 1.600 y 30 veces que DeepMind cita para la falsificación y la factorización en lote son estimaciones teóricas ([PostQuantum.com](https://postquantum.com/security-pqc/deepmind-rsa-1024-attacks/)). Todo es clásico; no interviene ninguna computadora cuántica.
- *Lectura:* DeepMind dice que solo afecta a sistemas obsoletos de 1024 bits. Ese es justamente el punto: RSA-1024 es la parte de esta historia que es real hoy.

**El aviso de la NSA (2 de diciembre).**
- *Confirmado:* «Immediate Actions to Push Toward Post-Quantum» está dirigido a propietarios, operadores y proveedores de National Security Systems. Su orden de trabajo es visibilidad primero, luego las dependencias de TLS y de firma, luego habilitar capacidades mediante actualizaciones y, por último, contener lo que todavía no se puede corregir ([texto del aviso](https://aha.org/cybersecurity-government-intelligence-reports/2026-12-03-national-security-agency-cybersecurity-advisory-immediate-actions-push)).
- *Lectura:* es un mandato para sistemas de seguridad nacional y una lista de verificación útil para el resto, no un plazo nuevo para el sector privado.

## Tres preguntas para cualquier anuncio

1. **¿Clásico o cuántico?** Un récord sobre un número de 900 bits no es un evento cuántico.
2. **¿Qué algoritmo y qué tamaño de clave?** «RSA» sin tamaño dice poco. 1024 y 2048 son mundos distintos.
3. **¿Hay un paper, un número factorizado y alguien independiente que lo haya verificado?** Si la respuesta es un posteo y una respuesta, es un rumor.

## Qué hacer

**Ahora (primer trimestre de 2027)**
1. **Retirar RSA-1024 y todo lo que esté por debajo de 112 bits.** Revisar certificados, claves SSH, firma de código, mTLS con terceros e integraciones viejas. NIST dejó de aprobarlo para firmas hace años y 2026 lo volvió más barato de atacar.
2. **Verificar que ninguna interfaz de HSM o KMS firme datos sin formato.** La falsificación de septiembre habría pasado por una interfaz de firma sin formato.
3. **Armar un inventario criptográfico.** TLS, SSH, IPsec, autoridades certificantes, firma de código y de firmware, firma de JWT y de APIs, credenciales de identidad y claves de custodia y de billeteras. Marcar primero lo que debe seguir siendo confidencial o confiable más allá de 2035.
4. **Pasar a TLS 1.3** y habilitar el intercambio de claves híbrido (X25519MLKEM768) donde el producto ya lo ofrezca, empezando por los datos de larga vida útil.

**Durante 2027**
5. **Evaluar servicios PQC.** Pedir a los proveedores de KMS y HSM en la nube, CDN y terminadores TLS, VPN, PKI y firma una hoja de ruta por escrito: fechas de soporte de ML-KEM, ML-DSA y SLH-DSA (FIPS 203, 204 y 205) y estado de FIPS 140-3. Probar híbridos en una ruta no crítica y en un flujo de larga vida.
6. **Probar el tamaño.** Las firmas ML-DSA-65 pesan unos 3,3 KB frente a 256 bytes de RSA-2048. Los handshakes, los HSM, el firmware y los logs pueden no tolerarlo.
7. **Construir agilidad criptográfica.** Sin algoritmos fijos en el código, elecciones por configuración y un responsable por cada clave.
8. **Llevarlo a contratos y marcos.** Exigir una hoja de ruta PQC y agilidad de algoritmos en las compras nuevas, y vincular el inventario con los controles de criptografía que ya se reportan, como el Anexo A 8.24 de ISO 27001 y el requisito 12.3.3 de PCI DSS.

**2028 a 2030**
9. **Seguir las fechas.** Descubrimiento y plan completos para 2028 (NCSC), migraciones prioritarias entre 2030 y 2031 (NIST, UE, NCSC), y una regla interna: ningún despliegue nuevo de RSA o ECC de larga vida entra sin una ruta de migración.
10. **Usar solo algoritmos estandarizados.** Descartar esquemas propietarios «a prueba de cuánticos». La guía de la NSA se apoya en algoritmos estandarizados, no en la distribución cuántica de claves.

**Lo que me haría acelerar:** una ruptura práctica de ML-KEM o ML-DSA revisada por pares, una máquina cuántica demostrada a escala relevante, o una norma de un regulador ante el que se responda.

## Fuentes

- [Transition to Post-Quantum Cryptography Standards (NIST IR 8547)](https://nvlpubs.nist.gov/nistpubs/ir/2026/NIST.IR.8547.pdf), NIST, octubre de 2026
- [Timelines for migration to post-quantum cryptography](https://www.ncsc.gov.uk/guidance/pqc-migration-timelines), NCSC del Reino Unido
- [A Coordinated Implementation Roadmap for the Transition to Post-Quantum Cryptography](https://digital-strategy.ec.europa.eu/en/library/coordinated-implementation-roadmap-transition-post-quantum-cryptography), Comisión Europea y Estados miembros, junio de 2025
- [NIST starts the countdown to retire quantum-vulnerable encryption](https://www.helpnetsecurity.com/2026/10/28/nist-post-quantum-cryptography-migration-roadmap/), Help Net Security, 28 de octubre de 2026
- [How to factor 2048 bit RSA integers with less than a million noisy qubits](https://arxiv.org/abs/2505.15917), Craig Gidney, mayo de 2025; [Tracking the Cost of Quantum Factoring](https://blog.google/security/tracking-cost-of-quantum-factori/?hl=en), Google, 23 de mayo de 2025
- [Joint Statement on Recent Advances in Cryptographic and Cybersecurity Capabilities](https://www.whitehouse.gov/wp-content/uploads/2026/12/Encryption-Statement.pdf), ONCD, NSA y CISA, 2 de diciembre de 2026
- [Aviso de la NSA: Immediate Actions to Push Toward Post-Quantum](https://aha.org/cybersecurity-government-intelligence-reports/2026-12-03-national-security-agency-cybersecurity-advisory-immediate-actions-push), reproducido por la American Hospital Association
- [Anthropic cracks the math behind PQC, but practical security remains intact](https://www.techzine.eu/news/security/146175/anthropic-cracks-the-math-behind-pqc-but-practical-security-remains-intact/), Techzine; [Anthropic AI model exposes encryption weaknesses](https://www.mobileworldlive.com/ai-cloud/anthropic-ai-model-exposes-encryption-weaknesses/), Mobile World Live
- [Google DeepMind's AI Agents Make 1024-Bit RSA Keys Cheaper to Attack](https://www.securityweek.com/google-deepminds-ai-agents-make-1024-bit-rsa-keys-cheaper-to-attack/amp/), SecurityWeek; [DeepMind RSA-1024 attacks](https://postquantum.com/security-pqc/deepmind-rsa-1024-attacks/), PostQuantum.com
- [ICP-Brasil deve iniciar troca pós-quântica em 2028, diz ITI](https://letsmoney.com.br/noticias/iti-icp-brasil-criptografia-pos-quantica-2028/), Let's Money

*Divulgación: Anthropic publicó uno de los resultados de investigación que se discuten aquí y también es la empresa que desarrolla el asistente de IA usado para investigar y redactar esta nota. Voy a actualizarla a medida que evolucione la guía.*
