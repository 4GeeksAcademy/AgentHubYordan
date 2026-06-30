# SPECS.md

## 1. Descripción del Producto

AgentHub es una plataforma SaaS de alquiler, administración y supervisión de agentes de inteligencia artificial orientada a equipos que necesitan operar agentes especializados como un servicio. La propuesta del producto consiste en permitir que una organización contrate agentes IA preconfigurados, les asigne skills concretas, supervise su uso, gestione usuarios internos y revise incidencias operativas desde una única interfaz administrativa.

El producto debe presentarse como un panel de control administrativo de alto nivel, no como una aplicación para usuarios finales de consumo. Toda la experiencia de uso debe estar diseñada para que un usuario administrador pueda comprender el estado global de la plataforma, detectar problemas, revisar contratos activos y configurar agentes sin abandonar el entorno principal.

El usuario principal del sistema es el administrador de AgentHub o de una cuenta cliente empresarial. Este administrador tiene responsabilidad sobre la gestión operativa y de configuración, por lo que la interfaz debe priorizar legibilidad, control, trazabilidad y rapidez para ejecutar acciones frecuentes.

El rol del administrador incluye, como mínimo, las siguientes capacidades funcionales:

- Consultar métricas globales del negocio y del estado operativo de la plataforma desde un dashboard principal.
- Gestionar usuarios asociados a la cuenta, revisar información individual y ejecutar acciones contextuales por registro.
- Gestionar agentes disponibles o contratados, revisar su estado, inspeccionar sus skills y modificar parámetros de configuración.
- Entender el catálogo de skills disponibles, su propósito funcional y cuántos agentes activos utilizan cada una.
- Revisar contrataciones vigentes, costos, desglose de skills contratadas y detalle económico por contrato.
- Monitorear errores del sistema, revisar trazas completas y marcar incidencias como resueltas desde la interfaz.

La experiencia visual debe comunicar que AgentHub es un producto B2B moderno, técnico y confiable. La navegación, los módulos y los estados deben estar pensados para una demo funcional frontend completamente navegable, incluso cuando los datos sean estáticos.

## 2. Stack Tecnológico y Restricciones

La implementación debe realizarse exclusivamente con HTML5 semántico, Tailwind CSS cargado por CDN y JavaScript Vanilla. No se permite el uso de frameworks de UI, librerías de componentes, gestores de estado, motores de plantillas, bundlers ni dependencias adicionales de frontend.

Las restricciones técnicas obligatorias son las siguientes:

- La estructura del documento debe usar HTML5 semántico real, incluyendo elementos apropiados como `header`, `nav`, `main`, `section`, `article`, `aside`, `table`, `thead`, `tbody`, `button`, `dialog` o contenedores equivalentes accesibles según convenga al componente.
- El estilo visual debe construirse únicamente con clases utilitarias de Tailwind CSS consumidas vía CDN. No se permite escribir CSS en línea dentro del atributo `style`, no se permite un archivo CSS externo y no se permite un bloque `<style>` personalizado para resolver layout o apariencia.
- Toda la interacción debe desarrollarse con JavaScript Vanilla. No se permite React, Vue, Angular, jQuery, Alpine, Stimulus ni ningún otro framework o microframework.
- No debe existir backend real, persistencia, autenticación real ni llamadas a APIs externas. Toda la información mostrada en tablas, tarjetas, listas, modales y métricas debe estar hardcodeada localmente.
- El proyecto debe comportarse como una demo funcional de frontend. Eso implica que las interacciones deben parecer reales aunque operen sobre datos estáticos en memoria.
- La interfaz debe ser completamente responsiva y utilizable en móvil, tablet y escritorio sin romper jerarquía visual, alineación ni legibilidad.
- El modo oscuro, los dropdowns, los modales y los colapsables deben resolverse con JavaScript del lado del cliente y clases utilitarias de Tailwind aplicadas dinámicamente.
- Las decisiones visuales deben evitar depender de assets complejos o librerías externas. El valor evaluable debe estar en la arquitectura del layout, la calidad del markup, la claridad del estado visual y la solidez de la interacción.

## 3. Especificaciones Detalladas por Sección

### Dashboard

- El dashboard debe incluir exactamente cuatro tarjetas de métricas visibles en el primer pantallazo sin necesidad de scroll en escritorio. Las métricas sugeridas son agentes activos, usuarios registrados, contratos vigentes y errores abiertos.
- Cada tarjeta de métrica debe mostrar un título breve, un valor principal de alto contraste, un texto secundario contextual y una señal de tendencia o variación respecto a un periodo reciente.
- Las cuatro tarjetas deben distribuirse en un layout responsivo que use una columna en móvil, dos columnas en tablet y cuatro columnas en escritorio, manteniendo alturas consistentes y separación uniforme.
- Debe existir un área de gráfico semanal claramente identificada, aunque el gráfico sea representado con datos simulados o estructura visual estática. Esta área debe usar un borde discontinuo visible para comunicar que se trata de una visualización analítica destacada.
- El bloque del gráfico semanal debe incluir encabezado, breve descripción del periodo analizado y área interior suficientemente amplia para renderizar barras, líneas o puntos de datos de manera comprensible.
- El dashboard debe priorizar lectura rápida: primero métricas agregadas, luego tendencia semanal y luego cualquier bloque secundario opcional como actividad reciente o estado de agentes.

