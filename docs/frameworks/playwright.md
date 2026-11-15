# Playwright

## Определение

Playwright — это open-source фреймворк для автоматизации веб-браузеров и end-to-end тестирования, разработанный Microsoft. Он позволяет управлять браузерами Chromium, Firefox и WebKit через единый API на языках JavaScript/TypeScript, Python, Java и .NET. Playwright предоставляет возможности для эмуляции действий пользователя, работы с сетевыми запросами, создания скриншотов, генерации PDF и параллельного запуска тестов.

## Зачем нужно

Playwright решает задачи автоматизации тестирования веб-приложений и взаимодействия со страницами. Основные причины использования:

- **Кроссбраузерность**: один и тот же сценарий работает в Chromium, Firefox и WebKit.
- **Надёжность**: автоматическое ожидание элементов (auto-waiting), устойчивые селекторы, изоляция контекстов браузера.
- **Скорость**: параллельное выполнение тестов, headless-режим, эффективная работа с сетью.
- **Богатый инструментарий**: перехват запросов, моки, эмуляция устройств и геолокации, трассировка (trace viewer), запись видео.
- **Единый API для разных языков**: можно писать тесты на JS/TS, Python, Java, C#.

Playwright применяют для регрессионного тестирования, проверки пользовательских сценариев, мониторинга доступности функционала и автоматизации рутинных действий в браузере.

## Пример

Ниже приведён простой пример на JavaScript/TypeScript, который открывает страницу, проверяет заголовок и делает скриншот.

```javascript
const { chromium } = require('playwright');

(async () => {
  // Запуск браузера (в headless-режиме по умолчанию)
  const browser = await chromium.launch();
  const page = await browser.newPage();

  // Переход на сайт
  await page.goto('https://example.com');

  // Проверка заголовка страницы
  const title = await page.title();
  console.log(`Заголовок страницы: ${title}`);

  // Поиск элемента и клик по ссылке
  await page.click('text=More information...');

  // Ожидание навигации и получение URL
  await page.waitForLoadState('networkidle');
  console.log(`Текущий URL: ${page.url()}`);

  // Скриншот страницы
  await page.screenshot({ path: 'example.png' });

  await browser.close();
})();
```

Пример теста с использованием встроенного test-runner Playwright (`@playwright/test`):

```typescript
import { test, expect } from '@playwright/test';

test('проверка главной страницы', async ({ page }) => {
  await page.goto('https://example.com');
  await expect(page).toHaveTitle(/Example Domain/);
  await expect(page.locator('h1')).toHaveText('Example Domain');
});
```

Такой тест можно запустить командой `npx playwright test`, а отчёт и трассировку — посмотреть через `npx playwright show-report`.

## Проекты
- [ai_catalog_demo](https://github.com/andand44/ai_catalog_demo)
- [ai_multi_agent](https://github.com/andand44/ai_multi_agent)
