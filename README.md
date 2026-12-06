# Теперь понятно — статический сайт

Готово для GitHub Pages. В корне должны лежать:

```
index.html
history/index.html
chemistry/index.html
mendeleev/index.html
.nojekyll
```

Все ссылки относительные, поэтому сайт работает и в корне домена, и в
подпапке `/имя-репозитория/`.

## Публикация

1. Создайте публичный репозиторий.
2. Загрузите содержимое этой папки в корень.
3. **Settings → Pages → Deploy from a branch → main / (root)**.
4. Адрес: `https://USERNAME.github.io/REPO/`.

Главная — `index.html`, история — `history/`, химия — `chemistry/`,
таблица Менделеева — `mendeleev/`.

## Tilda

В Tilda-странице блок T123 должен содержать iframe на корень GitHub Pages:

```html
<iframe src="https://USERNAME.github.io/REPO/"
        style="width:100%;height:90vh;min-height:680px;border:0"
        title="Теперь понятно — 8 класс"></iframe>
```

Или можно оставить текущий iframe и перенаправить его на GitHub.
