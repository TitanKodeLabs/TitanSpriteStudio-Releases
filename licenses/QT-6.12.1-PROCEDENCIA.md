# Procedencia de Qt, PySide6 y Shiboken 6.12.1 para Windows x64

| Componente | Revisión de la fuente distribuida | Evidencia |
| --- | --- | --- |
| Qt Base | `5af1a37e31a869cd6eb8a73d82e2c71a450e6634` | `.tag` del tarball, etiqueta oficial y referencia externa en el SPDX de PySide6 Essentials. Los 23 624 archivos compartidos con el árbol Git coinciden. El tarball añade `.release-timestamp`. |
| Qt SVG | `ce2d9787bf7c6e4d9ab79b33b99ebbcfec7aef00` | `.tag` del tarball, etiqueta oficial y referencia externa en el SPDX de PySide6 Essentials. Los 646 archivos coinciden con el árbol Git. |
| Qt Image Formats | `032f617fbb10c3116e1cf23b630974f9f729efd1` | `.tag` del tarball y etiqueta oficial. Los 518 archivos coinciden con el árbol Git. El SPDX de PySide no referencia por separado este módulo de plugins. |
| PySide6 y Shiboken | `64a6b68ee0c82fe10e73235113f6362593c33a9a` | Etiqueta oficial y tarball `pyside-setup`. 4 738 archivos coinciden byte a byte. Los tres archivos restantes tienen el mismo texto por líneas y son dos herramientas de despliegue móvil y una página de manual. |

Se cotejaron 32 binarios nativos con las ruedas de Qt Group de PyPI. Los SPDX adjuntos identifican CMake 4.3.2, MSVC 19.44.35227.0, enlazador MSVC 14.44.35227.0 y configuración Release Windows AMD64 para PySide6 y Shiboken. Las ruedas publican `cp310-abi3-win_amd64`, versiones 6.12.1 y soversion 6.12. El script oficial `coin/instructions_utils.py` de esa versión prepara bibliotecas autónomas mediante `--standalone`, activa `--unity`, `--build-tests` y `--limited-api=yes`, y recibe `qtpaths` de la instalación de Qt del trabajo CI. Qt Core declara un binario compartido Release MSVC 2022.

El conjunto distribuido procede sin cambios de las ruedas oficiales. La comparación de árboles identifica las diferencias observadas en los tarballs. Los SBOM públicos no contienen el `CMakeCache.txt` completo del trabajo oficial, la configuración efectiva de todos los códecs o un manifiesto de parches aplicado a todos los componentes. Para acreditar esos datos con precisión, hace falta el resumen de configuración o manifiesto de compilación de Qt Group que corresponda a las ruedas publicadas. Las recetas locales de sustitución describen un conjunto compatible, con sus propios parámetros documentados.

- [Rueda PySide6 Essentials 6.12.1](https://pypi.org/project/PySide6-Essentials/6.12.1/)
- [Rueda Shiboken6 6.12.1](https://pypi.org/project/shiboken6/6.12.1/)
- [Árbol oficial de Qt Base](https://code.qt.io/cgit/qt/qtbase.git/tree/?id=5af1a37e31a869cd6eb8a73d82e2c71a450e6634)
- [Árbol oficial de PySide](https://code.qt.io/cgit/pyside/pyside-setup.git/tree/?id=64a6b68ee0c82fe10e73235113f6362593c33a9a)
