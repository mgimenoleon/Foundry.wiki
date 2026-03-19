<html>
<body>
<!--StartFragment--><html><head></head><body><h1>🏗️ Guía Completa: Construir un Sistema Multi-Agente con Microsoft Foundry</h1>
<h2>Un caso de uso innovador, paso a paso, para alguien que empieza desde cero</h2>
<hr>
<h2>📋 Índice</h2>
<ol>
<li><a href="https://claude.ai/chat/b4077571-b79f-4112-8772-75daa28184c8#1-qu%C3%A9-vamos-a-construir">¿Qué vamos a construir?</a></li>
<li><a href="https://claude.ai/chat/b4077571-b79f-4112-8772-75daa28184c8#2-conceptos-clave">Conceptos que necesitas entender (explicados sin jerga)</a></li>
<li><a href="https://claude.ai/chat/b4077571-b79f-4112-8772-75daa28184c8#3-prerrequisitos">Lo que necesitas antes de empezar</a></li>
<li><a href="https://claude.ai/chat/b4077571-b79f-4112-8772-75daa28184c8#4-crear-espacio-de-trabajo">Crear tu espacio de trabajo en Foundry</a></li>
<li><a href="https://claude.ai/chat/b4077571-b79f-4112-8772-75daa28184c8#5-dise%C3%B1ar-agentes">Diseñar los agentes especializados</a></li>
<li><a href="https://claude.ai/chat/b4077571-b79f-4112-8772-75daa28184c8#6-conectar-herramientas">Conectar los agentes con herramientas (MCP y A2A)</a></li>
<li><a href="https://claude.ai/chat/b4077571-b79f-4112-8772-75daa28184c8#7-workflow-visual">Construir el workflow visual multi-agente</a></li>
<li><a href="https://claude.ai/chat/b4077571-b79f-4112-8772-75daa28184c8#8-human-in-the-loop">Añadir Human-in-the-Loop (aprobación humana)</a></li>
<li><a href="https://claude.ai/chat/b4077571-b79f-4112-8772-75daa28184c8#9-protocolo-a2a">Conectar con agentes externos vía protocolo A2A</a></li>
<li><a href="https://claude.ai/chat/b4077571-b79f-4112-8772-75daa28184c8#10-voice-live">Activar Voice Live (voz en tiempo real)</a></li>
<li><a href="https://claude.ai/chat/b4077571-b79f-4112-8772-75daa28184c8#11-observabilidad">Observabilidad: ver qué hace tu sistema por dentro</a></li>
<li><a href="https://claude.ai/chat/b4077571-b79f-4112-8772-75daa28184c8#12-paquetizar">Cómo paquetizar esto para venderlo a otras empresas</a></li>
<li><a href="https://claude.ai/chat/b4077571-b79f-4112-8772-75daa28184c8#13-resumen">Resumen de todas las funcionalidades tocadas</a></li>
<li><a href="https://claude.ai/chat/b4077571-b79f-4112-8772-75daa28184c8#14-recursos">Recursos y enlaces</a></li>
</ol>
<hr>
<h2>1. ¿Qué vamos a construir?</h2>
<h3>El caso de uso: "Asistente Inteligente de Onboarding de Empleados"</h3>
<p>Imagina que una empresa contrata a 50 personas nuevas cada mes. El proceso de onboarding requiere coordinar IT (crear cuentas, dar accesos), RRHH (contratos, beneficios, formación), Facilities (asignar puesto, tarjeta de acceso) y el manager directo (plan de trabajo, mentor).</p>
<p>Hoy, todo esto se hace con emails, tickets manuales y hojas de Excel. Es lento, propenso a errores, y la experiencia del nuevo empleado es caótica.</p>
<p><strong>Nuestra solución</strong>: Un sistema de agentes de IA donde cada departamento tiene su propio agente especializado, y un agente orquestador coordina todo el proceso automáticamente. El nuevo empleado (o RRHH) simplemente habla con el sistema — incluso por voz — y todo se ejecuta en paralelo.</p>
<h3>¿Por qué este caso es innovador y paquetizable?</h3>
<ul>
<li><strong>Toda empresa del mundo hace onboarding</strong>. Es un problema universal.</li>
<li><strong>Es multi-departamental</strong>, lo que obliga a usar múltiples agentes que se coordinan.</li>
<li><strong>Requiere aprobación humana</strong> en ciertos pasos (firma de contrato, accesos de seguridad), lo que demuestra Human-in-the-Loop.</li>
<li><strong>Se puede conectar con sistemas externos</strong> (SAP, ServiceNow, Workday) via protocolo A2A, demostrando interoperabilidad.</li>
<li><strong>La voz es natural</strong> para el nuevo empleado que pregunta "¿Ya tengo mi portátil?" mientras camina por la oficina.</li>
<li><strong>Es replicable</strong>: cambias las instrucciones y herramientas, y sirve para cualquier empresa.</li>
</ul>
<h3>Arquitectura del sistema</h3>
<pre><code>                    ┌─────────────────────┐
                    │   EMPLEADO NUEVO    │
                    │  (chat, voz, Teams) │
                    └─────────┬───────────┘
                              │
                    ┌─────────▼───────────┐
                    │  AGENTE ORQUESTADOR │ ← Coordina todo el proceso
                    │   (Workflow Agent)  │
                    └──┬───┬───┬───┬──────┘
                       │   │   │   │
          ┌────────────┘   │   │   └────────────┐
          │                │   │                │
    ┌─────▼─────┐  ┌──────▼───▼──┐  ┌──────────▼────┐  ┌──────────┐
    │ Agente IT │  │ Agente RRHH │  │ Agente Facil. │  │ Agente   │
    │           │  │             │  │               │  │ Externo  │
    │ • Cuentas │  │ • Contrato  │  │ • Puesto      │  │ (A2A)    │
    │ • Accesos │  │ • Beneficios│  │ • Tarjeta     │  │ SAP/     │
    │ • Equipos │  │ • Formación │  │ • Parking     │  │ Workday  │
    └───────────┘  └─────────────┘  └───────────────┘  └──────────┘
