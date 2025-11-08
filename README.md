## GOIT Python Web Homework 8

### Requirements

- Python 3.10
- Docker and Docker Compose
- Poetry

### Installation

```shell
git clone https://github.com/Maryna997/goit-pythonweb-hw-08.git
```

```shell
cd goit-pythonweb-hw-08
```

```shell
docker compose up -d --build
```

```shell
poetry shell
```

```shell
poetry install
```

```shell
alembic upgrade head
```

### Running the Application

```shell
fastapi dev main.py
```

### Testing

Open http://127.0.0.1:8000/docs in your browser
to view the automatically generated Swagger
documentation and test the API.

#### or

You can run the test_api.py script to test the
main features of the API:

```shell
python3 test_api.py
```
