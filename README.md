# High-Load Service with AI-Optimization

Высоконагруженный сервис на Go с обработкой потоковых метрик, аналитикой в реальном времени и автоматическим масштабированием в Kubernetes.

## Что делает сервис

Принимает метрики от IoT-устройств в реальном времени, считает скользящее среднее, детектирует аномалии по Z-score и предоставляет метрики в Prometheus.

## Основные компоненты

- **Go Service** — HTTP-сервер для приёма и обработки метрик  
- **Redis** — быстрый кэш для последних значений метрик  
- **Analytics** — rolling average + z-score anomaly detection  
- **Prometheus** — сбор и хранение метрик мониторинга  
- **Kubernetes + HPA** — автоматическое горизонтальное масштабирование

## Требования

- Go 1.22 или новее  
- Docker  
- Kubernetes (Minikube / Kind / любой облачный кластер)  
- kubectl

## Быстрый старт

### 1. Локальная разработка

```bash
# Зависимости
go mod download

# Запуск Redis
docker run -d -p 6379:6379 --name redis redis:7-alpine

# Запуск сервиса
export REDIS_ADDR=localhost:6379
export REDIS_PASSWORD=""
go run ./cmd/service
2. Развертывание в Kubernetes (Minikube)
Bash# Запуск кластера
minikube start --cpus=2 --memory=4096

# Включаем metrics-server (нужен для HPA)
minikube addons enable metrics-server

# Сборка и загрузка образа
./scripts/build.sh
minikube image load go-service:latest

# Деплой всего стека
./scripts/deploy.sh

# Смотрим что развернулось
kubectl get pods,svc,hpa -l app=go-service
3. Доступ к сервису
Bash# Проброс порта
kubectl port-forward svc/go-service 8080:80

# Проверяем
curl http://localhost:8080/health
curl http://localhost:8080/analyze

# Отправляем тестовую метрику
curl -X POST http://localhost:8080/metrics \
  -H "Content-Type: application/json" \
  -d '{"timestamp": 1734979200, "cpu": 67.8, "rps": 2340}'
API Endpoints
textPOST   /metrics      → отправка новой метрики (JSON)
GET    /analyze      → текущая аналитика (средние, аномалии)
GET    /health       → проверка состояния
GET    /metrics      → Prometheus-метрики
Мониторинг
Prometheus + Grafana (рекомендуемый способ)
Bashhelm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm repo update

helm install monitoring prometheus-community/kube-prometheus-stack \
  --namespace monitoring --create-namespace

# Доступ
kubectl port-forward -n monitoring svc/monitoring-kube-prometheus-prometheus 9090:9090
kubectl port-forward -n monitoring svc/monitoring-grafana          3000:80
Логин Grafana: admin
Пароль: prom-operator (или смотрите в секрете)
Нагрузочное тестирование
Bash# Установка (если ещё не стоит)
pip install locust

# Запуск теста 1000 RPS в течение 5 минут
./scripts/load-test.sh http://localhost:8080 1000 300
Структура проекта
text.
├── cmd/service/           # Точка входа приложения
├── internal/
│   ├── analytics/         # Логика rolling average и детекции аномалий
│   ├── cache/             # Работа с Redis
│   └── metrics/           # Prometheus-метрики
├── k8s/                   # Все Kubernetes-манифесты
│   ├── deployments/
│   ├── services/
│   ├── configmaps/
│   ├── hpa/
│   └── ingress/
├── scripts/               # Удобные скрипты для сборки/деплоя/теста
└── xtemp/                 # Временные файлы (в gitignore)
Алгоритмы аналитики
Rolling Average
• Окно: последние 50 событий
• Используется для сглаживания и базового прогноза
Anomaly Detection
• Метод: Z-score
• Порог: 2σ
• Окно анализа: 50 последних событий
Автоматическое масштабирование (HPA)

Минимум реплик: 2
Максимум реплик: 5
Цель: 70% CPU utilization

Целевые показатели производительности

Поддерживаемая нагрузка: ≥ 1000 RPS
p95 latency: < 50 мс
Точность обнаружения аномалий: > 70%

