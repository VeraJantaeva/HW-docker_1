# Сборка образа
docker build -t my-nginx .

# Запуск контейнера
docker run -d -p 8080:80 --name my-nginx-container my-nginx

# Проверка
curl http://localhost:8080
