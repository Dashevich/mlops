# ДЗ-2. Одна модель, два интерфейса: Docker и gRPC


## Запуск и проверка

Команды выполняются из `starter/`. В Git Bash на Windows сначала выполните `export MSYS_NO_PATHCONV=1`
и пишите `"$(pwd -W)/../assets"` вместо `"$PWD/../assets"`.

```bash
bash run_tools.sh python download_model.py
bash run_tools.sh pytest -q tests/test_given.py

bash run_tools.sh python -m grpc_tools.protoc -Iproto   --python_out=. --grpc_python_out=. proto/predict.proto
bash run_tools.sh pytest -q

docker build -t hw2:model .
docker volume create hw2-logs
docker run -d --name hw2-http --network hw2-network -p 127.0.0.1:8000:8000   --mount type=bind,source="$PWD/../assets",target=/models,readonly   --mount type=volume,source=hw2-logs,target=/logs   hw2:model http
docker run -d --name hw2-grpc --network hw2-network -p 127.0.0.1:50051:50051   --mount type=bind,source="$PWD/../assets",target=/models,readonly   --mount type=volume,source=hw2-logs,target=/logs   hw2:model grpc
curl http://127.0.0.1:8000/health
docker logs hw2-grpc

bash run_tools.sh python check.py   --http http://hw2-http:8000 --grpc hw2-grpc:50051 --report state/responses.json
docker exec hw2-http python -c   'from pathlib import Path; Path("/models/write-probe").write_text("x")'
docker exec hw2-http cat /logs/requests.jsonl
docker rm -f hw2-http hw2-grpc
docker run -d --name hw2-http --network hw2-network -p 127.0.0.1:8000:8000   --mount type=bind,source="$PWD/../assets",target=/models,readonly   --mount type=volume,source=hw2-logs,target=/logs   hw2:model http
docker exec hw2-http cat /logs/requests.jsonl
docker rm -f hw2-http
empty_dir=$(mktemp -d)
docker run --rm --mount type=bind,source="$empty_dir",target=/models,readonly hw2:model http
```

## Вывод pytest

```
$ bash run_tools.sh pytest -q
............................                                             [100%]
28 passed, 1 warning in 12.27s
```

## Вывод клиента

```
cats-default: In this image we can see two cats on the couch.
bee-24: In this image there are flowers and plants.
candy-24: In this image we can see a hand with some objects on it.
cats-one-token: In
OK: 4 captions × Python/HTTP/gRPC; 6 shared invalid inputs + invalid HTTP base64
```

## Ошибки из шага 3

Запись в каталог модели:

```
OSError: [Errno 30] Read-only file system: '/models/write-probe'
```

Запуск без весов:

```
FileNotFoundError: Model files missing in /models
```

## Журнал до и после замены контейнеров

gRPC `request_id`: `9f7a13653dff47ce82d9a956c98bf8e6`

До:

```
{"time": 1796244936.6143608, "protocol": "grpc", "max_new_tokens": 24, "caption": "In this image we can see two cats on the couch.", "model_version": "smolvlm-256m-7e3e67edbbed-caption-v1", "request_id": "9f7a13653dff47ce82d9a956c98bf8e6", "image_sha256": "03e3947df1ec190bbcc1f3cf47e56a5b60f9415be1ba072d1837d49380538b5c"}
```

После `docker rm -f hw2-http hw2-grpc` и нового запуска `hw2-http`:

```
{"time": 1796244936.6143608, "protocol": "grpc", "max_new_tokens": 24, "caption": "In this image we can see two cats on the couch.", "model_version": "smolvlm-256m-7e3e67edbbed-caption-v1", "request_id": "9f7a13653dff47ce82d9a956c98bf8e6", "image_sha256": "03e3947df1ec190bbcc1f3cf47e56a5b60f9415be1ba072d1837d49380538b5c"}
```

## Свои тесты

Оба теста — в конце [starter/tests/test_service.py](starter/tests/test_service.py).

- `test_http_accepts_exact_pixel_limit` — картинка ровно 1024×1024 пикселей (это максимум) должна приниматься.
  Ловит ошибку, когда лимит проверяется через `>=` вместо `>` и такая картинка ошибочно отклоняется.
- `test_rpc_rejects_valid_gif` — нормальный GIF должен отклоняться с `INVALID_ARGUMENT`, потому что
  разрешены только JPEG и PNG. Ловит обработчик, который не проверяет формат файла.
