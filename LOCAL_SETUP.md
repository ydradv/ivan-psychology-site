# Запуск сайта локально

## Первый запуск (один раз)

```bash
# 1. Перейти в папку проекта
cd /Users/mac/NBLM_CLCD/Website_Ivan_Psychology

# 2. Убедиться, что используется правильная версия Ruby (через rbenv)
rbenv local 3.2.7
ruby -v

# 3. Установить Bundler (если ещё не установлен)
gem install bundler

# 4. Установить все зависимости из Gemfile
bundle install
```

## Каждый раз для запуска сайта

```bash
# 1. Перейти в папку проекта
cd /Users/mac/NBLM_CLCD/Website_Ivan_Psychology

# 2. Запустить локальный сервер Jekyll
bundle exec jekyll serve --livereload

# Сайт откроется по адресу: http://localhost:4000
# Чтобы остановить сервер — нажать Ctrl+C
```

## Полезные варианты запуска

```bash
# С автоматической перезагрузкой браузера при изменениях
bundle exec jekyll serve --livereload

# С показом черновиков из папки _drafts/
bundle exec jekyll serve --drafts

# Сборка production-версии (без запуска сервера)
JEKYLL_ENV=production bundle exec jekyll build
```

## Если что-то сломалось

```bash
# Очистить кеш и пересобрать
bundle exec jekyll clean
bundle exec jekyll serve

# Обновить зависимости
bundle update

# Если ошибка про webrick на Ruby 3.0+
bundle add webrick
```
