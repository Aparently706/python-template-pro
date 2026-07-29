# Python Template Pro

Plantilla base para proyectos en Python con herramientas de desarrollo configuradas.

## Herramientas incluidas

- Python 3
- Black (formateador de código)
- Flake8 (análisis de estilo)
- Pytest (pruebas)
- python-dotenv (variables de entorno)
- VS Code configurado para formatear automáticamente al guardar

## Estructura del proyecto

```
python-template-pro/
│
├── src/
│   ├── __init__.py
│   └── main.py
│
├── tests/
│   ├── __init__.py
│   └── test_sample.py
│
├── .vscode/
│   └── settings.json
│
├── requirements.txt
├── .gitignore
└── README.md
```

## Instalación

Clonar el repositorio:

```bash
git clone https://github.com/Aparently706/python-template-pro.git
```

Entrar al proyecto:

```bash
cd python-template-pro
```

Crear un entorno virtual:

```bash
python -m venv .venv
```

Activar el entorno virtual:

macOS/Linux:

```bash
source .venv/bin/activate
```

Windows:

```bash
.venv\Scripts\activate
```

Instalar las dependencias:

```bash
pip install -r requirements.txt
```

## Ejecutar pruebas

```bash
pytest
```

## Autor

Carlos Manuel Cabarcos Troitino