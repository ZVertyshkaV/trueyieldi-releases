# GitHub Pages для документов True Yieldi

RuStore требует **публичные URL** на политику конфиденциальности и соглашение.
Этот workflow публикует файлы из `docs/` на GitHub Pages.

## Включение

1. Откройте репозиторий `ZVertyshkaV/trueyieldi-releases` (публичный)
2. Settings → Pages
3. Source: **Deploy from a branch**
4. Branch: `main`, папка: `/ (root)`
5. Save

После первого деплоя ссылки будут:

```
https://zvertyshka.github.io/trueyieldi-releases/privacy.html
https://zvertyshka.github.io/trueyieldi-releases/terms.html
```

## Альтернатива: GitHub Gist (без Pages)

1. Откройте https://gist.github.com
2. Вставьте содержимое `docs/privacy.md`
3. Файл назовите `privacy.md`
4. «Create public gist»
5. Нажмите «Raw»
6. Скопируйте URL — это ссылка для RuStore
7. Повторите для `terms.md`