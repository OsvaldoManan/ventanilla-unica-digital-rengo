# Ventanilla Única Digital · Rengo

**Recepción, derivación y trazabilidad de denuncias ciudadanas**
Ilustre Municipalidad de Rengo · Región de O'Higgins, Chile

[![Licencia: CC BY 4.0](https://img.shields.io/badge/Licencia-CC%20BY%204.0-blue.svg)](https://creativecommons.org/licenses/by/4.0/deed.es)

---

## Idea fuerza

La **Ventanilla Única Digital** es un sistema de gestión pública local que centraliza la recepción de denuncias ciudadanas, automatiza su derivación a la dirección municipal responsable y garantiza su trazabilidad mediante un **folio único** (`RNG-AAAAMM-NNNN`) desde el ingreso hasta el cierre. Está construida sobre el ecosistema Google Workspace (Forms, Sheets, Apps Script, Looker Studio), lo que la hace replicable y de bajo costo de implementación para gobiernos locales.

Este repositorio contiene el **diseño visual y la arquitectura funcional** del sistema (`index.html`), pensado como pieza de comunicación institucional y documentación del modelo de gobernanza que lo sustenta.

## Arquitectura del flujo

El sistema opera como un pipeline de cinco componentes encadenados por el folio único:

| # | Componente | Tecnología | Función |
|---|------------|------------|---------|
| 1 | **Ciudadano** | Smartphone / tablet | Reporta el problema con fotografía y pin de ubicación GPS |
| 2 | **Formulario de ingreso** | Google Forms | Captura RUT, teléfono, correo, tipo de problema, descripción y ubicación |
| 3 | **Base de datos central** | Google Sheets | Registro y trazabilidad: una fila por denuncia, estado y fecha de derivación |
| 4 | **Motor de automatización** | Apps Script (`trigger onFormSubmit`) | Genera el folio único, clasifica y enruta a la dirección, procesa la fotografía adjunta |
| 5 | **Notificaciones** | Correos en paralelo | Confirmación al ciudadano (folio de seguimiento) y aviso al área responsable (TO/CC/BCC) |

El **tablero de gestión** (Looker Studio) consolida indicadores municipales en tiempo real: volumen por dirección, estado de los folios (ejecutado / en proceso / pendiente) y distribución territorial.

## Modelo de gobernanza multinivel

El sistema articula tres niveles de decisión y control, coherentes con un enfoque de gobernanza policéntrica y rendición de cuentas:

- **N1 · Direcciones operativas** — ejecutan y resuelven. Cada una con su meta de nivel de servicio (SLA):
  - **DAO** · Aseo y Ornato — microbasurales, áreas verdes
  - **DT** · Tránsito — semáforos, señalética
  - **DOM** · Obras Municipales — veredas, baches, permisos
  - **DSP** · Seguridad Pública — luminarias, patrullaje
  - **DIG** · Innovación y Gestión — plataforma, datos, soporte
- **N2 · Administración Municipal** — coordina la derivación, monitorea el cumplimiento de plazos y consolida el estado de cada folio.
- **N3 · Control político** — rinde cuentas a la Alcaldía y al Concejo Municipal.

## Principios de diseño institucional

- **Datos protegidos** — RUT, teléfono y correo con acceso restringido.
- **Trazabilidad total** — un folio único por denuncia, de inicio a cierre.
- **Gestión medible** — estado, responsable y tiempos registrados en cada etapa.

## Uso

Este repositorio publica el diseño como un archivo HTML autocontenido. Para visualizarlo:

1. Clona el repositorio o descarga `index.html`.
2. Abre `index.html` en cualquier navegador moderno (no requiere servidor ni conexión).

Si se habilita **GitHub Pages** (rama `main`, carpeta raíz), el diseño quedará disponible como sitio público.

## Estado y alcance

Las cifras del tablero (denuncias acumuladas, porcentaje de resolución, tiempos de respuesta) son **datos de demostración del prototipo** y no constituyen estadística oficial. El formulario y la base de datos reales manejan datos personales y son de uso interno municipal; este repositorio contiene únicamente la plantilla de diseño, sin información personal.

## Créditos

**Elaborado por Osvaldo Mañán Arce**
Administrador Público · Licenciado en Ciencias Políticas, Universidad de Talca
Doctorado (c) en Procesos e Instituciones Políticas, Universidad Adolfo Ibáñez

En el marco del **Plan de Desarrollo Comunal (PLADECO) Rengo 2025–2035** · *Contigo Rengo, Mejor Comuna*.

## Licencia

Este trabajo está licenciado bajo **Creative Commons Atribución 4.0 Internacional (CC BY 4.0)**. Puedes compartir y adaptar el material para cualquier propósito, incluso comercial, siempre que otorgues el crédito correspondiente. Ver [`LICENSE`](LICENSE).
