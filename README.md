# Bitget Extractor (AWS Step Functions + Lambda) – LocalStack Edition

Arquitectura **serverless** para extraer **órdenes Futures** de Bitget con **Python (FastAPI)**, **AWS Lambda**, y **AWS Step Functions**. Se ejecuta 100% **sin cuenta AWS** usando **LocalStack**.

## Diagrama (alto nivel)

1. **Coordinator Lambda**: descubre símbolos con órdenes (Futures).
2. **Step Functions (Map)**: ejecuta en **paralelo** la **Worker Lambda** por cada símbolo.
3. **Collector Lambda**: combina, ordena cronológicamente y devuelve el JSON final + tiempo total.
4. **FastAPI**: expone `/extract` y `/result`.

## Requisitos

- Ubuntu con Docker y docker-compose
- Python 3.10+ y `awscli`

## Instalación

```bash
sudo apt-get update
sudo apt-get install -y docker.io docker-compose awscli python3-venv
git clone <este-repo>
cd bitget-extractor
cp .env.example .env
# Rellena .env con tus credenciales de Bitget de PRUEBA
```

## Levantar LocalStack

```bash
docker-compose up -d
```

## Entorno Python

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

## Deploy en LocalStack

```bash
bash infra/deploy.sh
```

## Ejecutar FastAPI

```bash
uvicorn app.main:app --reload --port 8000
```

## Flujo

1. **Iniciar**:
   ```bash
   curl "http://127.0.0.1:8000/extract"
   ```
   Responde con un `executionArn`.

2. **Consultar resultado**:
   ```bash
   curl "http://127.0.0.1:8000/result?executionArn=<EL_ARN>"
   ```

3. Al completar:
   - `out/orders.json` contendrá **todas las órdenes** (combinadas y ordenadas).
   - La respuesta incluirá `elapsed_seconds` (tiempo total).

## Notas de implementación

- **Paginación** y **ventanas temporales (90 días)** para historial completo.
- **Paralelismo** via `Map` con `MaxConcurrency`.
- **Variables** en `.env` (no subas llaves al repo).
- Para migrar a AWS real, elimina `AWS_ENDPOINT`, crea roles IAM, y despliega con SAM/Serverless; el código/ASL no cambia.

## Entregables

- `out/orders.json`
- `elapsed_seconds` de la salida del `/result`.
