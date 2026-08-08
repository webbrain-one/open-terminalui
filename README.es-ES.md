

# open-terminalui

[![PyPI - Version](https://img.shields.io/pypi/v/open-terminalui.svg)](https://pypi.org/project/open-terminalui)
[![PyPI - Python Version](https://img.shields.io/pypi/pyversions/open-terminalui.svg)](https://pypi.org/project/open-terminalui)

![open-terminalui screenshot](artifacts/open-terminalui.png)

-----

**open-terminalui** es una interfaz de usuario moderna basada en terminal para interactuar con LLM locales impulsados por Ollama. Proporciona una interfaz de chat intuitiva con gestión de documentos, capacidades de búsqueda vectorial y un diseño limpio y responsivo creado con Textual.

## Tabla de Contenidos

- [Instalación](#installation)
  - [Prerrequisitos](#prerequisites)
- [Desarrollo](#development)
- [Licencia](#license)

## Instalación

### Prerrequisitos

`open-terminalui` requiere Ollama para ejecutar LLM locales. Sigue estos pasos para configurar tu entorno:

#### 1. Instalar Ollama

Visita [https://ollama.ai](https://ollama.ai) y descarga Ollama para tu sistema operativo, o utiliza los siguientes comandos:

**macOS:**
```bash
brew install ollama
```

**Linux:**
```bash
curl -fsSL https://ollama.ai/install.sh | sh
```

**Windows:**
Descarga el instalador desde [https://ollama.ai/download](https://ollama.ai/download)

#### 2. Descargar el modelo Llama 3.2

Después de instalar Ollama, descarga el modelo llama3.2:

```bash
ollama pull llama3.2
```

#### 3. Iniciar Ollama

Inicia el servicio de Ollama:

```bash
ollama serve
```

Nota: En macOS y Windows, Ollama generalmente se inicia automáticamente. En Linux, es posible que debas ejecutar este comando o configurarlo como un servicio.

#### 4. Instalar open-terminalui

Instala `open-terminalui` usando pipx:

```bash
pipx install open-terminalui
```

Si no tienes pipx instalado, puedes instalarlo con:

```bash
# macOS
brew install pipx
pipx ensurepath

# Linux
python3 -m pip install --user pipx
python3 -m pipx ensurepath

# Windows
python -m pip install --user pipx
python -m pipx ensurepath
```

#### 5. Ejecutar open-terminalui

Inicia la aplicación:

```bash
open-terminalui
```

La interfaz de terminal se iniciará y se conectará a tu instancia local de Ollama ejecutando llama3.2.

## Desarrollo

### Instalación

```bash
uv sync
```

### Pruebas

```bash
textual run --dev open_terminalui.entry_points:app
```

En una consola separada
```bash
textual console  # All logs
textual console -x SYSTEM -x EVENT -x DEBUG -x INFO # Minimal logs
```

## Licencia

`open-terminalui` se distribuye bajo los términos de la licencia [MIT](https://spdx.org/licenses/MIT.html).
