# PygameShader Documentation

[![Build and Deploy Sphinx Documentation](https://github.com/yoyoberenguer/PygameShader_Documentation/actions/workflows/documentation.yml/badge.svg?branch=develop&event=deployment_status)](https://github.com/yoyoberenguer/PygameShader_Documentation/actions/workflows/documentation.yml)
[![Build and Deploy Sphinx Documentation](https://github.com/yoyoberenguer/PygameShader_Documentation/actions/workflows/documentation.yml/badge.svg?branch=develop&event=deployment)](https://github.com/yoyoberenguer/PygameShader_Documentation/actions/workflows/documentation.yml)
[![Build and Deploy Sphinx Documentation](https://github.com/yoyoberenguer/PygameShader_Documentation/actions/workflows/documentation.yml/badge.svg?branch=main)](https://github.com/yoyoberenguer/PygameShader_Documentation/actions/workflows/documentation.yml)
<br>
![GitHub stars](https://img.shields.io/github/stars/yoyoberenguer/PygameShader_Documentation?style=plastic)
![GitHub forks](https://img.shields.io/github/forks/yoyoberenguer/PygameShader_Documentation?style=plastic)
![GitHub issues](https://img.shields.io/github/issues/yoyoberenguer/PygameShader_Documentation?style=plastic)
![GitHub last commit](https://img.shields.io/github/last-commit/yoyoberenguer/PygameShader_Documentation?plastic)


This repository contains the source files used to generate the **PygameShader documentation** with [Sphinx](https://www.sphinx-doc.org/).

The documentation is written in reStructuredText (`.rst`) and includes images, examples, translations, and custom stylesheets.

## 1. Download the source files

Clone the repository:

```bash
git clone https://github.com/yoyoberenguer/PygameShader_Documentation.git
```

Alternatively, download the repository as a ZIP archive from GitHub and extract it.

### Repository structure

```text
PygameShader_Documentation/
|
+-- README.md
|
+-- Sphinx/
    |
    +-- conf.py
    +-- index.rst
    +-- Shader.rst
    +-- Shader_gpu.rst
    +-- PygameTools.rst
    +-- BlendFlags.rst
    +-- BurstSurface.rst
    +-- RGBConvert.rst
    +-- images/
    +-- locale/
    +-- _static/
    +-- _templates/
    +-- Makefile
    +-- make.bat
```

## 2. Install Python

Python 3 must be installed on your system.

Check your Python installation:

```bash
python --version
```

Check that pip is available:

```bash
python -m pip --version
```

## 3. Install Sphinx

It is recommended to use a Python virtual environment.

### Windows (PowerShell)

Navigate to the downloaded repository:

```powershell
cd PygameShader_Documentation
```

Create a virtual environment:

```powershell
python -m venv venv
```

Activate it:

```powershell
.\venv\Scripts\Activate.ps1
```

Install Sphinx:

```powershell
python -m pip install --upgrade pip
python -m pip install sphinx
```

If PowerShell prevents script execution, you can activate the environment using:

```powershell
.\venv\Scripts\activate.bat
```

### Linux / macOS

Navigate to the downloaded repository:

```bash
cd PygameShader_Documentation
```

Create and activate a virtual environment:

```bash
python3 -m venv venv
source venv/bin/activate
```

Install Sphinx:

```bash
python -m pip install --upgrade pip
python -m pip install sphinx
```

## 4. Generate the HTML documentation

Move into the Sphinx source directory:

```bash
cd Sphinx
```

Generate the HTML documentation using the Sphinx command:

```bash
python -m sphinx -b html . _build/html
```

Alternatively, use the platform-specific build script.

**Windows:**

```powershell
.\make.bat html
```

**Linux / macOS:**

```bash
make html
```

Sphinx reads the configuration from `conf.py`, processes the `.rst` files, and generates the HTML documentation.

## 5. View the generated documentation

After a successful build, the generated HTML files are located in:

```text
Sphinx/_build/html/
```

Open the main documentation page in your web browser.

**Windows:**

```powershell
Start-Process .\_build\html\index.html
```

**Linux:**

```bash
xdg-open _build/html/index.html
```

**macOS:**

```bash
open _build/html/index.html
```

## 6. Generate the documentation in French

The repository includes French translation files under:

```text
Sphinx/locale/fr/LC_MESSAGES/
```

To build the French documentation, run the following command from the `Sphinx` directory:

```bash
python -m sphinx -b html -D language=fr . _build/html/fr
```

The generated French documentation will be available in:

```text
Sphinx/_build/html/fr/
```

To build the English documentation, run the following command from the `Sphinx` directory:

```bash
python -m sphinx -b html -D language=uk . _build/html/uk
```

The generated english documentation will be available in:

```text
Sphinx/_build/html/uk/
```

## 7. Clean the generated files

To remove the previous Sphinx build and generate the documentation again, use:

```bash
python -m sphinx -M clean . _build
```

Then rebuild:

```bash
python -m sphinx -b html . _build/html
```

## 8. Troubleshooting

### Sphinx is not recognized

If the `sphinx-build` command is not recognized, make sure your virtual environment is activated.

You can also invoke Sphinx directly through Python:

```bash
python -m sphinx -b html . _build/html
```

### Missing Sphinx extensions or themes

If Sphinx reports that an extension or theme cannot be imported, check the `extensions` and `html_theme` settings in `conf.py`.

Install the missing Python package with:

```bash
python -m pip install PACKAGE_NAME
```

Replace `PACKAGE_NAME` with the required package.

### Documentation build warnings

Some warnings may indicate missing references, images, or incorrect reStructuredText syntax. Review the terminal output and correct the corresponding `.rst` source files.

---

## Documentation source

**Documentation repository:**  
https://github.com/yoyoberenguer/PygameShader_Documentation

**Main project:**  
https://github.com/yoyoberenguer/PygameShader

**Author:** Yoann Berenguer

**Documentation generator:** [Sphinx](https://www.sphinx-doc.org/)
