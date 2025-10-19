# **agujero**_**negro**

Proyecto de simulación de agujero negro

![agujero_negro](img/hole.jpg)


Aquí está el código fuente del agujero negro, todo estará dentro de un directorio `src` `bin` `inc` en caso de que quieras copiar los archivos.

Estoy escribiendo esto mientras comienzo este proyecto (espero completarlo ;D) aquí está lo que planeo hacer:

1.  Trazado de rayos (Ray-tracing): agregar trazado de rayos a la simulación de gravedad para simular lentes gravitacionales.

2.  Disco de acreción: simular un disco de acreción usando el trazado de rayos + los halos.

3.  Curvatura del espaciotiempo: demostrar visualmente la "trampilla en el espaciotiempo" que son los agujeros negros usando una cuadrícula de espaciotiempo.

4.  [opcional] intentar que se ejecute en tiempo real ;D

Espero que funcione :/

Edición: Después de la finalización del proyecto -

## **Requisitos de compilación:**

1.  Compilador de C++ que admita C++17 o posterior.

2.  [Cmake](https://cmake.org/)

3.  [Vcpkg](https://vcpkg.io/en/)

4.  [Git](https://git-scm.com/)

## **Instrucciones de compilación:**

1.  Clona el repositorio:
    *   `git clone https://github.com/kavan010/black_hole.git`
2.  Entra en el directorio recién clonado
    *   `cd ./black_hole`
3.  Instala las dependencias con Vcpkg
    *   `vcpkg install`
4.  Obtén la ruta del archivo de la cadena de herramientas de cmake de vcpkg
    *   `vcpkg integrate install`
    *   Esto mostrará algo como: `CMake projects should use: "-DCMAKE_TOOLCHAIN_FILE=/path/to/vcpkg/scripts/buildsystems/vcpkg.cmake"`
5.  Crea un directorio de compilación
    *   `mkdir build`
6.  Configura el proyecto con CMake
    *   `cmake -B build -S . -DCMAKE_TOOLCHAIN_FILE=/path/to/vcpkg/scripts/buildsystems/vcpkg.cmake`
    *   Usa la ruta de la cadena de herramientas de cmake de vcpkg de arriba
7.  Construye el proyecto
    *   `cmake --build build`
8.  Ejecuta el programa
    *   Los ejecutables se encontrarán en la carpeta de compilación

### Alternativa: solución para Debian/Ubuntu con apt

Si no quieres usar vcpkg, o simplemente necesitas una forma rápida de instalar los paquetes de desarrollo nativos en Debian/Ubuntu, instala estos paquetes y luego ejecuta los pasos normales de CMake anteriores:

```bash
sudo apt update
sudo apt install build-essential cmake \
    libglew-dev libglfw3-dev libglm-dev libgl1-mesa-dev
```

Esto proporciona los archivos de desarrollo de GLEW, GLFW, GLM y OpenGL para que las llamadas a `find_package(...)` en `CMakeLists.txt` puedan localizar las bibliotecas. Después de instalar, ejecuta los comandos `cmake -B build -S .` y `cmake --build build` como se muestra en las Instrucciones de compilación.

## **Cómo funciona el código:**

para 2D: simple, solo ejecuta `2D_lensing.cpp` con las dependencias necesarias instaladas.

para 3D: `black_hole.cpp` y `geodesic.comp` trabajan juntos para ejecutar la simulación más rápido usando la GPU, esencialmente envía un UBO y `geodesic.comp` realiza cálculos pesados usando esos datos.

debería funcionar con las dependencias necesarias instaladas, sin embargo, solo lo he ejecutado en Windows con mi GPU, ¡así que no estoy seguro!

Avísame si te gustaría una explicación detallada de cómo funciona el código también :)

"# Black-Hole" 
