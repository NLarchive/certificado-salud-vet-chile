# Certificado de Salud Veterinario — Perros y Gatos

Aplicación web autocontenida en `index.html`, sin dependencias externas ni servidor. Permite completar, validar e imprimir en PDF el **Certificado de Salud de Perros o Gatos para Solicitar Certificado Zoosanitario de Exportación (CZE)** en Chile. El médico veterinario emite el certificado de salud de la mascota. Este documento acompaña la solicitud del CZE, que emite el Servicio Agrícola y Ganadero (SAG).

Descarga [`index.html`](index.html) y ábrelo en un navegador moderno. Puedes usarlo sin conexión.

**Demo web (publicación pendiente)** — [Certificado de Salud Veterinario en NLarchive](https://www.nlarchive.cl/demos/certificado/)

## Qué resuelve

Completar manualmente el formulario y sus anexos puede dar lugar a errores de transcripción, inconsistencias entre fechas y confusión entre tipos de vacunas por componente. La herramienta centraliza el llenado y actualiza en tiempo real la vista previa del documento.

- **Páginas 1 y 2, verticales.** Identificación del animal, persona responsable, viaje, transporte, evaluación clínica, datos del médico veterinario y observaciones.
- **Página 3, horizontal.** Anexo 1 para felinos o Anexo 2 para caninos, con vacunación y desparasitación interna y externa.

## Funcionalidades principales

### Validaciones sanitarias y regulatorias

- **Plazo general para solicitar el CZE.** Comprueba que la emisión esté dentro de los 10 días previos al viaje y revisa la coherencia entre examen físico, emisión y salida.
- **Reglas para la Unión Europea.** Comprueba la relación entre la identificación y la vacunación antirrábica, con opción para tatuaje legible anterior al 3 de julio de 2011. Comprueba el plazo de 21 días que aplica a primovacunaciones y refuerzos después del vencimiento, y revisa la continuidad y el inicio documentado de la vigencia.
- **Control canino de *Echinococcus multilocularis*.** Para los destinos aplicables, calcula la ventana de 24 a 120 horas antes del ingreso a partir de la fecha, hora local y desfase UTC del tratamiento y de la llegada. Solicita confirmación explícita de la autorización y eficacia del producto.

### Catálogo de vacunas y antiparasitarios

- Incluye fichas técnicas y números de registro SAG para productos de uso frecuente en Chile, cuando están disponibles.
- Distingue el tipo de cada antígeno en vacunas mixtas y permite cargar vacunas por protocolo o producto comercial.
- Advierte sobre registros cancelados o caducados identificados en las fuentes consultadas y permite ingresar manualmente productos fuera del catálogo.

### Preparado para firma manuscrita o Firma Electrónica Avanzada (FEA)

- El PDF se genera con el recuadro de firma en blanco. La aplicación funciona sin pedir claves privadas.
- Imprime el documento para agregar firma manuscrita y timbre físico. Para una presentación digital con FEA, guarda el PDF, fírmalo externamente con un certificado digital de un prestador acreditado según la [Ley N.° 19.799](https://www.bcn.cl/leychile/navegar?idLey=19799) y sigue los requisitos vigentes de [Cero Filas del SAG](https://cerofilas.sag.gob.cl/).
- Permite imprimir en Carta o A4 con páginas 1 y 2 verticales y el anexo horizontal.

### Casos y perfiles JSON

- Importa casos desde un archivo o texto JSON, con una plantilla disponible en **Importar JSON**.
- Descarga el caso con **Exportar JSON**.
- Importa [`vet-data.json`](vet-data.json) como plantilla editable para los datos del profesional. Los borradores se guardan automáticamente en `localStorage`.

## Privacidad y arquitectura

El HTML contiene los estilos, el código y los catálogos. El navegador procesa localmente los datos del tutor, de la mascota y de vacunación. La aplicación carece de backend, cookies de seguimiento y llamadas a API de terceros.

## Fuentes de referencia

El panel **Fuentes del formulario y de los catálogos** enlaza las referencias consultadas, incluidas las del SAG, EUR-Lex, GOV.UK, DAERA NI, Mattilsynet y las fichas técnicas de los fabricantes.

## Aviso clínico y legal

Esta herramienta independiente de apoyo administrativo carece de afiliación, patrocinio o certificación del SAG. El médico veterinario firmante es responsable de verificar los requisitos vigentes del destino, revisar las fichas técnicas y etiquetas de los productos administrados y adjuntar los respaldos exigidos. El software se entrega tal cual, sin garantías.

## Autoría y desarrollo a medida

- Nicolás Larenas, médico veterinario y desarrollador. [Reinavet](https://reinavet.cl/)
- NLarchive SpA, Santiago, Chile. [NLarchive](https://www.nlarchive.cl/)

¿Tu clínica veterinaria, agencia de traslado de mascotas o empresa necesita un formulario para tutores, historial de pacientes, acceso multiusuario o generación documental a medida? [Conversemos con NLarchive SpA](https://www.nlarchive.cl/servicios/desarrollo-de-software/).

## Licencia

Distribuido bajo la **GNU Affero General Public License v3.0 (AGPL-3.0)**. Consulta el archivo [LICENSE](LICENSE).

Para consultar por una licencia comercial para integrar el software en una plataforma SaaS propietaria, escribe a [contact@nlarchive.cl](mailto:contact@nlarchive.cl).
