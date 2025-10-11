### Запуск своих контейнеров через docker-compose
1. Запуск контейнера \
`docker-compose -f docker-compose.volume.yml up -d`
2. Обращение к серверу (выводится содержимое index.html) \
`curl localhost`
3. Заходим в контейнер \
`docker exec -it hw4-test-1 sh`
4. Вывод содержимого файла (команда date) \
`cat /data/test.txt`

![Alt Text](hw4_demo.gif)
