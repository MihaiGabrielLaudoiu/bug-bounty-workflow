# Bug Bounty Workflow — Metodología ética y primero el scope (Plantillas)

[English](README.md) | [Español](README.es.md)

[![License: AGPL-3.0](https://img.shields.io/badge/License-AGPL--3.0-blue.svg)](LICENSE)
[![Ethics](https://img.shields.io/badge/Scope-primero-success.svg)](docs/ethics-and-scope.md)
[![Templates](https://img.shields.io/badge/Plantillas-Markdown-083fa1.svg)](templates/)

**Solo metodología y plantillas.** Este repositorio es un flujo de trabajo genérico y reutilizable para la investigación responsable de vulnerabilidades en programas de bug bounty *autorizados*: cómo leer un scope, cómo trabajar un objetivo a la vez, cómo registrar una hipótesis y una prueba de concepto reproducible, y cómo escribir un informe que el equipo de triage pueda usar. **No contiene nombres de programas, dominios, hallazgos, PoCs ni datos de clientes.** Eso se queda en local y lo excluye el [`.gitignore`](.gitignore).

---

## Por qué

La mayoría de los errores en bounty son de proceso, no técnicos:

- probar assets fuera de scope "solo para comprobar";
- llevar cinco programas a la vez y perder la pista de qué reglas aplican a cuál;
- encontrar un fallo sin rastro de evidencias, así que no se puede reportar ni defender;
- escribir un informe que describe un mecanismo en lugar de un impacto;
- pasar de la investigación al daño: acceder a datos más allá de tus propias cuentas, denegación de servicio, ingeniería social.

Este flujo existe para evitarlos. El conjunto de reglas es corto y no negociable.

---

## Reglas básicas

1. **Solo assets listados en el scope.** La curiosidad no amplía el scope.
2. **Solo tus propias cuentas.** Nunca accedas, modifiques ni exportes datos de otro usuario.
3. **Nada de denegación de servicio, spam, ingeniería social ni acceso físico.**
4. **Un hallazgo, un fichero, una PoC reproducible.** Sin reproducción, no hay informe.
5. **Si dudas, no pruebes; pregunta al programa** por su canal oficial.
6. **Si encuentras datos personales ajenos, detente** y reporta la exposición por el canal del programa sin conservarlos.

---

## Flujo de trabajo

```mermaid
flowchart TD
    A[Elige UN programa] --> B[Scope card<br/>léela entera, fecha y firma]
    B -->|scope poco claro| Q[Pregunta al programa<br/>por el canal oficial]
    B -->|claro| C[Setup: cuentas de prueba propias<br/>proxy grabando desde el minuto cero]
    C --> D[Checklist de recon<br/>assets, fingerprint, superficies]
    D --> E[Una hipótesis escrita<br/>predicción falsable]
    E -->|la predicción falla| X[Registrar como descartada<br/>con motivo]
    E -->|la predicción se cumple| F[PoC mínima reproducible]
    F --> G[Impacto: a quién afecta y cuánto]
    G -->|impacto bajo o nulo| X
    G -->|impacto real| H[Informe desde plantilla<br/>releer contra Fuera de alcance]
    H --> I[Enviar y seguir<br/>triage, duplicado, resuelto]
    X --> J[Log de sesión y lecciones]
    I --> J
```

Cada paso tiene una plantilla en [`templates/`](templates/) y una nota más larga en [`docs/`](docs/).

---

## Estructura del repositorio

```
templates/
  scope-card.md          # una por programa, rellenada ANTES de probar
  recon-checklist.md     # descubrimiento de assets y fingerprint
  finding.md             # una por hipótesis; estado: idea → probando → reportado → triage
  report.md              # el informe enviado
  session-log.md         # cronología de una sesión de pruebas
docs/
  workflow.md            # el método, fase a fase
  ethics-and-scope.md    # las reglas y cómo leer una policy
  surfaces.md            # dónde suelen aparecer los fallos, de forma genérica
```

Directorios solo locales (fuera de este repo): copias rellenadas de `scope-card/`, `findings/`, `evidence/` y `programs.md`.

---

## Decisiones de diseño

- **Scope card primero.** La ficha se escribe desde la página de policy del programa, se fecha y se relee antes de cada sesión. Lo que no está explícitamente en scope está fuera de scope.
- **Proxy antes de la primera petición.** Grabar desde el minuto cero permite respaldar cada afirmación con un intercambio capturado. Un fallo que no puedes demostrar con evidencia todavía no es un hallazgo.
- **Hipótesis falsables.** Cada hipótesis enuncia una predicción ("si envío X a Y, espero Z; si Z no ocurre, la idea muere"). Las ideas descartadas también se registran, para no repetir callejones sin salida.
- **Impacto antes que severidad.** La severidad es consecuencia del impacto. La plantilla de informe pregunta "¿qué gana un atacante real?" antes de cualquier campo CVSS.
- **Determinismo.** Una PoC que funciona "a veces" no es una PoC. Los pasos van numerados y se reproducen desde un estado limpio.
- **Los datos locales se quedan en local.** Las plantillas son públicas; las copias rellenadas, no.

---

## Herramientas (genéricas)

| Necesidad | Herramienta habitual |
|---|---|
| Proxy interceptor | mitmproxy (`mitmweb`) o Burp Suite Community |
| Cliente de prueba aislado | Contenedor o VM con snapshots |
| Evidencias de sesión | Export HAR, capturas, grabaciones cortas de pantalla |
| Notas y hallazgos | Markdown plano en un directorio privado |

Los comandos de instalación dependen de tu distribución; las plantillas no asumen ninguna.

---

## Alcance de este repo

- Incluido: metodología, checklists, plantillas, notas de ética y scope.
- No incluido: nombres o policies de programas, listas de objetivos, hallazgos, PoCs, capturas de tráfico, capturas de cuentas reales, ni nada que identifique a un tercero.

---

## Software de terceros

Las herramientas citadas (mitmproxy, Burp Suite y otras) pertenecen a sus autores y conservan sus licencias. Este repositorio no incluye su código.

## Aviso

Solo para pruebas de seguridad autorizadas. Usa estas plantillas únicamente en programas cuya policy permita tu actividad y contra assets de su scope. El autor no se responsabiliza de usos indebidos. No es asesoramiento legal; lee la policy de cada programa.

## Licencia

Documentación y plantillas: [AGPL-3.0](LICENSE).
