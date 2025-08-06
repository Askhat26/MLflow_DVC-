FROM python:3.11.9-slim-buster

RUN apt update -y && apt install -y awscli

WORKDIR /app

COPY . /app
RUN pip install --upgrade pip \
    && pip install -r requirements.txt

CMD ["python3", "app.py"]
