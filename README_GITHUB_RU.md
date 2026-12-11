# GitHub Content для Premazing Launcher

1. Создай публичный GitHub repository, например `premazing-content`.
2. Скопируй содержимое папки `github-content` в корень репозитория.
3. Включи GitHub Pages: Settings -> Pages -> Deploy from a branch -> main / root.
4. После публикации JSON будет доступен по адресу:
   https://USERNAME.github.io/premazing-content/content/news.json
5. В `src/Premazing.App/MainWindow.xaml.cs` замени `USERNAME` и `REPOSITORY` в `ContentUrl`.
6. На компьютере администратора установи Git, клонируй репозиторий в `D:\PremazingContent`.
7. Запусти Premazing.Admin, укажи этот путь, редактируй новость и нажми «Опубликовать в GitHub».

GitHub Pages обновляет статический контент не мгновенно; обычно требуется немного времени.
Не помещай в публичный репозиторий пароли, токены, ключи подписи или приватные данные.