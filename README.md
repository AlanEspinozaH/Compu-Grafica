# Comp-Grafica-UNI

Repositorio de clase de prácticas, apuntes y ejemplos de Computación Gráfica, OpenGL, Pygame, shaders, texturas, OpenCV y visión por computadora. Profesor: Peter Montalvo 

Este repositorio está organizado por semanas. Cada carpeta contiene ejercicios, scripts y notas específicas. La guía general de instalación está en este archivo; los comandos particulares de cada práctica deben documentarse dentro del `README.md` de su respectiva semana.

## Estructura general

```txt
Comp-Grafica-UNI/
├── Semana9-PyOpenGL_Intro/
├── Semana10-SystemasL Polygon TriangleFan y Strip/
├── Semana10-ShadersYCamara/
├── Semana11-Mas Shaders/
├── Semana12 - Texturas e Iluminación/
├── Semana13/
├── Semana 14/
├── requirements.txt
├── .gitignore
└── README.md
```

## Requisitos generales

* Python 3
* Git
* VS Code
* Extensión de Python para VS Code
* Entorno virtual de Python
* Dependencias Python instaladas con `pip`

Para las prácticas de OpenGL/Pygame se usan principalmente:

```txt
numpy
pygame
PyOpenGL
```

Algunas semanas pueden requerir dependencias adicionales como:

```txt
opencv-python
streamlit
mediapipe
tensorflow
```

Revisar el `README.md` de cada semana antes de ejecutar sus scripts.

---

# Instalación en Ubuntu / Linux

## 1. Instalar dependencias del sistema

```bash
sudo apt update
sudo apt install -y python3-venv python3-pip libgl1-mesa-dri libglu1-mesa mesa-utils
```

## 2. Clonar el repositorio

```bash
git clone <URL-DE-TU-REPOSITORIO>
cd Comp-Grafica-UNI
```

## 3. Crear entorno virtual

```bash
python3 -m venv .venv
```

## 4. Activar entorno virtual

```bash
source .venv/bin/activate
```

Debe aparecer algo similar a esto en la terminal:

```bash
(.venv) usuario@pc:~/Comp-Grafica-UNI$
```

## 5. Actualizar herramientas base

```bash
python -m pip install --upgrade pip setuptools wheel
```

## 6. Instalar dependencias

```bash
python -m pip install -r requirements.txt
```

Si todavía no existe `requirements.txt`, instalar manualmente las dependencias base:

```bash
python -m pip install numpy pygame PyOpenGL
```

## 7. Verificar instalación

```bash
python - <<'PY'
import sys
import numpy
import pygame
from OpenGL.GL import *
from OpenGL.GLU import *

print("Python:", sys.executable)
print("NumPy:", numpy.__version__)
print("Pygame:", pygame.version.ver)
print("PyOpenGL OK")
PY
```

---

# Instalación en Windows 11

## 1. Instalar programas necesarios

Instalar:

* Python 3 desde la página oficial de Python.
* Git para Windows.
* Visual Studio Code.
* Extensión de Python para VS Code.

Durante la instalación de Python, marcar la opción:

```txt
Add python.exe to PATH
```

## 2. Abrir PowerShell

Abrir PowerShell en la carpeta donde quieres guardar el proyecto.

## 3. Clonar el repositorio

```powershell
git clone <URL-DE-TU-REPOSITORIO>
cd Comp-Grafica-UNI
```

## 4. Crear entorno virtual

```powershell
py -m venv .venv
```

## 5. Activar entorno virtual

```powershell
.\.venv\Scripts\Activate.ps1
```

Debe aparecer algo parecido a:

```powershell
(.venv) PS C:\Users\TuUsuario\Comp-Grafica-UNI>
```

## 6. Error posible de PowerShell

Si aparece un error indicando que la ejecución de scripts está deshabilitada, ejecutar:

```powershell
Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser
```

Luego cerrar y volver a abrir PowerShell, entrar otra vez al proyecto y activar el entorno:

```powershell
.\.venv\Scripts\Activate.ps1
```

## 7. Actualizar herramientas base

```powershell
python -m pip install --upgrade pip setuptools wheel
```

## 8. Instalar dependencias

```powershell
python -m pip install -r requirements.txt
```

Si todavía no existe `requirements.txt`, instalar manualmente:

```powershell
python -m pip install numpy pygame PyOpenGL
```

## 9. Verificar instalación

```powershell
python -c "import numpy, pygame; from OpenGL.GL import *; from OpenGL.GLU import *; print('Entorno OK')"
```

---

# Configuración en VS Code

## 1. Abrir la carpeta completa del proyecto

No abrir solo un archivo `.py`. Abrir la carpeta raíz:

```bash
code .
```

## 2. Seleccionar intérprete de Python

En VS Code:

1. Presionar `Ctrl + Shift + P`.
2. Buscar `Python: Select Interpreter`.
3. Seleccionar el intérprete del entorno virtual.

En Ubuntu debe ser algo como:

```txt
.venv/bin/python
```

En Windows debe ser algo como:

```txt
.venv\Scripts\python.exe
```

## 3. Ejecutar archivos

Desde la terminal integrada de VS Code:

Ubuntu:

```bash
source .venv/bin/activate
python "Semana10-SystemasL Polygon TriangleFan y Strip/2. Sistemas - Lindenmayer.py"
```

Windows PowerShell:

```powershell
.\.venv\Scripts\Activate.ps1
python "Semana10-SystemasL Polygon TriangleFan y Strip/2. Sistemas - Lindenmayer.py"
```

---

# Crear o actualizar `requirements.txt`

Después de instalar las dependencias necesarias dentro del entorno virtual:

```bash
python -m pip freeze > requirements.txt
```

Sin embargo, para este repo conviene mantener un `requirements.txt` simple y revisado manualmente, por ejemplo:

```txt
numpy
pygame
PyOpenGL
opencv-python
streamlit
mediapipe
```

No agregar `.venv/` al repositorio.

---

# Problemas frecuentes

## `ModuleNotFoundError: No module named 'numpy'`

El entorno virtual no está activado o no se instalaron las dependencias.

Solución:

```bash
python -m pip install numpy
```

## `ModuleNotFoundError: No module named 'pygame'`

Solución:

```bash
python -m pip install pygame
```

## `ModuleNotFoundError: No module named 'OpenGL'`

Solución:

```bash
python -m pip install PyOpenGL
```

## `ImportError: libGLU.so.1`

En Ubuntu/Linux falta la librería GLU del sistema.

Solución:

```bash
sudo apt install -y libglu1-mesa
```

## VS Code ejecuta `/usr/bin/python3` en vez del entorno virtual

Seleccionar el intérprete correcto con:

```txt
Python: Select Interpreter
```

Debe apuntar a `.venv`.

---

# Buenas prácticas del repositorio

* No subir `.venv/`.
* No subir `__pycache__/`.
* No subir archivos generados innecesarios.
* No subir videos pesados si no son estrictamente necesarios.
* Documentar cada semana con su propio `README.md`.
* Mantener comandos para Ubuntu y Windows.
* Usar rutas entre comillas cuando tengan espacios.
* Revisar el `README.md` de cada carpeta antes de ejecutar scripts.

