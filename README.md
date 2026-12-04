# Hello World API

## Develop

Install python virtual environment

    python3 -m venv .venv

Install python app dependencies

    pip install -r requirements.txt

Start development/application on port 8000

    uvicorn main:app --reload --port 8000

## Start dockerize app

    docker-compose up --build

(or `docker compose up --build` on newer Docker versions)

Then try:

    curl http://localhost:8000/
    curl http://localhost:8000/health
    curl "http://localhost:8000/hello/Sam?excited=true"
    curl -X POST http://localhost:8000/items -H "Content-Type: application/json" -d '{"name":"Widget","price":9.99}'
    curl http://localhost:8000/items
    curl http://localhost:8000/items/1
    curl -X DELETE http://localhost:8000/items/1

Interactive docs: http://localhost:8000/docs
