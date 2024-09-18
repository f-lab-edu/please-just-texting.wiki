<h1 align="center"> Please Just Texting</h1>
<p align="center">A repository dedicated to promoting text-based communication, discouraging the use of images or other media. Ideal for those who prefer simplicity and clarity in their exchanges.</p>

<p align="center"><img src="https://raw.githubusercontent.com/f-lab-edu/please-just-texting/0dca576417ab5f28eb80acccd85d88b82129263e/logo.svg" width=240></p>

## Getting Started

### Installation

Run the following:

```bash
make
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


## Tech Spec
### Membership
- [로그인](https://github.com/f-lab-edu/please-just-texting/wiki/%EB%A1%9C%EA%B7%B8%EC%9D%B8) 
- [계정관리](https://github.com/f-lab-edu/please-just-texting/wiki/%EA%B3%84%EC%A0%95%EA%B4%80%EB%A6%AC)

## 대화 기반 일정 추가 서비스
* Summary: 메신저에서 텍스트 내역에 기반한, 캘린더에 일정을 자동으로 관리해주는 서비스입니다.
* Background: 카카오톡과 같은 메시저를 통해 만남일정을 정하게 됩니다. 정해진 일정을 기록하기 위해 캘린더에 접근해야합니다. 직접 캘린더에 접근하지 않고도, 일정을 기록하고 관리할 수 있는 서비스가 있다 편의성을 높일 수 있을거라 예사됩니다.
 