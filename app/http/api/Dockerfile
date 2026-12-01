FROM python:3.8-slim

WORKDIR /app

RUN pip install pipenv

COPY Pipfile Pipfile.lock ./

RUN pipenv install --system --deploy

COPY . .

ENV FLASK_APP=app/http/api/endpoints.py
ENV FLASK_ENV=development

EXPOSE 4433

CMD ["flask", "run", "--host=0.0.0.0", "--port=4433"]
