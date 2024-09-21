<h1 align="center"> Please Just Texting</h1>
<p align="center">A repository dedicated to promoting text-based communication, discouraging the use of images or other media. Ideal for those who prefer simplicity and clarity in their exchanges.</p>

<p align="center"><img src="https://raw.githubusercontent.com/f-lab-edu/please-just-texting/0dca576417ab5f28eb80acccd85d88b82129263e/logo.svg" width=240></p>

## Getting Started

### Installation

Run the following:

```bash
sudo apt update
sudo apt upgrade -y
sudo apt install -y pkg-config default-libmysqlclient-dev build-essential pkg-config
poetry install
```

## Architecture

![](https://github.com/f-lab-edu/please-just-texting/blob/main/assets/architecture.png?raw=true)

## Tech Stack

This project is built with:

| Category               | Technologies         |
| :--------------------- | :------------------- |
| **Framework**          | FastAPI, Jinja2      |
| **Database**           | MySQL, Alembic       |
| **Contrainerization**  | Docker               |
| **Code Quality Tools** | black, flake8, isort |
| **Data Validation**    | Pydantic             |

## Linting

This project uses linting solution as follows:

| Name   | Description                           |
| :----- | :------------------------------------ |
| black  | Automated Python code styler.         |
| flake8 | PEP8 based Python code style checker. |
| isort  | Python import packages order checker. |
| mypy   | Python type checking tool.            |

### How to use lint

**black**

```bash
black . --fix
```

**flake8**

```bash
flake8 .
```

**isort**

```bash
isort .
```

**mypy**

```bash
mypy .
```

## Requriement
### Python
- FastAPI
- Swagger
- SQL Alchemy
- pytest or unittest
- JWT
### Database
- PostgreSQL
### Redis
### Docker
### AWS

## Features
### Account and Authentication
- [signin](https://github.com/f-lab-edu/please-just-texting/wiki/signin)
- singup
- recovery_name
- reset_passowrd
- delete
- [Authentication](https://github.com/f-lab-edu/please-just-texting/wiki/Authentication)

### Calendar Service
- [Add Event](https://github.com/f-lab-edu/please-just-texting/wiki/Service) 

## Directory
```
.
├── Dockerfile
├── README.md
├── __pycache__
│   └── test.cpython-311.pyc
├── alembic
│   ├── README
│   ├── __pycache__
│   ├── env.py
│   ├── script.py.mako
│   └── versions
├── alembic.ini
├── app
│   ├── __init__.py
│   ├── __pycache__
│   ├── dependencies.py
│   ├── main.py
│   ├── models
│   ├── prompts
│   ├── routers
│   ├── schemas.py
│   ├── services
│   ├── settings.py
│   ├── tests
│   └── utils
├── assets
│   └── architecture.png
├── aws
│   ├── README.md
│   ├── THIRD_PARTY_LICENSES
│   ├── dist
│   └── install
├── awscliv2.zip
├── credentials.json
├── docker-compose.yml
├── logo.svg
├── models.py
├── mypy.ini
├── poetry.lock
├── pyproject.toml
├── requirements.txt
└── token.pickle
```
