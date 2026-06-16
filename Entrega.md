

## ✅ Observaciones

1. **Algo del formato de los archivos**  
Me ha llamado la atención que OpenSpec utiliza archivos en formato Markdown (`.md`) como base para definir las especificaciones, lo que facilita su lectura tanto para perfiles técnicos como de negocio.

2. **Una convención que te sorprendió**  
Me ha sorprendido que el archivo `project.md` actúe como una especie de "constitución" del proyecto, estableciendo reglas globales que deben seguir todas las specs futuras.

3. **Una decisión de diseño del framework**  
OpenSpec no genera toda la estructura de carpetas al inicio, sino que crea elementos como `proposals` o `specs` de forma dinámica cuando se utilizan comandos como `/opsx:propose`, lo que indica un enfoque más flexible y orientado al uso.

PS C:\Users\Emilio.Fernandez\Desktop\Master> openspec --version
1.4.1
PS C:\Users\Emilio.Fernandez\Desktop\Master> 

## 🧱 Pilar 1 — Herramienta

**¿Cuál eliges?**  
Claude

**¿Por qué esta y no otra?**  
Porque Claude es especialmente fuerte en generación de texto estructurado, razonamiento y redacción clara de especificaciones. Permite obtener respuestas más organizadas y coherentes, lo que es ideal para trabajar con especificaciones funcionales en OpenSpec.

---

## 🧱 Pilar 2 — Contexto

**¿Qué información estás aportando?**  
- Lenguaje natural en español  
- Descripción funcional del problema (cronómetro)  
- Expectativas sobre el resultado (estructura clara tipo spec)  
- Uso dentro de OpenSpec  
- Restricciones implícitas: claridad, simplicidad, enfoque funcional  

**¿Hay algo del contexto que has decidido omitir conscientemente?**  
Sí, no he incluido detalles técnicos específicos (framework, lenguaje de programación, arquitectura concreta), ya que el objetivo es generar una especificación funcional y no una implementación técnica.

---

## 🧱 Pilar 3 — Prompt

**¿Cómo lo estructuras?**  
- Instrucciones claras  
- Resultado esperado definido  
- Formato estructurado  
- Enfoque en claridad y separación de secciones  

---


### ✅ Prompt final

```text
Eres un experto en definición de especificaciones funcionales.

Quiero que generes una especificación clara y estructurada para una funcionalidad tipo "parser de CSV".

La especificación debe incluir:

- Descripción general de la funcionalidad
- Casos de uso principales
- Reglas de negocio
- Estados posibles del sistema
- Interacciones del usuario

IMPORTANTE:
- Usa lenguaje claro y no técnico
- Estructura la respuesta en secciones bien definidas
- Evita detalles de implementación (no frameworks ni código)
- Piensa en un documento que pueda entender tanto negocio como desarrollo

Devuélvelo en formato Markdown.


## ✅ Aplicación real de la micro-tarea en claude

# Micro-tarea: Especificación funcional con los 3 pilares

**Objetivo:** validar el uso de los 3 pilares de prompting (rol, tarea/contexto y formato/restricciones) aplicándolos a una necesidad real: generar la especificación funcional de un *parser de CSV*.

---

## 1. Prompt final

```text
Eres un experto en definición de especificaciones funcionales.

Quiero que generes una especificación clara y estructurada para una
funcionalidad tipo "parser de CSV".

La especificación debe incluir:
- Descripción general de la funcionalidad
- Casos de uso principales
- Reglas de negocio
- Estados posibles del sistema
- Interacciones del usuario

IMPORTANTE:
- Usa lenguaje claro y no técnico
- Estructura la respuesta en secciones bien definidas
- Evita detalles de implementación (no frameworks ni código)
- Piensa en un documento que pueda entender tanto negocio como desarrollo

Devuélvelo en formato Markdown.
```

---

## 2. Resultado generado (Claude)

### Especificación: Parser de CSV

#### Descripción general

El sistema permite cargar y procesar archivos CSV, transformando su contenido en una estructura de datos utilizable.

#### Casos de uso principales

- Subir archivo CSV
- Validar formato del archivo
- Procesar datos
- Mostrar resultados

#### Reglas de negocio

- El archivo debe tener formato CSV válido
- Se deben validar las cabeceras
- Las filas incorrectas deben ser descartadas o reportadas

#### Estados del sistema

- **Idle** — sin archivo
- **Processing** — procesando archivo
- **Completed** — procesado correctamente
- **Error** — fallo en el procesamiento

#### Interacciones del usuario

- Botón "Subir archivo"
- Visualización de resultados
- Mensajes de error

---

## 3. Cómo se aplican los 3 pilares

| Pilar | Dónde aparece en el prompt | Efecto en el resultado |
|-------|---------------------------|------------------------|
| **Rol / persona** | *"Eres un experto en definición de especificaciones funcionales."* | Fija el tono y el nivel de abstracción: el resultado se lee como una espec funcional, no como una guía de implementación. |
| **Tarea + contexto** | La instrucción de generar la espec del parser y la lista de secciones obligatorias, pensada para que la entiendan negocio y desarrollo. | Garantiza cobertura: aparecen las cinco secciones pedidas (descripción, casos de uso, reglas, estados, interacciones). |
| **Formato + restricciones** | *"lenguaje claro y no técnico", "sin frameworks ni código", "estructurado en secciones", "en formato Markdown".* | El resultado evita detalles de implementación y se entrega estructurado en Markdown, legible por ambos perfiles. |

### Conclusión

El prompt cumple los tres pilares de forma explícita y el resultado refleja cada uno: el rol marca el registro, la tarea asegura el contenido y las restricciones controlan el formato y el nivel de detalle. Esto confirma que la separación de los pilares produce una salida predecible y alineada con lo solicitado.

Version final