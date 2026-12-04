<p align="center">
    <img src="recursos/logos/rhyzome.png"
         alt="Rhyzome"
         width="220">
</p>

<h1 align="center">
    Rhyzome — Manuales del sistema
</h1>

<p align="center">
    Generador Procedural de Mapas 2D para Videojuegos
</p>

<p align="center">
    <img src="https://img.shields.io/badge/Sistema-V2-10B981" alt="Sistema V2">
    <img src="https://img.shields.io/badge/Documentaci%C3%B3n-LaTeX-008080" alt="LaTeX">
    <img src="https://img.shields.io/badge/Estado-En%20elaboraci%C3%B3n-orange" alt="Estado">
    <img src="https://img.shields.io/badge/A%C3%B1o-2026-blue" alt="Año 2026">
</p>

---

## 1. Información general

Este repositorio contiene el código fuente LaTeX de los
manuales del proyecto **Rhyzome – Generador Procedural de
Mapas 2D para Videojuegos**, desarrollado en el marco de
la Maestría Virtual en Computación para el Desarrollo
de Aplicaciones Inteligentes de la Universidad del Valle.

El repositorio tiene como propósito centralizar la
documentación operativa y técnica del sistema, mantener
el control de versiones de los manuales y facilitar
la reproducibilidad de su compilación.

Los manuales constituyen documentos complementarios
del informe final del proyecto.

## 2. Descripción del proyecto

Rhyzome es un prototipo de software orientado a la
generación procedural de mapas bidimensionales para
videojuegos, mediante la integración de algoritmos de
generación procedural y técnicas de Machine Learning.

El sistema proporciona las siguientes funcionalidades:

- Generación procedural de mapas bidimensionales.
- Generación de terrenos de tipo bosque, desierto,
  ciudad y mazmorra.
- Generación mediante Perlin Noise y autómatas celulares.
- Configuración de parámetros de generación.
- Evaluación de métricas estructurales de los mapas.
- Clasificación de niveles de complejidad mediante
  aprendizaje automático.
- Generación adaptativa según el nivel de complejidad
  solicitado.
- Autenticación y gestión de acceso de usuarios.

La documentación contenida en este repositorio
corresponde a la versión V2 del sistema.

## 3. Manuales del sistema

| Código | Documento | Versión documental | Estado |
|---|---|---|---|
| RHY-MAN-01 | Manual de instalación y configuración | 1.0 | En elaboración |
| RHY-MAN-02 | Manual de usuario | 1.0 | Pendiente |
| RHY-MAN-03 | Manual técnico y de mantenimiento | 1.0 | Pendiente |

### 3.1. Manual de instalación y configuración

Describe los requisitos, dependencias y procedimientos
necesarios para instalar, configurar, ejecutar y
verificar los componentes de Rhyzome V2.

Su contenido comprende:

- Introducción.
- Requisitos previos.
- Obtención del código fuente.
- Instalación y configuración del backend.
- Instalación y configuración del frontend.
- Configuración de Supabase.
- Verificación de la instalación.
- Solución de problemas frecuentes.

**Directorio:** [`01_instalacion_configuracion/`](01_instalacion_configuracion/)

### 3.2. Manual de usuario

Describe las funcionalidades disponibles en la
aplicación y proporciona instrucciones para su
utilización.

Su contenido contempla:

- Acceso a la aplicación.
- Registro e inicio de sesión.
- Recuperación de contraseña.
- Navegación por la interfaz.
- Configuración de parámetros de generación.
- Generación procedural de mapas.
- Generación adaptativa de mapas.
- Visualización e interpretación de resultados.
- Consulta del historial de mapas.
- Solución de problemas frecuentes de uso.

**Directorio:** [`02_manual_usuario/`](02_manual_usuario/)

### 3.3. Manual técnico y de mantenimiento

Describe los componentes técnicos del sistema,
su arquitectura, configuración, despliegue y
consideraciones para su mantenimiento y evolución.

Su contenido contempla:

- Arquitectura general del sistema.
- Tecnologías y componentes.
- Estructura del backend.
- Estructura del frontend.
- Servicios y endpoints de la API REST.
- Integración de los modelos de aprendizaje automático.
- Configuración de servicios externos.
- Despliegue en ambientes de producción.
- Pruebas y validación técnica.
- Mantenimiento preventivo y correctivo.
- Consideraciones para futuras mejoras.

**Directorio:** [`03_manual_tecnico/`](03_manual_tecnico/)

