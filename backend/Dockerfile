FROM docker.io/library/python:3.14-slim

RUN groupadd -r backend-user && \
  useradd --no-log-init -r -g backend-user backend-user

USER backend-user

WORKDIR /app

COPY app.py .

EXPOSE 8080/tcp

CMD [ "python", "app.py" ]