</code></pre>
<hr>
<h2>2. Conceptos clave (explicados sin jerga técnica)</h2>
<p>Antes de tocar nada, necesitas entender 8 conceptos. Aquí van explicados como si estuvieras en una cafetería:</p>
<h3>¿Qué es un Agente de IA?</h3>
<p>Es un programa que puede <strong>pensar, decidir y actuar</strong>. A diferencia de un chatbot simple que solo responde preguntas, un agente puede:</p>
<ul>
<li>Leer un email y decidir qué hacer con él</li>
<li>Llamar a otros sistemas para obtener o cambiar datos</li>
<li>Coordinar con otros agentes</li>
<li>Pedir aprobación a un humano cuando algo es delicado</li>
</ul>
<p><strong>Ejemplo</strong>: Le dices "Prepara el onboarding de María García, que empieza el lunes como diseñadora". El agente no solo responde "ok", sino que lanza las acciones: crea la cuenta de email, solicita el portátil, genera el contrato, y reserva un puesto.</p>
<h3>¿Qué es Microsoft Foundry?</h3>
<p>Es la "fábrica de agentes" de Microsoft. Un sitio web (ai.azure.com) donde puedes:</p>
<ul>
<li>Crear agentes sin escribir código (arrastrando cajitas)</li>
<li>O con código (Python, C#, etc.)</li>
<li>Conectarlos entre sí</li>
<li>Ver qué están haciendo en tiempo real</li>
<li>Desplegarlos de forma segura</li>
</ul>
<p>Piensa en Foundry como un taller donde construyes, pruebas y gestionas tus agentes.</p>
<h3>¿Qué es un Workflow (flujo de trabajo)?</h3>
<p>Es el <strong>mapa</strong> que dice en qué orden trabajan los agentes. Por ejemplo:</p>
<ol>
<li>Primero el agente de RRHH genera el contrato</li>
<li>Luego espera a que el empleado lo firme (Human-in-the-Loop)</li>
<li>En paralelo, el agente de IT crea las cuentas y el de Facilities reserva el puesto</li>
<li>Cuando todo está listo, el orquestador notifica al manager</li>
</ol>
<p>En Foundry puedes diseñar este workflow <strong>visualmente</strong> (arrastrando cajas) o en <strong>código YAML</strong>.</p>
<h3>¿Qué es el protocolo A2A (Agent-to-Agent)?</h3>
<p>Es un <strong>idioma estándar</strong> que permite que agentes de diferentes empresas o plataformas hablen entre sí. Es como el inglés de los agentes: no importa si un agente fue construido con Microsoft, Google, o LangChain — si ambos "hablan" A2A, pueden colaborar.</p>
<p><strong>Ejemplo</strong>: Tu agente de onboarding puede llamar a un agente de SAP SuccessFactors que está en otra empresa/plataforma para verificar datos del nuevo empleado.</p>
<h3>¿Qué es MCP (Model Context Protocol)?</h3>
<p>Si A2A es el idioma entre agentes, <strong>MCP</strong> es el idioma entre un agente y sus herramientas. Permite que un agente se conecte a bases de datos, APIs, SharePoint, Slack, etc. de forma estandarizada. Foundry tiene acceso a más de 1,400 conectores MCP.</p>
<h3>¿Qué es Human-in-the-Loop (HITL)?</h3>
<p>Es cuando el agente <strong>se detiene y espera</strong> la aprobación de un humano antes de continuar. No todo debe ser automático — firmar un contrato, dar acceso a sistemas de seguridad, o aprobar una compra requieren que una persona diga "sí, adelante".</p>
<h3>¿Qué es Voice Live?</h3>
<p>Es la tecnología que permite que tu agente <strong>hable y escuche</strong> en tiempo real. El empleado nuevo puede llamar y preguntar "¿Ya me asignaron portátil?" y el agente le responde hablando, igual que una persona.</p>
<h3>¿Qué es Observabilidad?</h3>
<p>Es poder ver <strong>exactamente</strong> qué hizo tu sistema: qué agente se activó, qué herramientas llamó, cuánto tardó, qué decidió y por qué. Es como tener cámaras de seguridad dentro de tu sistema de IA.</p>
<hr>
<h2>3. Prerrequisitos</h2>
<h3>Lo que necesitas (sin experiencia previa)</h3>

Qué necesitas | Cómo conseguirlo | Coste
-- | -- | --
Cuenta de Microsoft Azure | Ve a azure.microsoft.com y crea una cuenta | Gratis los primeros 30 días con 200$ de crédito
Navegador web moderno | Chrome, Edge, Firefox (ya lo tienes) | Gratis
Micrófono (para probar voz) | El de tu portátil sirve | Ya lo tienes
Python 3.10+ (opcional, solo si quieres código) | python.org/downloads | Gratis
Visual Studio Code (opcional, solo si quieres código) | code.visualstudio.com | Gratis


<hr>
<h2>14. Recursos y enlaces</h2>
<h3>Documentación oficial</h3>
<ul>
<li><strong>Portal de Foundry</strong>: <a href="https://ai.azure.com/">ai.azure.com</a></li>
<li><strong>Quickstart de agentes</strong>: <a href="https://learn.microsoft.com/azure/foundry/agents/quickstart">learn.microsoft.com/azure/foundry/agents/quickstart</a></li>
<li><strong>Workflow multi-agente blog</strong>: <a href="https://devblogs.microsoft.com/foundry/introducing-multi-agent-workflows-in-foundry-agent-service/">devblogs.microsoft.com/foundry/introducing-multi-agent-workflows</a></li>
<li><strong>A2A en Foundry</strong>: <a href="https://learn.microsoft.com/azure/foundry/agents/how-to/tools/agent-to-agent">learn.microsoft.com/azure/foundry/agents/how-to/tools/agent-to-agent</a></li>
<li><strong>Voice Live quickstart</strong>: <a href="https://learn.microsoft.com/azure/ai-services/speech-service/voice-live-agents-quickstart">learn.microsoft.com/azure/ai-services/speech-service/voice-live-agents-quickstart</a></li>
<li><strong>Agent Framework GitHub</strong>: <a href="https://github.com/microsoft/agent-framework">github.com/microsoft/agent-framework</a></li>
<li><strong>Voice Live samples</strong>: <a href="https://github.com/microsoft-foundry/voicelive-samples">github.com/microsoft-foundry/voicelive-samples</a></li>
</ul>
<h3>Formación gratuita</h3>
<ul>
<li><strong>AI Agents for Beginners</strong> (curso de Microsoft)</li>
<li><strong>AI Builder's Guide to Agent Development</strong> (whitepaper)</li>
<li><strong>Discord de Microsoft AI</strong> (comunidad de 25,000+ desarrolladores)</li>
</ul>
<h3>Estado actual (marzo 2026)</h3>
<ul>
<li>Foundry Agent Service: <strong>GA (disponibilidad general)</strong> ✅</li>
<li>Workflows multi-agente: <strong>Public Preview</strong> 🔶</li>
<li>Voice Live: <strong>Public Preview</strong> 🔶</li>
<li>A2A Tool: <strong>Public Preview</strong> 🔶</li>
<li>Evaluaciones: <strong>GA</strong> ✅</li>
<li>Hosted Agents: <strong>Preview</strong> 🔶</li>
</ul>
<hr>
<p><em>Documento generado con Claude · Marzo 2026 · Basado en documentación oficial de Microsoft Foundry</em></p></body></html><!--EndFragment-->
</body>
</html># 🏗️ Guía Completa: Construir un Sistema Multi-Agente con Microsoft Foundry

## Un caso de uso innovador, paso a paso, para alguien que empieza desde cero

---

## 📋 Índice

1. [[¿Qué vamos a construir?](https://claude.ai/chat/b4077571-b79f-4112-8772-75daa28184c8#1-qu%C3%A9-vamos-a-construir)](#1-qué-vamos-a-construir)
2. [[Conceptos que necesitas entender (explicados sin jerga)](https://claude.ai/chat/b4077571-b79f-4112-8772-75daa28184c8#2-conceptos-clave)](#2-conceptos-clave)
3. [[Lo que necesitas antes de empezar](https://claude.ai/chat/b4077571-b79f-4112-8772-75daa28184c8#3-prerrequisitos)](#3-prerrequisitos)
4. [[Crear tu espacio de trabajo en Foundry](https://claude.ai/chat/b4077571-b79f-4112-8772-75daa28184c8#4-crear-espacio-de-trabajo)](#4-crear-espacio-de-trabajo)
5. [[Diseñar los agentes especializados](https://claude.ai/chat/b4077571-b79f-4112-8772-75daa28184c8#5-dise%C3%B1ar-agentes)](#5-diseñar-agentes)
6. [[Conectar los agentes con herramientas (MCP y A2A)](https://claude.ai/chat/b4077571-b79f-4112-8772-75daa28184c8#6-conectar-herramientas)](#6-conectar-herramientas)
7. [[Construir el workflow visual multi-agente](https://claude.ai/chat/b4077571-b79f-4112-8772-75daa28184c8#7-workflow-visual)](#7-workflow-visual)
8. [[Añadir Human-in-the-Loop (aprobación humana)](https://claude.ai/chat/b4077571-b79f-4112-8772-75daa28184c8#8-human-in-the-loop)](#8-human-in-the-loop)
9. [[Conectar con agentes externos vía protocolo A2A](https://claude.ai/chat/b4077571-b79f-4112-8772-75daa28184c8#9-protocolo-a2a)](#9-protocolo-a2a)
10. [[Activar Voice Live (voz en tiempo real)](https://claude.ai/chat/b4077571-b79f-4112-8772-75daa28184c8#10-voice-live)](#10-voice-live)
11. [[Observabilidad: ver qué hace tu sistema por dentro](https://claude.ai/chat/b4077571-b79f-4112-8772-75daa28184c8#11-observabilidad)](#11-observabilidad)
12. [[Cómo paquetizar esto para venderlo a otras empresas](https://claude.ai/chat/b4077571-b79f-4112-8772-75daa28184c8#12-paquetizar)](#12-paquetizar)
13. [[Resumen de todas las funcionalidades tocadas](https://claude.ai/chat/b4077571-b79f-4112-8772-75daa28184c8#13-resumen)](#13-resumen)
14. [[Recursos y enlaces](https://claude.ai/chat/b4077571-b79f-4112-8772-75daa28184c8#14-recursos)](#14-recursos)

---

## 1. ¿Qué vamos a construir?

### El caso de uso: "Asistente Inteligente de Onboarding de Empleados"

Imagina que una empresa contrata a 50 personas nuevas cada mes. El proceso de onboarding requiere coordinar IT (crear cuentas, dar accesos), RRHH (contratos, beneficios, formación), Facilities (asignar puesto, tarjeta de acceso) y el manager directo (plan de trabajo, mentor).

Hoy, todo esto se hace con emails, tickets manuales y hojas de Excel. Es lento, propenso a errores, y la experiencia del nuevo empleado es caótica.

**Nuestra solución**: Un sistema de agentes de IA donde cada departamento tiene su propio agente especializado, y un agente orquestador coordina todo el proceso automáticamente. El nuevo empleado (o RRHH) simplemente habla con el sistema — incluso por voz — y todo se ejecuta en paralelo.

### ¿Por qué este caso es innovador y paquetizable?

- **Toda empresa del mundo hace onboarding**. Es un problema universal.
- **Es multi-departamental**, lo que obliga a usar múltiples agentes que se coordinan.
- **Requiere aprobación humana** en ciertos pasos (firma de contrato, accesos de seguridad), lo que demuestra Human-in-the-Loop.
- **Se puede conectar con sistemas externos** (SAP, ServiceNow, Workday) via protocolo A2A, demostrando interoperabilidad.
- **La voz es natural** para el nuevo empleado que pregunta "¿Ya tengo mi portátil?" mientras camina por la oficina.
- **Es replicable**: cambias las instrucciones y herramientas, y sirve para cualquier empresa.

### Arquitectura del sistema

```
                    ┌─────────────────────┐
                    │   EMPLEADO NUEVO    │
                    │  (chat, voz, Teams) │
                    └─────────┬───────────┘
                              │
                    ┌─────────▼───────────┐
                    │  AGENTE ORQUESTADOR │ ← Coordina todo el proceso
                    │   (Workflow Agent)  │
                    └──┬───┬───┬───┬──────┘
                       │   │   │   │
          ┌────────────┘   │   │   └────────────┐
          │                │   │                │
    ┌─────▼─────┐  ┌──────▼───▼──┐  ┌──────────▼────┐  ┌──────────┐
    │ Agente IT │  │ Agente RRHH │  │ Agente Facil. │  │ Agente   │
    │           │  │             │  │               │  │ Externo  │
    │ • Cuentas │  │ • Contrato  │  │ • Puesto      │  │ (A2A)    │
    │ • Accesos │  │ • Beneficios│  │ • Tarjeta     │  │ SAP/     │
    │ • Equipos │  │ • Formación │  │ • Parking     │  │ Workday  │
    └───────────┘  └─────────────┘  └───────────────┘  └──────────┘
```

---

## 2. Conceptos clave (explicados sin jerga técnica)

Antes de tocar nada, necesitas entender 8 conceptos. Aquí van explicados como si estuvieras en una cafetería:

### ¿Qué es un Agente de IA?

Es un programa que puede **pensar, decidir y actuar**. A diferencia de un chatbot simple que solo responde preguntas, un agente puede:
- Leer un email y decidir qué hacer con él
- Llamar a otros sistemas para obtener o cambiar datos
- Coordinar con otros agentes
- Pedir aprobación a un humano cuando algo es delicado

**Ejemplo**: Le dices "Prepara el onboarding de María García, que empieza el lunes como diseñadora". El agente no solo responde "ok", sino que lanza las acciones: crea la cuenta de email, solicita el portátil, genera el contrato, y reserva un puesto.

### ¿Qué es Microsoft Foundry?

Es la "fábrica de agentes" de Microsoft. Un sitio web (ai.azure.com) donde puedes:
- Crear agentes sin escribir código (arrastrando cajitas)
- O con código (Python, C#, etc.)
- Conectarlos entre sí
- Ver qué están haciendo en tiempo real
- Desplegarlos de forma segura

Piensa en Foundry como un taller donde construyes, pruebas y gestionas tus agentes.

### ¿Qué es un Workflow (flujo de trabajo)?

Es el **mapa** que dice en qué orden trabajan los agentes. Por ejemplo:
1. Primero el agente de RRHH genera el contrato
2. Luego espera a que el empleado lo firme (Human-in-the-Loop)
3. En paralelo, el agente de IT crea las cuentas y el de Facilities reserva el puesto
4. Cuando todo está listo, el orquestador notifica al manager

En Foundry puedes diseñar este workflow **visualmente** (arrastrando cajas) o en **código YAML**.

### ¿Qué es el protocolo A2A (Agent-to-Agent)?

Es un **idioma estándar** que permite que agentes de diferentes empresas o plataformas hablen entre sí. Es como el inglés de los agentes: no importa si un agente fue construido con Microsoft, Google, o LangChain — si ambos "hablan" A2A, pueden colaborar.

**Ejemplo**: Tu agente de onboarding puede llamar a un agente de SAP SuccessFactors que está en otra empresa/plataforma para verificar datos del nuevo empleado.

### ¿Qué es MCP (Model Context Protocol)?

Si A2A es el idioma entre agentes, **MCP** es el idioma entre un agente y sus herramientas. Permite que un agente se conecte a bases de datos, APIs, SharePoint, Slack, etc. de forma estandarizada. Foundry tiene acceso a más de 1,400 conectores MCP.

### ¿Qué es Human-in-the-Loop (HITL)?

Es cuando el agente **se detiene y espera** la aprobación de un humano antes de continuar. No todo debe ser automático — firmar un contrato, dar acceso a sistemas de seguridad, o aprobar una compra requieren que una persona diga "sí, adelante".

### ¿Qué es Voice Live?

Es la tecnología que permite que tu agente **hable y escuche** en tiempo real. El empleado nuevo puede llamar y preguntar "¿Ya me asignaron portátil?" y el agente le responde hablando, igual que una persona.

### ¿Qué es Observabilidad?

Es poder ver **exactamente** qué hizo tu sistema: qué agente se activó, qué herramientas llamó, cuánto tardó, qué decidió y por qué. Es como tener cámaras de seguridad dentro de tu sistema de IA.

---

## 3. Prerrequisitos

### Lo que necesitas (sin experiencia previa)

| Qué necesitas | Cómo conseguirlo | Coste |
|---|---|---|
| **Cuenta de Microsoft Azure** | Ve a azure.microsoft.com y crea una cuenta | Gratis los primeros 30 días con 200$ de crédito |
| **Navegador web moderno** | Chrome, Edge, Firefox (ya lo tienes) | Gratis |
| **Micrófono** (para probar voz) | El de tu portátil sirve | Ya lo tienes |
| **Python 3.10+** (opcional, solo si quieres código) | python.org/downloads | Gratis |
| **Visual Studio Code** (opcional, solo si quieres código) | code.visualstudio.com | Gratis |

### Crear tu cuenta de Azure (paso a paso)

1. Ve a **azure.microsoft.com/free**
2. Haz clic en "Empezar gratis"
3. Inicia sesión con tu cuenta de Microsoft (la misma de Outlook/Hotmail) o crea una nueva
4. Introduce datos de tarjeta (no te cobrarán durante el período gratuito)
5. Acepta los términos → tu cuenta está lista

---

## 4. Crear tu espacio de trabajo en Foundry

### 4.1 — Entrar al portal de Foundry

1. Abre **ai.azure.com** en tu navegador
2. Inicia sesión con tu cuenta de Azure
3. Asegúrate de que el toggle **"New Foundry"** en la barra superior está **activado (ON)**. Esto es importante — estamos usando la versión nueva, no la clásica.

### 4.2 — Crear tu primer proyecto

1. En la página de inicio, haz clic en **"Create an agent"** (es el flujo más rápido)
2. Te pedirá un **nombre de proyecto** → escribe algo como `onboarding-multiagente`
3. Si quieres elegir la región, haz clic en "Advanced options" → selecciona **East US 2** o **Sweden Central** (tienen más modelos disponibles)
4. Haz clic en **Create** y espera 2-3 minutos mientras se crean los recursos
5. Cuando termine, aterrizarás en el **Agent Playground** — tu taller de trabajo

### 4.3 — Desplegar un modelo de IA

Tu proyecto necesita al menos un modelo para que los agentes puedan "pensar". El sistema te habrá pre-seleccionado uno, pero vamos a asegurarnos:

1. En el menú izquierdo, ve a **Build → Models + Endpoints**
2. Si no hay ningún modelo desplegado, haz clic en **"+ Deploy model"**
3. Selecciona **gpt-4.1-mini** (buena relación calidad/precio para empezar)
4. Dale un nombre al despliegue (déjalo por defecto está bien)
5. Haz clic en **Deploy**

> 💡 **Tip**: Para nuestro caso de uso, un solo modelo es suficiente para empezar. Más adelante puedes desplegar modelos más potentes (GPT-5.2, Claude Sonnet) para agentes que necesiten razonamiento más profundo.

---

## 5. Diseñar los agentes especializados

Ahora vamos a crear los 4 agentes de nuestro sistema. Cada uno será un **Prompt Agent** (sin código, configurado directamente en el portal).

### 5.1 — Agente Orquestador (el jefe)

1. En el menú izquierdo: **Build → Agents**
2. Haz clic en **"Create agent"**
3. **Nombre**: `Orquestador-Onboarding`
4. En **Instructions** (el corazón del agente), escribe:

```
Eres el coordinador del proceso de onboarding de nuevos empleados.

Tu trabajo es:
1. Recibir los datos del nuevo empleado (nombre, puesto, departamento, 
   fecha de inicio, manager directo).
2. Coordinar el proceso completo activando los agentes especializados 
   en el orden correcto.
3. Hacer seguimiento del estado de cada tarea.
4. Informar al empleado y a RRHH del progreso.
5. Escalar si algo se bloquea más de 24 horas.

Reglas:
- El contrato DEBE estar firmado antes de crear cuentas de IT.
- IT y Facilities pueden trabajar EN PARALELO una vez firmado el contrato.
- Siempre confirma los datos con el usuario antes de lanzar el proceso.
- Responde siempre en español.
- Sé proactivo: si algo falta, pregunta.
```

5. Selecciona el modelo que desplegaste (gpt-4.1-mini)
6. Haz clic en **Create**

### 5.2 — Agente de RRHH

Repite el proceso de crear agente con:

- **Nombre**: `Agente-RRHH`
- **Instructions**:

```
Eres el agente de Recursos Humanos para el proceso de onboarding.

Tus responsabilidades:
1. Generar el contrato de trabajo con los datos del empleado.
2. Enviar el contrato para firma digital.
3. Configurar los beneficios según el puesto y nivel.
4. Programar las sesiones de formación obligatorias (seguridad, compliance, 
   cultura empresarial).
5. Crear la ficha del empleado en el sistema de RRHH.

Información que necesitas para trabajar:
- Nombre completo del empleado
- DNI/NIE
- Puesto y departamento
- Salario bruto anual
- Fecha de inicio
- Tipo de contrato (indefinido, temporal, prácticas)

Si te falta algún dato, indícalo claramente.
Cuando generes el contrato, devuelve un resumen con los puntos clave.
Siempre responde en español.
```

### 5.3 — Agente de IT

- **Nombre**: `Agente-IT`
- **Instructions**:

```
Eres el agente de IT para el proceso de onboarding.

Tus responsabilidades:
1. Crear la cuenta de email corporativo (formato: nombre.apellido@empresa.com).
2. Asignar licencias de software según el puesto:
   - Todos: Microsoft 365, Teams, SharePoint
   - Diseñadores: Adobe Creative Cloud, Figma
   - Desarrolladores: GitHub Enterprise, VS Code licencia, Azure DevOps
   - Managers: Power BI Pro, Project
3. Configurar accesos VPN si el puesto es remoto o híbrido.
4. Asignar equipo informático:
   - Portátil estándar o portátil de alto rendimiento según puesto
   - Monitor externo si el puesto es presencial
   - Periféricos (ratón, teclado, auriculares)
5. Crear ticket de preparación del equipo con 5 días de antelación.

Devuelve siempre un checklist con el estado de cada tarea.
Si necesitas aprobación de seguridad para accesos especiales, indícalo.
Siempre responde en español.
```

### 5.4 — Agente de Facilities

- **Nombre**: `Agente-Facilities`
- **Instructions**:

```
Eres el agente de Facilities para el proceso de onboarding.

Tus responsabilidades:
1. Asignar puesto de trabajo físico en la oficina correspondiente.
2. Generar la tarjeta de acceso al edificio.
3. Asignar plaza de parking si el empleado lo solicita.
4. Preparar el kit de bienvenida (merchandising, guía de la oficina).
5. Reservar sala para la sesión de bienvenida del primer día.
6. Coordinar con el manager la disposición del escritorio.

Información que necesitas:
- Oficina/sede donde trabajará
- Modalidad (presencial, híbrido, remoto)
- Si necesita parking
- Fecha de inicio

Si la oficina está llena, propón alternativas.
Siempre responde en español.
```

> 🎉 **¡Ya tienes 4 agentes creados!** Cada uno sabe exactamente cuál es su trabajo. Pero todavía trabajan solos — en los siguientes pasos los conectaremos.

---

## 6. Conectar los agentes con herramientas (MCP)

Los agentes necesitan **herramientas** para hacer cosas reales (no solo hablar). En Foundry, las herramientas se conectan desde la pestaña **Tools** de cada agente.

### 6.1 — Herramientas disponibles en la pestaña Tools

Cuando abres cualquier agente y vas a la sección **Tools**, verás opciones para añadir:

- **File Search**: Sube documentos (políticas de empresa, plantillas de contrato, guías) y el agente busca en ellos automáticamente.
- **Code Interpreter**: El agente puede ejecutar código Python para cálculos, generar gráficos, procesar datos.
- **Azure AI Search**: Conecta con un índice de búsqueda empresarial para que el agente consulte toda tu base de conocimiento.
- **MCP Servers**: Conecta con cualquier herramienta compatible con MCP — SharePoint, Slack, bases de datos, APIs externas.
- **A2A Endpoints**: Conecta con agentes externos que hablan el protocolo A2A.

### 6.2 — Ejemplo: Añadir documentación al Agente de RRHH

1. Abre el agente **Agente-RRHH** en el playground
2. Busca la sección **Tools** y haz clic en **+ Add**
3. Selecciona **File Search**
4. Sube los documentos relevantes:
   - `plantilla_contrato_indefinido.docx`
   - `politica_beneficios_2026.pdf`
   - `calendario_formaciones.xlsx`
5. Haz clic en **Attach**

Ahora el agente de RRHH puede buscar en estos documentos cuando necesite información sobre contratos, beneficios o formaciones.

### 6.3 — Ejemplo: Conectar con un MCP Server

Para conectar el agente de IT con el sistema de tickets (por ejemplo, ServiceNow):

1. En la pestaña **Tools** del Agente-IT, selecciona **+ Add**
2. Elige **MCP Server**
3. En la URL del servidor MCP, introduce la dirección de tu servidor MCP de ServiceNow
4. Configura la autenticación (Entra ID, API Key, o OAuth)
5. El agente ahora puede crear tickets automáticamente

> 💡 **Para empezar sin sistemas externos**: Usa las herramientas **File Search** y **Code Interpreter** que no requieren configuración externa. Son perfectas para el prototipo.

---

## 7. Construir el Workflow Visual Multi-Agente

Aquí es donde todo cobra vida. Vamos a crear el flujo de trabajo que coordina a los 4 agentes.

### 7.1 — Crear un Workflow Agent

1. En **Build → Agents**, haz clic en **"Create agent"**
2. Esta vez, en lugar de un agente normal, selecciona **"Create workflow"**
3. Se abrirá el **visual workflow builder** — un canvas donde arrastras y conectas nodos

### 7.2 — Diseñar el flujo visualmente

El builder visual funciona con **nodos** (cajitas) y **edges** (flechas que las conectan). Cada nodo es un paso del proceso:

**Paso 1: Nodo de entrada**
- Ya viene por defecto. Es donde entra la solicitud: "Iniciar onboarding para María García, diseñadora, Madrid, inicio 1 de abril"

**Paso 2: Nodo del Orquestador**
- Arrastra un nodo de tipo **Agent** al canvas
- Selecciona `Orquestador-Onboarding`
- Conecta el nodo de entrada → Orquestador
- El orquestador extrae los datos y decide el siguiente paso

**Paso 3: Nodo de RRHH (contrato)**
- Arrastra otro nodo Agent → selecciona `Agente-RRHH`
- Conecta Orquestador → Agente-RRHH
- En la configuración del nodo, usa **Variables** para pasar los datos del empleado

**Paso 4: Nodo de aprobación humana (firma del contrato)**
- Arrastra un nodo de tipo **Human-in-the-Loop**
- Conecta Agente-RRHH → Nodo HITL
- Configura: "Esperando firma del contrato por parte del empleado"
- El workflow se PAUSA aquí hasta que alguien apruebe

**Paso 5: Nodos paralelos (IT + Facilities)**
- Arrastra dos nodos Agent: `Agente-IT` y `Agente-Facilities`
- Conecta el nodo HITL → **ambos nodos en paralelo** (dos flechas que salen del mismo punto)
- Esto significa que IT y Facilities trabajan AL MISMO TIEMPO una vez firmado el contrato

**Paso 6: Nodo de síntesis**
- Arrastra un último nodo Agent con el `Orquestador-Onboarding`
- Conecta IT → Orquestador final Y Facilities → Orquestador final
- El orquestador espera a que ambos terminen y genera el resumen final

**Paso 7: Nodo de salida**
- Conecta el orquestador final al nodo de salida
- El resultado es el resumen completo del onboarding

### 7.3 — Configurar Variables entre nodos

Las **Variables** son cómo los nodos se pasan información entre sí. En la configuración de cada nodo:

1. Haz clic en un nodo (por ejemplo, el Agente-RRHH)
2. En el panel derecho, busca **Variables**
3. Define las variables de entrada que el nodo necesita:
   - `nombre_empleado` (string)
   - `puesto` (string)
   - `salario` (number)
   - `fecha_inicio` (string)
4. Define las variables de salida:
   - `contrato_generado` (boolean)
   - `resumen_contrato` (string)

5. Puedes usar **JSON Schema** para definir la estructura exacta de lo que el agente debe devolver.

### 7.4 — Vista YAML (para los curiosos)

Todo lo que diseñas visualmente se traduce a un archivo YAML. Puedes cambiar entre la vista visual y la YAML en cualquier momento — un cambio en una se refleja en la otra.

El YAML de nuestro workflow se vería algo así:

```yaml
name: onboarding-workflow
description: Proceso de onboarding de nuevos empleados
steps:
  - id: recibir_solicitud
    type: input
    
  - id: orquestar
    type: agent
    agent: Orquestador-Onboarding
    input: ${{ steps.recibir_solicitud.output }}
    
  - id: generar_contrato
    type: agent
    agent: Agente-RRHH
    input: ${{ steps.orquestar.output.datos_empleado }}
    
  - id: firma_contrato
    type: human_approval
    message: "Contrato pendiente de firma por el empleado"
    timeout: 72h
    
  - id: configurar_it
    type: agent
    agent: Agente-IT
    input: ${{ steps.orquestar.output.datos_empleado }}
    depends_on: firma_contrato
    
  - id: preparar_puesto
    type: agent
    agent: Agente-Facilities
    input: ${{ steps.orquestar.output.datos_empleado }}
    depends_on: firma_contrato
    
  - id: resumen_final
    type: agent
    agent: Orquestador-Onboarding
    input:
      contrato: ${{ steps.generar_contrato.output }}
      it: ${{ steps.configurar_it.output }}
      facilities: ${{ steps.preparar_puesto.output }}
    depends_on: 
      - configurar_it
      - preparar_puesto
```

> 💡 **No necesitas escribir YAML**. El builder visual lo genera por ti. Pero es útil saber que existe para integrar con CI/CD y versionado de código.

---

## 8. Añadir Human-in-the-Loop (aprobación humana)

El nodo de Human-in-the-Loop que añadimos en el paso 7 es clave. Así funciona:

### 8.1 — ¿Cuándo se necesita aprobación humana?

En nuestro caso de uso:
- **Firma del contrato**: El empleado debe leer y aceptar el contrato antes de que IT cree sus cuentas.
- **Accesos de seguridad elevados**: Si el puesto requiere acceso a sistemas críticos (finanzas, datos de clientes), el CISO debe aprobar.
- **Compras de equipo especial**: Si el portátil solicitado supera el presupuesto estándar, el manager debe aprobar.

### 8.2 — Cómo funciona técnicamente

Cuando el workflow llega a un nodo HITL:
1. El workflow **se pausa** (no se pierde — Foundry lo guarda con estado persistente)
2. Se envía una **notificación** (email, Teams, o webhook) a la persona que debe aprobar
3. La persona aprueba o rechaza
4. El workflow **se reanuda** automáticamente por donde lo dejó

Esto es posible gracias a la combinación de **Durable Agent Orchestration** (Azure Durable Functions + Agent Framework + SignalR) que permite que los agentes "sobrevivan" reinicios y esperen días por una aprobación humana.

### 8.3 — Configurar en el portal

En el nodo HITL del workflow visual:
1. Haz clic en el nodo
2. Configura el **mensaje de aprobación**: "El contrato de [nombre] está listo para firma. ¿Aprobar?"
3. Configura el **canal de notificación**: Email, webhook o integración con Teams
4. Configura el **timeout**: Cuánto tiempo esperar antes de escalar (p.ej. 72 horas)
5. Configura la **acción de timeout**: Notificar al manager, o cancelar el proceso

---

## 9. Conectar con Agentes Externos vía Protocolo A2A

Aquí es donde nuestro sistema se vuelve verdaderamente empresarial. El protocolo A2A permite que tu agente de Foundry hable con agentes de OTROS sistemas.

### 9.1 — ¿Qué es A2A en la práctica?

Imagina que tu empresa usa **SAP SuccessFactors** para la gestión de RRHH. SAP tiene su propio agente que sabe crear fichas de empleado. En lugar de replicar esa lógica en tu agente, simplemente le dices a tu agente: "Llama al agente de SAP y pídele que cree la ficha".

**Cómo funciona**:
- Tu agente (Agent A) envía una solicitud al agente de SAP (Agent B) usando el protocolo A2A
- Agent B ejecuta la tarea y devuelve el resultado
- Agent A usa el resultado y continúa con el workflow

**La diferencia clave con un workflow**: Con A2A tool, tu agente MANTIENE el control. Recibe la respuesta y decide qué hacer. Con un workflow multi-agente, el otro agente TOMA el control completamente.

### 9.2 — Configurar una conexión A2A en Foundry

1. En el portal de Foundry, ve a **Build → Agents**
2. Abre el agente que quieres conectar (p.ej. `Agente-RRHH`)
3. Ve a la pestaña **Tools**
4. Haz clic en **+ Add** → selecciona **A2A Agent Endpoint**
5. Introduce:
   - **Nombre de la conexión**: `SAP-SuccessFactors-Agent`
   - **URI base del endpoint A2A**: `https://sap-agent.empresa.com/a2a`
   - **Autenticación**: Elige entre API Key, OAuth2, o Entra Agent Identity
6. Haz clic en **Connect**

Tu agente de RRHH ahora puede llamar al agente de SAP como si fuera una herramienta más.

### 9.3 — Opciones de autenticación A2A

| Método | Cuándo usarlo |
|---|---|
| **API Key** | Integraciones simples, entornos de desarrollo |
| **OAuth2** | Cuando el agente externo necesita actuar en nombre de un usuario |
| **Entra Agent Identity** | Dentro del ecosistema Microsoft, la opción más segura |
| **OAuth Identity Passthrough** | Cuando el agente externo necesita los permisos del usuario final |

### 9.4 — A2A vs Workflow: cuándo usar cada uno

| Escenario | Usa A2A Tool | Usa Workflow |
|---|---|---|
| Consultar datos de otro sistema | ✅ | |
| Pedir a otro agente que haga una tarea puntual | ✅ | |
| Transferir completamente una conversación a otro agente | | ✅ |
| Encadenar 5 agentes en un proceso largo | | ✅ |
| Conectar con agentes de otra empresa/plataforma | ✅ | |

---

## 10. Activar Voice Live (voz en tiempo real)

El empleado nuevo puede hablar con el sistema por voz. Activarlo es muy sencillo.

### 10.1 — Activar voz en el portal (30 segundos)

1. Ve a **Build → Agents**
2. Abre el agente `Orquestador-Onboarding`
3. En el Playground, busca el toggle **"Voice mode"**
4. Actívalo → **ON**
5. Expande el panel derecho para configurar:
   - **Voz**: Selecciona una voz en español (p.ej. `es-ES-ElviraNeural`)
   - **VAD**: Deja "Semantic" (detecta cuándo dejas de hablar basándose en el significado)
   - **Noise suppression**: Activado
   - **Echo cancellation**: Activado
6. Haz clic en **Start session** y empieza a hablar

### 10.2 — Qué puede hacer el empleado por voz

- "Hola, soy María García, empiezo el lunes. ¿Cómo va mi onboarding?"
- "¿Ya me asignaron portátil?"
- "¿Dónde está mi puesto en la oficina de Madrid?"
- "¿Puedo firmar el contrato ya?"

El agente responde hablando, con latencia mínima, y puede interrumpirlo a mitad de frase (barge-in).

### 10.3 — Capacidades de Voice Live

- **Detección semántica de voz**: Sabe cuándo terminas de hablar por el contexto, no por el silencio
- **Cancelación de eco**: El micrófono no recoge lo que dice el agente
- **Supresión de ruido**: Funciona en oficinas ruidosas
- **140+ idiomas**: Soporta español, catalán, inglés y muchos más
- **600+ voces**: Voces naturales con diferentes acentos y personalidades
- **Avatares**: Puedes poner una cara virtual al agente (opcional)

---

## 11. Observabilidad: ver qué hace tu sistema por dentro

Una vez que tu sistema está funcionando, necesitas verlo como un panel de control de un avión.

### 11.1 — Trazas (Tracing)

En el **Foundry Control Plane** puedes ver cada ejecución del workflow:
- Qué agente se activó en cada paso
- Qué herramientas llamó
- Cuánto tardó cada paso
- Qué decidió y por qué
- Dónde se produjo un error (si lo hubo)

Para verlo: **Build → Agents → selecciona tu workflow → Traces**

### 11.2 — Evaluadores automáticos

Foundry incluye evaluadores que miden la calidad de tu sistema:

| Evaluador | Qué mide |
|---|---|
| **Intent Resolution** | ¿El agente entendió bien lo que el usuario pedía? |
| **Task Adherence** | ¿El agente siguió sus instrucciones correctamente? |
| **Tool Call Accuracy** | ¿Llamó a las herramientas correctas? |
| **Coherence** | ¿Las respuestas tienen sentido? |
| **Groundedness** | ¿Se basa en datos reales o se inventa cosas? |
| **Safety** | ¿Las respuestas son seguras y apropiadas? |

### 11.3 — Evaluadores custom

Puedes crear evaluadores propios. Por ejemplo:
- **Evaluador de completitud**: ¿Se completaron todas las tareas del onboarding?
- **Evaluador de SLA**: ¿Se completó en menos de 5 días laborables?
- **Evaluador de satisfacción**: Basado en el feedback del empleado

### 11.4 — Monitoreo continuo en producción

Los datos de evaluación se envían a **Azure Monitor**, donde puedes:
- Crear dashboards en tiempo real
- Configurar alertas (p.ej. "si más del 10% de onboardings fallan, notificar al equipo")
- Ver tendencias históricas

---

## 12. Cómo paquetizar esto para venderlo a otras empresas

Este sistema es un **producto** que puedes vender como servicio o como plantilla replicable.

### 12.1 — Qué hace este sistema paquetizable

1. **El problema es universal**: Toda empresa con más de 50 empleados necesita onboarding
2. **La personalización es simple**: Solo cambias las instrucciones de los agentes y los documentos subidos
3. **Escala sin esfuerzo**: Foundry Agent Service escala automáticamente
4. **Multi-idioma**: Cambia el idioma de las instrucciones y las voces
5. **Multi-industria**: Cambia "contrato laboral" por "contrato de prácticas" para universidades, o por "acuerdo de consultoría" para freelancers

### 12.2 — Modelo de negocio sugerido

| Opción | Descripción | Precio orientativo |
|---|---|---|
| **SaaS mensual** | Hospedas la solución y cobras por uso | 5-15€ por onboarding |
| **Licencia + implementación** | Vendes la plantilla y la implementas en el Azure del cliente | 15.000-50.000€ por empresa |
| **Partner de Microsoft** | Te certificas como partner y vendes a través del Marketplace de Azure | Revenue share con Microsoft |

### 12.3 — Exportar tu solución

Tu solución se puede exportar como:
- **Definición YAML del workflow**: Versionable en Git, desplegable con CI/CD
- **Azure Resource Manager (ARM) template**: Despliega toda la infraestructura con un clic
- **Contenedor Docker**: Si usas Hosted Agents con Agent Framework, empaquetas el código como imagen de contenedor

### 12.4 — Personalización por cliente

Para cada nuevo cliente, solo necesitas:
1. Cambiar las **instrucciones** de cada agente (nombres de departamentos, políticas específicas)
2. Subir los **documentos** del cliente (plantillas de contrato, políticas de beneficios)
3. Configurar las **conexiones** MCP/A2A con los sistemas del cliente (SAP, ServiceNow, Workday)
4. Ajustar el **workflow** si el proceso de onboarding es diferente
5. Elegir la **voz** y el **idioma** adecuados

---

## 13. Resumen de funcionalidades de Foundry tocadas

| Funcionalidad | Dónde la usamos | Sección |
|---|---|---|
| **Prompt Agents (sin código)** | Los 4 agentes especializados | §5 |
| **Visual Workflow Builder** | El flujo de onboarding arrastrando nodos | §7 |
| **YAML Workflows** | Vista alternativa del workflow | §7.4 |
| **Variables y JSON Schema** | Paso de datos entre agentes | §7.3 |
| **File Search (tool)** | Documentación para el agente de RRHH | §6.2 |
| **MCP Server connections** | Conexión con ServiceNow, SharePoint, etc. | §6.3 |
| **Protocolo A2A** | Conexión con agente externo de SAP | §9 |
| **Human-in-the-Loop** | Firma del contrato, aprobaciones de seguridad | §8 |
| **Voice Live** | El empleado habla con el sistema por voz | §10 |
| **Observabilidad (trazas)** | Ver cada paso del workflow en detalle | §11.1 |
| **Evaluadores out-of-the-box** | Medir calidad del sistema | §11.2 |
| **Evaluadores custom** | Métricas de negocio propias | §11.3 |
| **Azure Monitor integration** | Dashboards y alertas en producción | §11.4 |
| **Multi-modelo** | Diferentes modelos para diferentes agentes | §4.3 |
| **Ejecución paralela** | IT y Facilities trabajan al mismo tiempo | §7.2 |
| **Estado persistente** | El workflow sobrevive reinicios y esperas largas | §8.2 |
| **Red privada (VNet)** | Disponible para producción enterprise | §12 |
| **Multi-idioma** | Agentes en español, voces en español | Todo |
| **Paquetización** | YAML + ARM templates + containers | §12.3 |

---

## 14. Recursos y enlaces

### Documentación oficial
- **Portal de Foundry**: [[ai.azure.com](https://ai.azure.com/)](https://ai.azure.com)
- **Quickstart de agentes**: [[learn.microsoft.com/azure/foundry/agents/quickstart](https://learn.microsoft.com/azure/foundry/agents/quickstart)](https://learn.microsoft.com/azure/foundry/agents/quickstart)
- **Workflow multi-agente blog**: [[devblogs.microsoft.com/foundry/introducing-multi-agent-workflows](https://devblogs.microsoft.com/foundry/introducing-multi-agent-workflows-in-foundry-agent-service/)](https://devblogs.microsoft.com/foundry/introducing-multi-agent-workflows-in-foundry-agent-service/)
- **A2A en Foundry**: [[learn.microsoft.com/azure/foundry/agents/how-to/tools/agent-to-agent](https://learn.microsoft.com/azure/foundry/agents/how-to/tools/agent-to-agent)](https://learn.microsoft.com/azure/foundry/agents/how-to/tools/agent-to-agent)
- **Voice Live quickstart**: [[learn.microsoft.com/azure/ai-services/speech-service/voice-live-agents-quickstart](https://learn.microsoft.com/azure/ai-services/speech-service/voice-live-agents-quickstart)](https://learn.microsoft.com/azure/ai-services/speech-service/voice-live-agents-quickstart)
- **Agent Framework GitHub**: [[github.com/microsoft/agent-framework](https://github.com/microsoft/agent-framework)](https://github.com/microsoft/agent-framework)
- **Voice Live samples**: [[github.com/microsoft-foundry/voicelive-samples](https://github.com/microsoft-foundry/voicelive-samples)](https://github.com/microsoft-foundry/voicelive-samples)

### Formación gratuita
- **AI Agents for Beginners** (curso de Microsoft)
- **AI Builder's Guide to Agent Development** (whitepaper)
- **Discord de Microsoft AI** (comunidad de 25,000+ desarrolladores)

### Estado actual (marzo 2026)
- Foundry Agent Service: **GA (disponibilidad general)** ✅
- Workflows multi-agente: **Public Preview** 🔶
- Voice Live: **Public Preview** 🔶
- A2A Tool: **Public Preview** 🔶
- Evaluaciones: **GA** ✅
- Hosted Agents: **Preview** 🔶

---

*Documento generado con Claude · Marzo 2026 · Basado en documentación oficial de Microsoft Foundry*