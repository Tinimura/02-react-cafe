# 02-react-cafe — Sip Happens Café

Домашнє завдання №2. Застосунок для голосування за сервіс кав'ярні, створений з React, TypeScript та Vite.

## Функціональність

- Кнопки **Good**, **Neutral**, **Bad** збільшують відповідний лічильник.
- **Total** показує загальну кількість голосів, **Positive** — відсоток позитивних відгуків (з округленням до цілого).
- Без відгуків показується **No feedback yet** і кнопка Reset прихована.
- Після першого голосу з'являються статистика і кнопка **Reset**, що скидає всі лічильники.

## Запуск локально

Потрібен Node.js, сумісний із вибраною версією Vite (для Vite 8: Node.js 20.19+ або 22.12+).

```bash
npm install
npm run dev
```

Відкрийте URL, який виведе Vite (зазвичай `http://localhost:5173`).

## Перевірка

```bash
npm run lint
npm run build
npm run format:check
```

## Публікація

1. Створіть на GitHub публічний репозиторій з назвою **02-react-cafe**.
2. Завантажте файли цього проєкту в **корінь** репозиторію, не додаючи `node_modules` чи `dist`.
3. У Vercel натисніть **Add New → Project**, імпортуйте GitHub-репозиторій, оберіть Vite або залиште автоматично визначені налаштування.
4. Переконайтесь, що Vercel успішно завершив збірку. Для здачі вкажіть **дві адреси**: репозиторію GitHub і робочої сторінки Vercel.

**Примітка:** Після пушу зачекайте не менше 5 хвилин перед відправкою на перевірку, якщо цього вимагає ваш курс.

## Структура

```text
src/
  components/
    App/              App.tsx, App.module.css
    CafeInfo/         CafeInfo.tsx, CafeInfo.module.css
    VoteOptions/      VoteOptions.tsx, VoteOptions.module.css
    VoteStats/        VoteStats.tsx, VoteStats.module.css
    Notification/     Notification.tsx, Notification.module.css
  types/
    votes.ts
  index.css
  main.tsx
```

Стилі `.module.css` скопійовано з [GoIT react-cafe-styles](https://github.com/goitacademy/react-cafe-styles). Усі компоненти експортуються через `export default`.
