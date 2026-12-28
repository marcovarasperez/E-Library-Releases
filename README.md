# E-Library

Programa para **ordenar, leer y convertir libros electrónicos**, en Windows, macOS, Linux y Android (también en lectores de tinta electrónica con Android, como Boox o Meebook).

Las descargas están en **[Releases](../../releases)**.

## Qué hace

- **Biblioteca** como una estantería, con cuatro vistas (Estantería, Portadas, Lista y Detalles), búsqueda, filtros por tipo y estado de lectura, colecciones y orden.
- **Ficha de cada libro** con datos de internet: portada, sinopsis, géneros, autores, editorial, nota y dónde leerlo legalmente.
- **Lector integrado** para EPUB, MOBI, AZW3, FB2, CBZ y PDF: subrayados de colores, notas y marcadores, temas, letra, tamaño, márgenes, una o dos columnas, sentido manga, pantalla completa y recuerda por dónde ibas.
- **Convertir** cualquier documento (PDF, Word, EPUB, MOBI, TXT, RTF, cómics…) al formato de tu lector: Kindle, Kobo, PocketBook, Tolino, Apple Books… y enviarlo por USB.
- **Unir** varios documentos en un solo EPUB.
- **Explorar** y descargar libros gratis y legales: Project Gutenberg, Internet Archive, Wikisource y catálogos OPDS.
- **Sincronización con Google Drive**: progreso, notas, estados, colecciones y libros entre el PC y el móvil.
- **Compartir la biblioteca en casa** por wifi, desde el navegador o un lector con OPDS.
- **Modo tinta electrónica**: blanco y negro, sin animaciones, botones grandes, siempre por páginas y refresco de pantalla cada pocas páginas. Pensado para lectores con poca memoria y poca potencia.
- En 24 idiomas.

## Qué descargar

| Archivo | Para |
| --- | --- |
| `E-Library_<versión>_windows-x64-setup.exe` | Windows 10 y 11 (64 bits) |
| `E-Library_<versión>_macos-universal.dmg` | macOS, Intel y Apple Silicon |
| `E-Library_<versión>_linux-x86_64.AppImage` / `_linux-amd64.deb` | Linux (64 bits) |
| `E-Library_<versión>_android.apk` | Android: móvil y tablet |
| `E-Library_<versión>_e-reader.apk` | Lectores de tinta electrónica con Android (Boox, Meebook…) |
| `E-Library_<versión>_codigo-fuente.zip` | Código fuente de esa versión |

- **Android**: al abrir el APK, el móvil pide permiso para instalar apps de fuera de la tienda; acéptalo para tu navegador o gestor de archivos.
- **macOS**: la app no está firmada. La primera vez, clic derecho sobre E-Library → **Abrir** → **Abrir**.
- **Convertir y enviar al lector** necesita [Calibre](https://calibre-ebook.com/download) instalado (en el PC).
- No hay versión para iPhone: las condiciones de la App Store no son compatibles con la licencia GPL.

## Licencia

E-Library es software libre: se puede usar, estudiar, cambiar y redistribuir según la [GNU General Public License, versión 3](https://www.gnu.org/licenses/gpl-3.0.html) (GPL-3.0-only).
Cada versión incluye su código fuente completo (`…_codigo-fuente.zip`).
Parte del código se basa en [Calibre](https://calibre-ebook.com) (© Kovid Goyal y colaboradores, GPL v3), traducido a Rust; las notas de cada versión enlazan al código de la versión de Calibre usada.
El lector usa [foliate-js](https://github.com/johnfactotum/foliate-js) (MIT).