### Gestión de Usuarios

- La sección de gestión de usuarios debe presentar una tabla de datos con encabezados claros y al menos las columnas de nombre, email, rol, estado y última actividad.
- Cada fila de la tabla debe incluir un dropdown interactivo de acciones representado por un botón de tres puntos verticales, con opciones como ver detalle, editar y suspender, aunque dichas acciones no conecten con backend.
- El dropdown debe abrirse de forma individual por fila y nunca debe provocar que se abran simultáneamente los dropdowns de otras filas.
- Debe existir un modal overlay activado desde la opción “Ver detalle” para mostrar información ampliada del usuario, incluyendo identificador, área o departamento, fecha de alta y estado de acceso.
- El modal de usuario debe bloquear visualmente el fondo mediante una capa superpuesta semitransparente y centrar el contenido dentro del viewport.
- La tabla debe adaptarse a pantallas pequeñas mediante overflow horizontal controlado o una estrategia equivalente que preserve legibilidad sin truncar información crítica.

### Gestión de Agentes

- La sección de gestión de agentes debe listar agentes individuales con nombre, categoría o tipo, estado operativo y un resumen corto de su propósito.
- Cada agente debe mostrar un badge de estado claramente distinguible, como activo, pausado, en entrenamiento o con incidencia, usando color y texto para no depender únicamente del matiz visual.
- Cada tarjeta o fila de agente debe incluir un control colapsable animado para mostrar y ocultar su lista de skills asociadas.
- La expansión del bloque de skills debe tener una transición visual perceptible y ordenada, evitando apariciones abruptas que dificulten la lectura del cambio de estado.
- Cada agente debe incluir una acción de configurar que abra un modal de configuración dedicado.
- El modal de configuración del agente debe contener, como mínimo, nombre del agente, estado actual, parámetros visibles de referencia y un campo `<textarea>` para editar el prompt del sistema, ya que esta es una pieza obligatoria de evaluación funcional.

### Skills

- La sección de skills debe presentarse como un catálogo descriptivo de capacidades disponibles dentro de AgentHub y no solo como una lista de etiquetas.
- Cada skill debe incluir nombre, descripción funcional breve y un contador visible del número de agentes activos que utilizan esa skill en ese momento.
- La interfaz debe explicar explícitamente qué significa una skill dentro del contexto de AgentHub, dejando claro que una skill representa una capacidad especializada que puede ser asignada a uno o varios agentes para ampliar su comportamiento operativo.
- El catálogo debe permitir comparar skills visualmente mediante tarjetas o bloques homogéneos que mantengan consistencia de jerarquía y espaciado.
- Debe ser fácil distinguir skills de alta adopción frente a skills poco utilizadas, al menos mediante el contador numérico y una jerarquía visual secundaria.
- El contenido de esta sección debe reforzar la comprensión del modelo de negocio: los agentes se componen o se potencian mediante skills reutilizables y administrables.

### Contrataciones

- La sección de contrataciones debe incluir una tabla de contratos activos o históricos con columnas claras como cliente, agente contratado, plan, fecha de inicio, estado y costo total.
- Cada contrato debe disponer de una acción de detalle que abra un modal con desglose completo de la contratación.
- El modal de detalle del contrato debe mostrar de forma individualizada el precio de cada skill incluida, evitando un total agregado sin explicación.
- El desglose económico debe incluir al menos subtotal base del agente, lista de skills con precio unitario, total mensual estimado y estado del contrato.
- La presentación del detalle debe dejar claro qué parte del costo corresponde al agente principal y qué parte corresponde a extensiones o capacidades adicionales.
- La tabla y el modal deben comunicar con precisión la naturaleza comercial del producto, ya que esta sección valida que la plataforma opera como SaaS de alquiler y no como simple catálogo informativo.

### Log de Errores

- La sección de log de errores debe mostrar un registro cronológico de incidencias, priorizando las más recientes en la parte superior.
- Cada error debe exponer al menos fecha u hora, nombre del componente o módulo afectado, resumen del incidente y gravedad.
- La gravedad debe representarse mediante badges con código de color consistente, por ejemplo informativo, advertencia, crítico o bloqueante, manteniendo texto legible en cualquier modo visual.
- Cada registro debe incluir una acción para abrir un modal con la traza de error completa o una representación extensa del fallo.
- El modal de error debe incluir contexto suficiente para auditoría visual: mensaje principal, stack trace o bloque de traza, impacto estimado y estado de resolución.
- Debe existir una acción de resolver que permita marcar visualmente el error como resuelto dentro de la demo, modificando su estado en la interfaz aunque los datos sean simulados.