### 3.4. Estado de desarrollo

#### RHY-MAN-01 — Manual de instalación y configuración

- [x] Configuración de la estructura documental.
- [x] Configuración compartida de LaTeX.
- [x] Diseño de portada e identidad gráfica.
- [x] Control documental e historial de cambios.
- [x] Introducción.
- [x] Requisitos previos.
- [ ] Obtención del código fuente.
- [ ] Instalación y configuración del backend.
- [ ] Instalación y configuración del frontend.
- [ ] Configuración de Supabase.
- [ ] Verificación de la instalación.
- [ ] Solución de problemas frecuentes.
- [ ] Revisión y validación del documento.
- [ ] Generación del PDF definitivo.

#### RHY-MAN-02 — Manual de usuario

- [x] Creación de la estructura inicial.
- [ ] Configuración del documento principal.
- [ ] Elaboración del contenido.
- [ ] Incorporación de evidencias gráficas.
- [ ] Revisión y validación.
- [ ] Generación del PDF definitivo.

#### RHY-MAN-03 — Manual técnico y de mantenimiento

- [x] Creación de la estructura inicial.
- [ ] Configuración del documento principal.
- [ ] Elaboración del contenido.
- [ ] Incorporación de diagramas y evidencias.
- [ ] Revisión y validación.
- [ ] Generación del PDF definitivo.

## 4. Estructura del repositorio

```text
Rhyzome-Manuals/
│
├── 01_instalacion_configuracion/
│   ├── build/
│   ├── imagenes/
│   ├── secciones/
│   │   ├── 01_introduccion.tex
│   │   ├── 02_requisitos_previos.tex
│   │   ├── 03_codigo_fuente.tex
│   │   ├── 04_instalacion_backend.tex
│   │   ├── 05_instalacion_frontend.tex
│   │   ├── 06_configuracion_supabase.tex
│   │   ├── 07_verificacion.tex
│   │   └── 08_solucion_problemas.tex
│   └── main.tex
│
├── 02_manual_usuario/
│   ├── build/
│   ├── imagenes/
│   ├── secciones/
│   └── main.tex
│
├── 03_manual_tecnico/
│   ├── build/
│   ├── imagenes/
│   ├── secciones/
│   └── main.tex
│
├── config/
│   ├── preambulo.tex
│   ├── estilos.tex
│   ├── comandos.tex
│   └── portada.tex
│
├── recursos/
│   └── logos/
│       └── rhyzome.png
│
├── entregables/
│
├── .gitignore
└── README.md
```

> **Nota:** Los directorios `build/` contienen archivos
> generados localmente durante la compilación y se
> excluyen del control de versiones mediante el archivo
> `.gitignore`.
>
> Git no realiza seguimiento de directorios vacíos.
> Por esta razón, algunos directorios pueden no aparecer
> al clonar el repositorio y deberán crearse cuando
> sea necesario.

### 4.1. Descripción de los directorios

| Directorio | Propósito |
|---|---|
| `01_instalacion_configuracion/` | Código fuente del manual de instalación y configuración. |
| `02_manual_usuario/` | Código fuente del manual de usuario. |
| `03_manual_tecnico/` | Código fuente del manual técnico y de mantenimiento. |
| `config/` | Configuración LaTeX compartida entre los manuales. |
| `recursos/` | Recursos gráficos compartidos. |
| `recursos/logos/` | Identidad gráfica del proyecto. |
| `entregables/` | Versiones finales de los manuales en formato PDF. |
| `build/` | Archivos generados durante la compilación. |
| `imagenes/` | Capturas de pantalla, diagramas y evidencias de cada manual. |
| `secciones/` | Archivos LaTeX correspondientes al contenido de cada manual. |

## 5. Herramientas utilizadas

| Herramienta | Propósito |
|---|---|
| LaTeX | Elaboración de los documentos. |
| MiKTeX | Distribución LaTeX utilizada en Windows. |
| TeXstudio | Edición y compilación de los manuales. |
| pdfLaTeX | Motor de compilación de los documentos. |
| Git | Control de versiones. |
| GitHub | Almacenamiento y gestión del repositorio. |
| PowerShell | Ejecución de comandos de compilación y administración. |
| Microsoft Edge | Visualización de los documentos PDF generados. |

## 6. Obtención del repositorio

Para obtener una copia local del código fuente,
ejecutar los siguientes comandos:

