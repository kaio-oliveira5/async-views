# Async Views — Django

Projeto desenvolvido como exercício do curso de **Desenvolvedor Full Stack Python da EBAC**, com foco em **views assíncronas no Django**.

##  Sobre o projeto

O objetivo deste exercício é implementar uma **view assíncrona utilizando `async` e `await`**, demonstrando o funcionamento de operações assíncronas no Django.

A view realiza uma contagem de 1 a 5 utilizando `asyncio.sleep()` e exibe os resultados no terminal.

##  Tecnologias utilizadas

* Python
* Django
* asyncio
* Uvicorn
* HTTPX

##  Como executar

Clone o repositório:

```bash
git clone URL_DO_REPOSITORIO
```

Entre na pasta do projeto:

```bash
cd async-views
```

Crie e ative o ambiente virtual:

```bash
python -m venv env
source env/bin/activate
```

Instale as dependências:

```bash
pip install django httpx uvicorn
```

Execute o servidor:

```bash
uvicorn --reload asyncviews.asgi:application
```

Acesse no navegador:

```text
http://127.0.0.1:8000/exercise/
```

##  Exercício

Este projeto faz parte do módulo de **Concorrência em Django** da EBAC e demonstra a utilização de uma **view assíncrona nativa do Django**.
