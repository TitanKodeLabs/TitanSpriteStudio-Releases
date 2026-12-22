# Fuentes y sustitución de bibliotecas / Third-party source and replacement

Titan Sprite Studio usa Qt, PySide6 Essentials y Shiboken 6.12.1. Los módulos de Qt del portable son Core, Gui, Widgets, Network y SVG. Los plugins de formatos adicionales proceden de Qt Image Formats. Los textos LGPLv3 y GPLv3, junto con otros avisos de Qt, están en `third-party/` cuando el candidato se construye con `--qt-sources`.

La distribución pública debe ofrecer sin coste las fuentes correspondientes al lado del ZIP en [la misma Release](https://github.com/TitanKodeLabs/TitanSpriteStudio-Releases/releases/tag/v1.0.0). Los archivos de Qt previstos son `qtbase`, `qtsvg`, `qtimageformats` y `pyside-setup`, todos con sufijo `-everywhere-src-6.12.1.tar.xz`. El manifiesto `SHA256SUMS-SOURCES.txt` identifica los archivos revisados. Qt declara que las DLL se construyeron en modo Release, con enlace dinámico y MSVC 2022 para x64. Los archivos oficiales son la base para la reconstrucción. Quedan por acreditar las opciones exactas y cualquier parche aplicado al construir las ruedas.

Las fuentes auxiliares se identifican en [CPython 3.12.10](https://github.com/python/cpython/tree/v3.12.10/PCbuild) y [NumPy 2.5.5](https://pypi.org/project/numpy/2.5.5/). La DLL de OpenBLAS coincide byte a byte con la de la rueda `scipy-openblas64` 0.3.34.237.2 para Windows x64. La rueda incluye avisos de OpenBLAS, LAPACK y runtimes GCC. La receta se mantiene en [openblas-libs](https://github.com/MacPython/openblas-libs).

## Compilación y sustitución

1. Utiliza MSVC x64, CMake y Ninja para construir Qt 6.12.1 en modo Release con bibliotecas compartidas. Construye primero Qt Base y después Qt SVG y Qt Image Formats, usando el `qt-configure-module.bat` de la instalación de Qt Base. Conserva los módulos, plugins y opciones ABI que utiliza el portable.
2. Construye PySide6 y Shiboken 6.12.1 para CPython 3.12 x64 con la misma instalación de Qt. Sigue las instrucciones oficiales de [Qt para Windows](https://doc.qt.io/qt-6/windows-building.html) y [Qt for Python para Windows](https://doc.qt.io/qtforpython-6/building_from_source/windows.html).
3. Cierra la aplicación. Sobre una copia extraída del ZIP, sustituye las DLL de Qt en `_internal`, los bindings y plugins en `_internal/PySide6` y los componentes de Shiboken en `_internal/shiboken6` y `_internal`. Conserva nombres, rutas y compatibilidad ABI. Utiliza un conjunto coherente de DLL, bindings y plugins.
4. Abre el EXE y prueba importar una hoja, detectar y recortar sprites, reproducir la animación y exportar PNG. La licencia freeware preserva la modificación, sustitución y depuración de las bibliotecas conforme a sus licencias.

Build matching Windows x64 shared Qt libraries with MSVC, CMake and Ninja. Build PySide6 and Shiboken against that Qt installation for x64 CPython 3.12. Close the app and replace the ABI-compatible libraries and plugins in an extracted copy using the paths above. Restart and exercise import, detection, cropping, animation and PNG export.

### Pasos para preparar un conjunto Qt compatible

En un terminal de desarrollo x64 de Visual Studio 2022, extrae los cuatro archivos 6.12.1. Usa directorios independientes para fuentes, compilación y prefijo. La configuración de abajo prepara una compilación de sustitución. Los parámetros completos del trabajo original de Qt Group se deben contrastar con sus registros de publicación.

```bat
mkdir C:\work\build-qtbase
cd /d C:\work\build-qtbase
C:\src\qtbase-everywhere-src-6.12.1\configure.bat -opensource -confirm-license -release -shared -prefix C:\qt-rebuild\6.12.1 -nomake examples -nomake tests
cmake --build . --parallel
cmake --install .
mkdir C:\work\build-qtsvg
cd /d C:\work\build-qtsvg
C:\qt-rebuild\6.12.1\bin\qt-configure-module.bat C:\src\qtsvg-everywhere-src-6.12.1
cmake --build . --parallel
cmake --install .
mkdir C:\work\build-qtimageformats
cd /d C:\work\build-qtimageformats
C:\qt-rebuild\6.12.1\bin\qt-configure-module.bat C:\src\qtimageformats-everywhere-src-6.12.1
cmake --build . --parallel
cmake --install .
```

Revisa el resumen de CMake de los tres módulos antes de instalar. Deben estar habilitados Widgets, Network, SVG, la plataforma Windows y los formatos de imagen que vas a sustituir. Guarda `CMakeCache.txt` y los resúmenes para identificar las dependencias externas y los códecs incluidos.

En el árbol extraído de PySide, crea un entorno de CPython 3.12 x64 e instala los requisitos del propio árbol. Define `LLVM_INSTALL_DIR` con el libclang para Windows x64 que proporciona los archivos de configuración de CMake. El SBOM oficial registra CMake 4.3.2, MSVC 19.44.35227.0, enlazador 14.44.35227.0 y configuración Release AMD64. Los bindings oficiales usan `cp310-abi3-win_amd64`, que admite el Python 3.12 incluido.

```bat
cd /d C:\src\pyside-setup-everywhere-src-6.12.1
py -3.12 -m venv C:\work\tss-qt-build
call C:\work\tss-qt-build\Scripts\activate.bat
python -m pip install -r requirements.txt
set "LLVM_INSTALL_DIR=C:\libclang"
set "PATH=%LLVM_INSTALL_DIR%\bin;%PATH%"
python setup.py build --ignore-git --standalone --limited-api=yes --module-subset=Core,Gui,Widgets,Network,Svg --qtpaths=C:\qt-rebuild\6.12.1\bin\qtpaths.exe
```

Usa los binarios de la instalación Qt y del directorio `packages_for_wheel` del resultado. Conserva la ubicación del portable según [las instrucciones de Windows de Qt for Python](https://doc.qt.io/qtforpython-6/building_from_source/windows.html). Si cambias de versión de parche, sustituye juntos DLL Qt, plugins, bindings y Shiboken. Para modificar solo una biblioteca de la misma ABI puedes conservar el resto del conjunto. Verifica qué archivo cargó el proceso con `(Get-Process TitanSpriteStudio).Modules`.

### Otras bibliotecas

- **OpenBLAS**. Extrae la receta `openblas-libs-596ed7c...` y el árbol `OpenBLAS-1ad90fb...`. Usa el trabajo Windows x64 UCRT con `INTERFACE64=1` y el instalador Rtools40 `4.0.0.20220206`. El workflow aplica los parches de su propio árbol y llama a `tools/build_steps_windows.sh`. Para probar el resultado usa una copia extraída del portable, conserva el nombre de la DLL de `_internal/numpy.libs` y respeta los símbolos `scipy_` y el sufijo `64_`. [Trabajo de compilación](https://github.com/MacPython/openblas-libs/actions/runs/39048610721/job/117442314762)
- **CPython, OpenSSL y libffi**. Parte de CPython 3.12.10 y su árbol `PCbuild`. `get_externals.bat` identifica OpenSSL 3.0.16 y libffi 3.4.4. Para reconstruir el runtime de Windows usa la receta `PCbuild/build.bat` con arquitectura x64 y conserva un conjunto compatible de `python312.dll`, módulos `.pyd` y bibliotecas auxiliares. [Instrucciones de CPython](https://github.com/python/cpython/tree/v3.12.10/PCbuild)

### Qué verificar

Para la vía LGPLv3, conserva los avisos y textos, ofrece la fuente correspondiente y permite ejecutar el programa con una biblioteca modificada compatible. El enlace dinámico se comprobó con una modificación de Qt SVG 6.12.1 y con un conjunto coherente alternativo 6.12.0. En la copia 6.12.0 se verificaron arranque, detección y exportación. La reconstrucción independiente desde fuentes, la prueba en Windows limpio y la batería completa con cada DLL alternativa son pruebas de ingeniería. Demuestran portabilidad y reproducibilidad con más alcance que la comprobación de sustitución. [Obligaciones LGPL de Qt](https://www.qt.io/development/open-source-lgpl-obligations)

### Runtime GCC de OpenBLAS

Para reproducir el enlace Windows x64, selecciona UCRT64 en el workflow windows.yml de la receta adjunta. Conserva el mapa exports/output.map que genera el script. Úsalo para identificar los archivos estáticos y miembros realmente enlazados, y comprueba la ausencia de miembros de libquadmath.a antes de sustituir la DLL. Registra la versión del paquete de GCC instalado con Rtools para atribuir sus parches al PKGBUILD correspondiente. El archivo histórico adjunto documenta una receta candidata de GCC 10.3.0.

## Archivos de la Release / Release assets

La lista y las sumas de los archivos fuente de terceros se encuentran en [SHA256SUMS-SOURCES.txt](SHA256SUMS-SOURCES.txt). Los archivos previstos son los cuatro árboles Qt/PySide/Shiboken 6.12.1, CPython 3.12.10, OpenSSL 3.0.16, libffi 3.4.4, Pillow 13.0.0, NumPy 2.5.5 y los árboles y recetas de OpenBLAS y GCC/Rtools documentados arriba. Los avisos y textos están en [licenses](licenses/).

The [source manifest](SHA256SUMS-SOURCES.txt) lists the third-party archives and checksums for this release. The source archives are intended to be available alongside the Windows ZIP. See [licenses](licenses/) for copyright notices and license texts. The application’s own source code is private.