```bash
git clone https://github.com/s4bb4k/Rhyzome-Manuals.git
cd Rhyzome-Manuals
```

La rama principal utilizada para el desarrollo
documental es `master`.

Para verificar la rama activa:

```bash
git branch --show-current
```

Para actualizar el repositorio local:

```bash
git pull origin master
```

## 7. Configuración del entorno LaTeX

Para editar y compilar los manuales se recomienda
instalar las siguientes herramientas:

- [MiKTeX](https://miktex.org/)
- [TeXstudio](https://www.texstudio.org/)
- [Git](https://git-scm.com/)

Cada manual dispone de un archivo `main.tex`
independiente y utiliza los archivos de configuración
compartidos ubicados en el directorio `config/`.

### 7.1. Configuración de MiKTeX

Después de instalar MiKTeX, se recomienda abrir
MiKTeX Console y verificar la disponibilidad de
actualizaciones.

También se recomienda habilitar la instalación
automática de paquetes faltantes, de manera que
las dependencias LaTeX puedan instalarse durante
la compilación de los documentos.

Para verificar la disponibilidad del compilador,
ejecutar desde PowerShell:

```powershell
pdflatex --version
```

### 7.2. Configuración de TeXstudio

Ingresar a:

    Opciones > Configurar TeXstudio > Comandos

Configurar el comando PdfLaTeX de la siguiente manera:

```text
pdflatex -synctex=1 -interaction=nonstopmode -output-directory=build %.tex
```

Posteriormente, ingresar a:

    Opciones > Configurar TeXstudio > Compilación

Seleccionar PdfLaTeX como compilador predeterminado.

Los archivos generados durante la compilación se
almacenarán en el directorio `build/` de cada manual.

Si se utiliza un visor PDF externo, se debe verificar
que este abra el documento generado dentro del
directorio `build/` y no un archivo ubicado en
la raíz del manual.

### 7.3. Compilación desde TeXstudio

Para compilar un manual:

1. Abrir el archivo `main.tex` del manual correspondiente.
2. Verificar que exista el directorio `build/`.
3. Guardar los cambios realizados en los archivos LaTeX.
4. Ejecutar la compilación mediante la tecla `F5`.
5. Compilar nuevamente para actualizar el índice y las
   referencias cruzadas.
6. Verificar el documento PDF generado.

Los archivos de contenido ubicados en `secciones/`
utilizan la siguiente directiva para identificar el
documento principal:

```latex
% !TeX root = ../main.tex
```

Esta configuración permite editar y compilar el
documento desde cualquiera de sus archivos de sección.

> **Importante:** Cada manual debe compilarse desde
> su propio archivo `main.tex`. La raíz del repositorio
> no contiene un documento principal.

### 7.4. Compilación desde PowerShell

Desde la raíz del repositorio, ingresar al directorio
del manual que se desea compilar.

Por ejemplo, para el manual de instalación:

```powershell
cd .\01_instalacion_configuracion
```

Crear el directorio de compilación si no existe:

```powershell
New-Item -ItemType Directory -Path build -Force
```

Ejecutar la primera compilación:

```powershell
pdflatex -synctex=1 -interaction=nonstopmode -halt-on-error -file-line-error -output-directory=build main.tex
```

Ejecutar nuevamente el comando para actualizar
el índice y las referencias cruzadas:

```powershell
pdflatex -synctex=1 -interaction=nonstopmode -halt-on-error -file-line-error -output-directory=build main.tex
```

El documento generado estará disponible en:

```text
01_instalacion_configuracion/build/main.pdf
```

Para abrir el documento desde PowerShell:

```powershell
Invoke-Item .\build\main.pdf
```

El mismo procedimiento podrá aplicarse a los demás
manuales cuando su código fuente esté preparado.

### 7.5. Solución de problemas de compilación

| Problema | Posible solución |
|---|---|
| El comando `pdflatex` no es reconocido. | Verificar la instalación de MiKTeX y la configuración del PATH. |
| No se encuentra `main.tex`. | Ejecutar la compilación desde el directorio del manual correspondiente. |
| No existe el directorio `build/`. | Crear el directorio antes de compilar. |
| No se encuentra un paquete LaTeX. | Instalar el paquete mediante MiKTeX Console. |
| No se encuentra una imagen. | Verificar el nombre del archivo y su ubicación en `imagenes/`. |
| El índice no se actualiza. | Ejecutar nuevamente la compilación. |
| Las referencias aparecen como signos de interrogación. | Verificar las etiquetas y volver a compilar. |
| TeXstudio intenta compilar una sección individual. | Verificar la directiva `% !TeX root = ../main.tex`. |
| El visor muestra una versión anterior del PDF. | Verificar que se esté abriendo el archivo ubicado en `build/`. |

## 8. Configuración documental compartida

Los manuales utilizan una configuración centralizada
para mantener la consistencia visual y documental.

| Archivo | Responsabilidad |
|---|---|
| `preambulo.tex` | Importación de paquetes y configuración general de LaTeX. |
| `estilos.tex` | Colores, tipografía, encabezados, pies de página y estilos. |
| `comandos.tex` | Comandos personalizados, tablas, notas y advertencias. |
| `portada.tex` | Plantilla de portada institucional y del proyecto. |

Esta organización permite realizar ajustes generales
sin duplicar configuraciones entre los documentos.

### 8.1. Identidad visual

Los manuales utilizan una identidad visual compartida,
basada en los elementos gráficos y colores del
proyecto Rhyzome.

La identidad gráfica se encuentra disponible en:

```text
recursos/logos/rhyzome.png
```

Los estilos definidos en `config/estilos.tex`
establecen la presentación de los siguientes elementos:

- Títulos y subtítulos.
- Encabezados y pies de página.
- Tablas.
- Figuras.
- Bloques de código.
- Notas informativas.
- Advertencias.
- Recomendaciones.

### 8.2. Control documental

Cada manual incorpora una sección de control
documental que contiene los siguientes elementos:

- Nombre del proyecto.
- Nombre del documento.
- Código documental.
- Versión documental.
- Versión del sistema.
- Autor.
- Fecha.
- Estado del documento.
- Historial de cambios.

La versión documental es independiente de la versión
del sistema Rhyzome.

Los documentos actualmente en elaboración utilizan
la versión documental `1.0` y corresponden a la
versión `V2` del sistema.

## 9. Convenciones de documentación

Para mantener la consistencia entre los manuales,
se establecen las siguientes convenciones:

- Mantener un archivo `main.tex` por cada manual.
- Separar el contenido en archivos dentro de `secciones/`.
- Utilizar nombres de archivos en minúsculas, sin
  espacios y separados mediante guiones bajos.
- Numerar los archivos de acuerdo con el orden de
  las secciones.
- Almacenar las evidencias gráficas en `imagenes/`.
- Utilizar referencias cruzadas mediante `\label`
  y `\ref`.
- Mantener el formato compartido de tablas y figuras.
- Incorporar títulos descriptivos en tablas y figuras.
- Registrar las modificaciones relevantes en el
  historial de cambios de cada manual.
- Evitar la duplicación innecesaria de contenido
  entre los manuales y el informe final.
- Documentar procedimientos reproducibles.
- Utilizar evidencias correspondientes a la versión
  del sistema documentada.
- Evitar la inclusión de credenciales, contraseñas,
  tokens y claves privadas.
- Excluir los archivos temporales de compilación
  del control de versiones.

### 9.1. Nomenclatura de archivos LaTeX

Los archivos correspondientes a las secciones de
cada manual utilizan la siguiente estructura:

```text
NN_nombre_seccion.tex
```

Donde:

- `NN`: número consecutivo de la sección.
- `nombre_seccion`: descripción breve del contenido.

Ejemplos:

```text
01_introduccion.tex
02_requisitos_previos.tex
03_codigo_fuente.tex
04_instalacion_backend.tex
```

### 9.2. Nomenclatura de evidencias gráficas

Las imágenes utilizan la siguiente estructura:

```text
NN_descripcion_evidencia.png
```

Ejemplos:

```text
02_verificacion_herramientas.png
02_verificacion_repositorios_puertos.png
02_verificacion_supabase.png
```

Las evidencias deben ser legibles y corresponder
a los procedimientos descritos en cada sección.

### 9.3. Seguridad de la información

Los manuales no deben contener información sensible
asociada a los ambientes de desarrollo o producción.

En particular, se debe evitar publicar:

- Contraseñas.
- Tokens de autenticación.
- Claves privadas.
- Credenciales administrativas.
- Claves secretas de servicios externos.
- Archivos de variables de entorno con valores sensibles.

Cuando sea necesario documentar una configuración,
se deben utilizar valores de ejemplo o marcadores
que representen los parámetros requeridos.

Las capturas de pantalla deben revisarse antes
de incorporarse al repositorio.

## 10. Generación de entregables

Una vez finalizado, revisado y validado cada manual,
su versión PDF deberá almacenarse en el directorio
`entregables/`.

Se establece la siguiente nomenclatura para los
documentos finales:

| Código | Archivo |
|---|---|
| RHY-MAN-01 | `RHY-MAN-01_Manual_Instalacion_Configuracion_v1.0.pdf` |
| RHY-MAN-02 | `RHY-MAN-02_Manual_Usuario_v1.0.pdf` |
| RHY-MAN-03 | `RHY-MAN-03_Manual_Tecnico_Mantenimiento_v1.0.pdf` |

Los documentos finales constituyen entregables
complementarios del informe académico del proyecto.

### 10.1. Publicación de documentos finales

Antes de incorporar un documento PDF al directorio
`entregables/`, se deben verificar las siguientes
condiciones:

- Contenido completo.
- Ausencia de secciones pendientes.
- Portada y control documental actualizados.
- Historial de cambios actualizado.
- Índice generado correctamente.
- Referencias cruzadas válidas.
- Tablas y figuras legibles.
- Ausencia de errores de compilación.
- Ausencia de información sensible.
- Revisión general del documento.

Los archivos PDF generados durante el proceso de
elaboración deben permanecer en los directorios
`build/`.

Únicamente las versiones finales y validadas
deben almacenarse en `entregables/`.

## 11. Repositorios relacionados

| Repositorio | Descripción |
|---|---|
| [Rhyzome-Back](https://github.com/s4bb4k/Rhyzome-Back) | Código fuente del backend y servicios de generación procedural e inteligencia artificial. |
| [Rhyzome-Front](https://github.com/s4bb4k/Rhyzome-Front) | Código fuente de la aplicación frontend. |
| [Rhyzome-Documentation](https://github.com/s4bb4k/Rhyzome-Documentation) | Código fuente LaTeX del informe final del proyecto. |
| [Rhyzome-Manuals](https://github.com/s4bb4k/Rhyzome-Manuals) | Código fuente LaTeX de los manuales del sistema. |

## 12. Control de versiones

El repositorio utiliza Git como sistema de control
de versiones y GitHub como plataforma de almacenamiento.

La rama principal del repositorio es `master`.

### 12.1. Convenciones de commits

Se recomienda utilizar la convención Conventional
Commits para registrar los cambios documentales.

| Prefijo | Propósito |
|---|---|
| `docs` | Creación o actualización de documentación. |
| `fix` | Corrección de errores documentales o de compilación. |
| `refactor` | Reorganización de la estructura documental. |
| `style` | Modificaciones de formato y presentación. |
| `chore` | Actividades de configuración y mantenimiento del repositorio. |

Ejemplos:

```text
docs: initialize manuals structure
docs: document installation prerequisites
docs: document backend installation
docs: document frontend installation
docs: update user manual
docs: update technical manual
docs: publish final manuals
fix: correct latex compilation errors
refactor: reorganize shared latex configuration
style: update document cover
chore: update gitignore configuration
```

### 12.2. Registro de cambios

Antes de registrar una modificación, verificar
el estado del repositorio:

```bash
git status
```

Agregar los cambios:

```bash
git add .
```

Crear el commit correspondiente:

```bash
git commit -m "docs: update manuals documentation"
```

Publicar los cambios:

```bash
git push origin master
```

### 12.3. Archivos excluidos

El archivo `.gitignore` permite excluir los archivos
temporales generados durante la compilación de
los documentos.

Entre los archivos excluidos se encuentran:

- Archivos auxiliares de LaTeX.
- Archivos de registro de compilación.
- Archivos temporales de TeXstudio.
- Directorios `build/`.
- Documentos PDF intermedios.
- Archivos temporales del sistema operativo.

Los archivos fuente LaTeX, las imágenes, los recursos
gráficos y los documentos PDF finales ubicados en
`entregables/` forman parte del control de versiones.

## 13. Autor

**Christian Andres Morales Mera**

Maestría Virtual en Computación para el Desarrollo
de Aplicaciones Inteligentes.

Universidad del Valle.

Santiago de Cali, Colombia — 2026.

---

<p align="center">
    <strong>RHYZOME</strong>
    <br>
    Generador Procedural de Mapas 2D para Videojuegos
    <br>
    Documentación técnica y operativa — V2
</p>
