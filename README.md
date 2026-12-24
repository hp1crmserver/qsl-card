# QSL Generator · Panamá Edition

Generador de tarjetas QSL digitales para radioaficionados, con identidad visual inspirada en Panamá. Permite registrar los datos de un QSO, visualizar la tarjeta en tiempo real, personalizar su paleta y exportarla para compartir o imprimir.

**Versión de la aplicación:** 1.2  
**Idioma de la interfaz:** Español  
**Tipo de aplicación:** HTML autónomo, ejecutado íntegramente en el navegador  
**Repositorio:** https://github.com/hp1crmserver/qsl-card

---

## Características

### Datos del contacto (QSO)
- Indicativo de la estación emisora y de la estación contactada.
- Nombre del operador, QTH y Maidenhead Grid Locator.
- Fecha y hora del contacto.
- Frecuencia y unidad, banda, modo y reporte RST/SNR.
- Campo de nota o comentario adicional.
- Actualización de la vista previa a medida que se editan los datos.

### Diseño de la tarjeta
- Identidad visual inspirada en la bandera de Panamá, con rojo, azul y blanco.
- Composición gráfica en dos paneles, con información de ambas estaciones y datos técnicos del contacto.
- Bandera panameña vectorial integrada en el diseño.
- Importación de logotipo de estación en PNG o JPG, con ajuste proporcional y retorno automático a la bandera cuando no hay logotipo cargado.
- Personalización de los colores de la tarjeta mediante controles de color.
- Cuatro paletas preestablecidas: Panamá, Océano, Atardecer y Selva.
- Restablecimiento de la paleta original.

### Exportación y uso compartido
- Exportación de la tarjeta como imagen PNG.
- Exportación a PDF en formato de página de 140 × 90 mm.
- Copia de la imagen al portapapeles, cuando el navegador lo permite.
- Opciones para compartir mediante WhatsApp, Telegram, correo electrónico y el menú nativo del dispositivo, cuando está disponible.
- Nombres de archivo generados a partir de los indicativos de las estaciones.

### Interfaz y almacenamiento local
- Modo claro y oscuro.
- Detección inicial de la preferencia de apariencia del sistema.
- Persistencia local de la preferencia de tema y de la paleta de colores.
- Diseño adaptable a pantallas de escritorio, tabletas y móviles.
- No requiere cuenta, servidor de aplicación ni instalación.

---

## Captura y flujo de trabajo

1. Introduce los datos de tu estación y del contacto realizado.
2. Completa los datos técnicos del QSO.
3. Opcionalmente, carga el logotipo de tu estación.
4. Revisa la tarjeta en la vista previa.
5. Ajusta la paleta si deseas otro estilo visual.
6. Exporta en PNG o PDF, copia la imagen o utiliza las opciones de compartir.

---

## Requisitos y ejecución

La aplicación se distribuye como un archivo HTML autónomo.

### Opción 1: abrir localmente
1. Descarga o clona este repositorio.
2. Abre el archivo `index.html` en un navegador moderno.

### Opción 2: clonar el repositorio

```bash
git clone https://github.com/hp1crmserver/qsl-card.git
cd qsl-card
```

Abre `index.html` directamente en el navegador. No se requiere `npm install`, proceso de compilación ni servidor backend.

### Dependencias externas utilizadas
- **jsPDF 2.5.1**, cargado desde CDN, para generar documentos PDF.
- **Google Fonts** (Inter y Oswald), para la tipografía de la interfaz y de la tarjeta.

La disponibilidad de estas dependencias requiere conexión a Internet. La lógica principal y la generación de la vista previa se ejecutan en el navegador.

---

## Privacidad y datos

Los datos del QSO se procesan en el navegador para construir la tarjeta. La aplicación no necesita enviar los datos del contacto a un servidor propio.

La preferencia de tema y la paleta de colores se guardan en el almacenamiento local del navegador. El logotipo seleccionado se carga localmente para utilizarlo en la tarjeta; no se debe asumir que permanece disponible al cerrar o recargar la página.

**Recomendación:** evita cargar información que no quieras conservar en el dispositivo compartido y utiliza el repositorio o una copia local de confianza.

---

## Historial de versiones

Las fechas siguientes distinguen entre fechas verificadas en el historial Git y la versión que aparece declarada en el código fuente. No se asigna una fecha de lanzamiento cuando no existe un commit o etiqueta que la confirme.

| Versión / hito | Fecha | Cambios |
|---|---|---|
| **Beta 1 / inicio del proyecto** | 1 de diciembre de 2026 | Creación inicial del repositorio. Se establece el generador QSL con identidad visual panameña. |
| **Documentación inicial** | 1 de diciembre de 2026 | Se incorpora una descripción del proyecto y sus funcionalidades en el README. |
| **v1.2** | Fecha de publicación no identificada en el historial Git consultado | Versión indicada en el título de la aplicación. El código fuente disponible incluye personalización de colores, paletas preestablecidas, modo claro/oscuro, exportación PNG/PDF, copia de imagen y opciones para compartir. |

> **Nota sobre las fechas:** el historial Git consultado confirma los dos hitos del 1 de diciembre de 2026. La versión 1.2 está declarada en `index.html`, pero no se encontró un commit o una etiqueta que permita confirmar su fecha exacta de publicación. Por eso se deja indicada como no identificada, en lugar de inventar una fecha de lanzamiento.

---

## Tecnologías

- HTML5
- CSS3
- JavaScript
- Canvas API
- jsPDF 2.5.1
- Google Fonts: Inter y Oswald

---

## Limitaciones y compatibilidad

- Se recomienda utilizar una versión actualizada de Chrome, Edge, Firefox o Safari.
- La copia de imágenes al portapapeles y el uso compartido nativo dependen de las capacidades y permisos del navegador.
- La exportación PDF utiliza la librería jsPDF cargada desde CDN.
- La aplicación genera la tarjeta a partir de los datos introducidos; no consulta ni valida automáticamente logs de radioaficionados ni bases de datos de indicativos.

---

## Licencia

No se especifica una licencia en la documentación actual del repositorio. El uso, redistribución o modificación del proyecto debe respetar la licencia que se incorpore formalmente al repositorio.

---

**73 y buenos contactos.**  
**QSL Generator · Panamá Edition** 🇵🇦
