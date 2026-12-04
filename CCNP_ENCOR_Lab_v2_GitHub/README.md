# CCNP ENCOR Lab v2.0 — Forwarding & Spanning Tree

210 авторских вопросов: 100 по главе 1 (без изменения) + 110 по главам 2–4. Русский интерфейс; оригинальные термины Cisco сохранены. 21 тема, тренировка, экзамен, повторение ошибок, прогресс, экспорт/импорт JSON. Вопросы не являются официальным экзаменационным банком Cisco.

## Обновление существующего сайта
1. Перед обновлением экспортируйте JSON на старой версии (Главная → Источники и данные → Экспорт JSON).
2. Распакуйте архив. Замените все файлы в корне **того же** GitHub Pages репозитория (включая index.html, sw.js, manifest.webmanifest). Commit changes.
3. После завершения Pages deployment откройте прежний URL при наличии сети. Обновите страницу; при необходимости закройте и повторно откройте PWA.
4. Убедитесь, что на главной 210 вопросов. Старые ID 1–100, варианты ответов и ключ localStorage `ccnp-forwarding-v1` сохранены. На прежнем URL в том же браузере/контейнере PWA статистика и сессия должны сохраниться. Если нет — импортируйте резервный JSON.

## Первая публикация
Создайте публичный репозиторий, загрузите файлы из архива в корень. Settings → Pages → Deploy from a branch → main / (root) → Save. Откройте https://USERNAME.github.io/REPOSITORY/ после публикации. На iPhone в Safari: Поделиться → На экран «Домой». Откройте приложение онлайн; дождитесь сообщения о готовности офлайн-кэша. Физический iPhone не тестировался. Сервер не нужен. Прогресс хранится локально, автоматической синхронизации нет.

## Источники
- CCNP and CCIE Enterprise Core ENCOR 350-401 Official Cert Guide (Cisco Press, 2020, ISBN 978-1-58714-523-0). Глава 1, стр. 2–33; главы 2–4, стр. 34–91. Ссылки на печатные страницы указаны у вопросов.
- Network Education: https://networkeducation.ru/video/course/cisco-switch-2-1/ (уроки 4–6 и 12–16; использованы доступные текстовые материалы уроков, не покадровый просмотр).
- https://networkeducation.ru/video/view/cisco-route-2-1/cef/
- Cisco Support: https://www.cisco.com/c/en/us/support/docs/lan-switching/spanning-tree-protocol/10588-74.html — уточнение Root Guard (root-inconsistent, не err-disabled, в отличие от формулировки на стр. 66).
- Cisco Support: https://www.cisco.com/c/en/us/support/docs/lan-switching/spanning-tree-protocol-stp-8021d/218321-configure-stp-with-loop-guard-and-bpdu-s.html

## Структура
`index.html` — приложение и встроенный банк; `questions.json` — отдельная копия банка для просмотра/редактирования (для изменения приложения требуется также обновить встроенный BANK). `sw.js` — офлайн-кэш; `manifest.webmanifest`, PNG — PWA; `.nojekyll` — GitHub Pages. Старые команды IOS и аппаратные ограничения могут зависеть от модели и версии ПО.