## 4. Inventario de Componentes UI Reutilizables

### Sidebar de navegación

Componente lateral persistente encargado de la navegación principal entre Dashboard, Usuarios, Agentes, Skills, Contrataciones y Log de Errores. Debe incluir estado activo visible, iconografía opcional basada en caracteres o SVG inline y comportamiento adaptado a móvil mediante apertura o colapso controlado.

### Tarjeta de métrica

Componente compacto reutilizable para mostrar un KPI principal con título, cifra destacada, contexto secundario y señal de tendencia. Debe poder reutilizarse en distintas áreas del dashboard conservando consistencia visual.

### Dropdown de acciones (⋮)

Componente contextual asociado a una fila o tarjeta. Debe abrir un menú flotante con acciones específicas del registro seleccionado, posicionarse de forma estable respecto al disparador y cerrarse correctamente en interacciones externas.

### Modal modal overlay

Componente de superposición reutilizable para detalle de usuario, configuración de agente, detalle de contrato y traza de error. Debe incluir backdrop, contenedor centrado, encabezado, cuerpo desplazable si el contenido crece y acción de cierre explícita.

### Badge de estado

Componente visual pequeño para representar estados como activo, pausado, error, resuelto, crítico o vigente. Debe ser reutilizable en tablas, listas y tarjetas sin perder claridad semántica.

### Lista de skills colapsable

Componente expandible usado principalmente en Gestión de Agentes para revelar skills asociadas. Debe soportar transición visual, indicador de apertura y contenido oculto por defecto para preservar escaneabilidad.

### Toggle de modo oscuro

Control global encargado de alternar entre tema claro y oscuro en toda la interfaz. Debe afectar contenedores, textos, bordes, overlays, tablas, badges y estados interactivos de manera consistente.

## 5. Criterios de Aceptación Interactivos

1. El modo oscuro debe activarse mediante un toggle visible y persistir durante la sesión actual del navegador usando almacenamiento local o un mecanismo equivalente del lado del cliente.
2. Al cambiar entre modo claro y oscuro, toda la interfaz debe actualizar colores de fondo, texto, bordes, tarjetas, tablas, dropdowns, modales y badges sin dejar componentes con contraste inconsistente.
3. El estado inicial del tema debe leer la preferencia persistida si existe; en caso contrario, debe iniciar en un modo predeterminado coherente y estable.
4. Cada dropdown de acciones debe abrirse únicamente al interactuar con su botón disparador correspondiente.
5. Si se abre un dropdown y el usuario hace clic fuera de él, el dropdown debe cerrarse inmediatamente.
6. Si se abre un dropdown y el usuario activa otro dropdown distinto, el primero debe cerrarse antes de abrir el segundo.
7. El contenido del dropdown debe mantenerse alineado con la fila o tarjeta que originó la interacción y no debe desbordarse fuera del viewport de forma incontrolada.
8. Todo modal debe abrirse sobre un backdrop overlay que atenúe el fondo e impida ambigüedad sobre el foco actual.
9. Todo modal debe poder cerrarse tanto mediante un botón de cierre explícito como haciendo clic sobre el backdrop fuera del contenedor principal.
10. El clic dentro del contenido del modal no debe cerrar el modal accidentalmente.
11. Al abrir un modal, el contenido mostrado debe corresponder exactamente al elemento seleccionado por el usuario, ya sea un usuario, un agente, un contrato o un error.
12. El modal de configuración de agente debe mostrar un `<textarea>` funcional y editable para el prompt del sistema, incluso si los cambios no se persisten en un backend.
13. Los colapsables de skills deben iniciar cerrados por defecto para reducir ruido visual, salvo que el diseño justifique una excepción concreta y consistente.
14. Al expandir un colapsable de skills, la transición debe ser visible, fluida y suficientemente rápida para no entorpecer la interacción.
15. Al contraer un colapsable, el contenido debe ocultarse por completo y el indicador visual del disparador debe reflejar el nuevo estado.
16. La acción de resolver en el log de errores debe actualizar el estado visible del registro afectado sin requerir recarga de página.
17. Todas las interacciones deben funcionar con datos hardcodeados sin producir errores de consola derivados de selectores rotos, eventos no enlazados o referencias inexistentes.
18. La experiencia completa debe ser navegable y comprensible tanto en escritorio como en móvil, preservando accesibilidad básica, foco visual y consistencia de comportamiento.