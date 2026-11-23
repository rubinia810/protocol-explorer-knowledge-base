# Публикация на GitHub

Локальная копия уже инициализирована как Git-репозиторий с веткой `main`. Чтобы опубликовать её в своём GitHub-аккаунте:

1. Создайте на GitHub новый пустой репозиторий `protocol-explorer-knowledge-base` (без README и .gitignore).
2. В каталоге проекта выполните:

   ```bash
   git remote add origin https://github.com/USERNAME/protocol-explorer-knowledge-base.git
   git push -u origin main
   ```

3. Замените `USERNAME` на свой GitHub username. Если используете SSH, укажите SSH URL вместо HTTPS.

Публикуйте репозиторий публичным, если проверяющему нужна доступная без авторизации ссылка; в противном случае используйте private и отдельно предоставьте доступ проверяющему.
