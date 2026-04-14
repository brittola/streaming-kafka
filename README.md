# Workshop - Data Streaming Local com Kafka

Pipeline local de streaming usando Kafka, Parquet, Iceberg e camadas Bronze, Silver e Gold.
Dataset: aeroportos do OpenFlights.

## Pre-requisitos

- Python 3.10+
- Docker + Docker Compose
- Java 17+

## Setup

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

## Execucao

### 1. Subir o Kafka

```bash
docker compose up -d
```

### 2. Producer - enviar dados para o Kafka

```bash
python producer.py
```

### 3. Consumer Bronze - consumir e gravar Parquet

Rodar em outro terminal, enquanto o producer envia dados:

```bash
python consumer_bronze.py
```

Parar com `Ctrl+C` apos o producer finalizar.

### 4. Silver - transformar Bronze em Iceberg

```bash
python silver_iceberg.py
```

### 5. Gold - filtrar aeroportos do Brasil

```bash
python gold_brazil.py
```

## Estrutura do projeto

```
docker-compose.yml
requirements.txt
producer.py
consumer_bronze.py
silver_iceberg.py
gold_brazil.py
data/
  bronze/      -> Parquet (camada Bronze)
  warehouse/   -> Iceberg (camadas Silver e Gold)
```
