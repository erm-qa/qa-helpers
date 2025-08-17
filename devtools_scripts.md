# DevTools
Коллекция полезных JavaScript-скриптов, которая может пригодиться при тестировании приложений и сбора данных.

+ [Проверка структуры DOM](#визуализация-структуры-dom)
+ [Валидация ссылок](#валидация-ссылок)
+ [Проверка адаптивности](#проверка-адаптивности)
+ [Проверка наличия обязательных элементов](#проверка-наличия-обязательных-элементов)
+ [Проверка валидности всех форм](#проверка-валидности-всех-форм)
+ [Измерение времени загрузки ресурсов](#измерение-времени-загрузки-ресурсов)
+ [Поиск медленных запросов](#поиск-медленных-запросов)
+ [Проверка контрастности текста](#проверка-контрастности-текста)
+ [Проверка атрибутов доступности](#проверка-атрибутов-доступности)
+ [Проверка защитных заголовков](#проверка-защитных-заголовков)
+ [Проверка обработки ошибок](#проверка-обработки-ошибок)
+ [Выделение всех кликабельных элементов](#выделение-всех-кликабельных-элементов)
+ [Проверка макета на перекрытие элементов](#проверка-макета-на-перекрытие-элементов)
+ [Снимок состояния localStorage и sessionStorage](#снимок-состояния-localstorage-и-sessionstorage)
+ [Мониторинг событий](#мониторинг-событий)
+ [Парсинг таблицы с возможностью указания колонок](#парсинг-таблицы-с-возможностью-указания-колонок)
+ [Отправка запросов](#отправка-запросов)


## Визуализация структуры DOM
```javascript
function visualizeDOM(element = document.documentElement, depth = 0) {
  const indent = '  '.repeat(depth);
  console.log(`${indent}<${element.tagName.toLowerCase()}>`);
  
  Array.from(element.children).forEach(child => {
    visualizeDOM(child, depth + 1);
  });
}

visualizeDOM();
```

[Оглавление](#devtools)

## Валидация ссылок
```javascript
function validateLinks() {
  const links = document.querySelectorAll('a');
  let brokenLinks = 0;
  
  links.forEach(link => {
    if (!link.href || link.href === '#' || link.href.includes('javascript:')) {
      console.warn('Potentially broken link:', link);
      brokenLinks++;
    }
  });
  
  console.log(`Checked ${links.length} links. Found ${brokenLinks} issues.`);
}

validateLinks();
```

[Оглавление](#devtools)

## Проверка адаптивности
```javascript
function checkResponsive() {
  const viewportWidth = window.innerWidth;
  const elements = document.querySelectorAll('[class*="col-"]');
  let issues = 0;
  
  elements.forEach(el => {
    const computedWidth = window.getComputedStyle(el).width;
    if (parseInt(computedWidth) > viewportWidth) {
      console.warn('Element wider than viewport:', el);
      issues++;
    }
  });
  
  console.log(`Responsive check: ${issues} issues found`);
}

window.addEventListener('resize', checkResponsive);
checkResponsive();
```
[Оглавление](#devtools)

## Проверка наличия обязательных элементов
```javascript
function testRequiredElements() {
  const requiredSelectors = [
    'header', 'main', 'footer', 
    'input[type="text"]', 'a[href]', 
    'img:not([alt=""])', 'button'
  ];
  
  const missingElements = [];
  
  requiredSelectors.forEach(selector => {
    if (!document.querySelector(selector)) {
      missingElements.push(selector);
    }
  });
  
  if (missingElements.length) {
    console.error('Отсутствуют обязательные элементы:', missingElements);
  } else {
    console.log('Все обязательные элементы присутствуют');
  }
  
  return missingElements;
}

testRequiredElements();
```
[Оглавление](#devtools)

## Проверка валидности всех форм
```javascript
function testFormsValidity() {
  const forms = document.querySelectorAll('form');
  let allValid = true;
  
  forms.forEach(form => {
    if (!form.checkValidity()) {
      console.error('Форма не валидна:', form);
      allValid = false;
    }
  });
  
  if (allValid) {
    console.log('Все формы валидны');
  }
  
  return allValid;
}

testFormsValidity();
```
[Оглавление](#devtools)

## Измерение времени загрузки ресурсов
```javascript
function measureResourceLoadTimes() {
  const resources = window.performance.getEntriesByType('resource');
  
  console.table(
    resources.map(resource => ({
      'URL': resource.name,
      'Тип': resource.initiatorType,
      'Время загрузки (ms)': Math.round(resource.duration),
      'Размер (KB)': Math.round(resource.transferSize / 1024)
    }))
  );
}

measureResourceLoadTimes();
```
[Оглавление](#devtools)

## Поиск медленных запросов
```javascript
function findSlowRequests(threshold = 500) {
  const resources = window.performance.getEntriesByType('resource');
  const slowRequests = resources.filter(r => r.duration > threshold);
  
  if (slowRequests.length) {
    console.warn(`Найдены медленные запросы (>${threshold}ms):`, slowRequests);
  } else {
    console.log(`Медленные запросы (>${threshold}ms) не обнаружены`);
  }
  
  return slowRequests;
}

findSlowRequests();
```
[Оглавление](#devtools)

## Проверка контрастности текста
```javascript
function checkTextContrast() {
  const elements = document.querySelectorAll('*:not(script):not(style)');
  const lowContrastElements = [];
  
  elements.forEach(el => {
    const style = window.getComputedStyle(el);
    const bgColor = style.backgroundColor;
    const textColor = style.color;
    
    if (textColor && bgColor && textColor !== 'rgba(0, 0, 0, 0)') {
      // Упрощенная проверка контраста (реализуйте более точный алгоритм)
      const bgLum = parseInt(bgColor.replace(/[^\d,]/g, '').split(',').reduce((a, b) => a + parseInt(b), 0));
      const textLum = parseInt(textColor.replace(/[^\d,]/g, '').split(',').reduce((a, b) => a + parseInt(b), 0));
      const contrast = Math.abs(bgLum - textLum);
      
      if (contrast < 300) { // Примерный порог
        lowContrastElements.push({
          element: el,
          contrast: contrast,
          text: el.textContent.trim().slice(0, 30) + '...'
        });
      }
    }
  });
  
  if (lowContrastElements.length) {
    console.warn('Элементы с низкой контрастностью:', lowContrastElements);
  } else {
    console.log('Проблемы с контрастностью не обнаружены');
  }
  
  return lowContrastElements;
}

checkTextContrast();
```
[Оглавление](#devtools)

## Проверка атрибутов доступности
```javascript
function checkAccessibilityAttributes() {
  const elements = document.querySelectorAll('[aria-*], [role]');
  const issues = [];
  
  elements.forEach(el => {
    const ariaAttributes = Array.from(el.attributes)
      .filter(attr => attr.name.startsWith('aria-'));
    
    // Проверка aria-label без соответствующего role
    if (el.hasAttribute('aria-label') && !el.hasAttribute('role')) {
      issues.push({
        element: el,
        issue: 'aria-label без role'
      });
    }
    
    // Проверка aria-* атрибутов без соответствующего role
    ariaAttributes.forEach(attr => {
      if (!el.hasAttribute('role') && !['aria-hidden', 'aria-label'].includes(attr.name)) {
        issues.push({
          element: el,
          issue: `${attr.name} без role`
        });
      }
    });
  });
  
  if (issues.length) {
    console.warn('Проблемы с атрибутами доступности:', issues);
  } else {
    console.log('Проблемы с атрибутами доступности не обнаружены');
  }
  
  return issues;
}

checkAccessibilityAttributes();
```
[Оглавление](#devtools)

## Проверка защитных заголовков
```javascript
async function checkSecurityHeaders() {
  try {
    const response = await fetch(window.location.href, { method: 'HEAD' });
    const headers = {};
    
    // Собираем все заголовки
    response.headers.forEach((value, name) => {
      headers[name.toLowerCase()] = value;
    });
    
    const requiredHeaders = {
      'x-content-type-options': 'nosniff',
      'x-frame-options': ['DENY', 'SAMEORIGIN'],
      'content-security-policy': null,
      'strict-transport-security': null
    };
    
    const missingHeaders = [];
    
    Object.entries(requiredHeaders).forEach(([header, expectedValue]) => {
      if (!headers[header]) {
        missingHeaders.push(`${header} отсутствует`);
      } else if (expectedValue && !expectedValue.includes(headers[header])) {
        missingHeaders.push(`${header} имеет неожиданное значение: ${headers[header]}`);
      }
    });
    
    if (missingHeaders.length) {
      console.warn('Проблемы с защитными заголовками:', missingHeaders);
    } else {
      console.log('Все ключевые защитные заголовки присутствуют');
    }
    
    return { headers, issues: missingHeaders };
  } catch (error) {
    console.error('Ошибка при проверке заголовков:', error);
    return { error: error.message };
  }
}

checkSecurityHeaders();
```
[Оглавление](#devtools)

## Проверка обработки ошибок
```javascript
function testErrorHandling() {
  // Тест 404 ошибки
  fetch('/non-existent-url-' + Math.random())
    .then(response => {
      if (response.status === 404) {
        console.log('Обработка 404 ошибки работает корректно');
      } else {
        console.warn('Неожиданный статус для несуществующего URL:', response.status);
      }
    })
    .catch(error => {
      console.error('Ошибка при тестировании 404:', error);
    });
  
  // Тест JavaScript ошибок
  window.onerror = function(message, source, lineno, colno, error) {
    console.log('Перехвачена ошибка JavaScript:', { message, source, lineno, colno, error });
    return true; // Предотвращаем вывод ошибки в консоль
  };
  
  // Генерируем тестовую ошибку
  setTimeout(() => {
    try {
      nonExistentFunction();
    } catch (e) {
      console.log('Перехвачена ошибка в try-catch:', e);
    }
  }, 100);
}

testErrorHandling();
```
[Оглавление](#devtools)

## Выделение всех кликабельных элементов
```javascript
function highlightClickableElements() {
  const styles = `
    .clickable-highlight {
      outline: 2px dashed red !important;
      background-color: rgba(255, 0, 0, 0.1) !important;
    }
  `;
  
  const styleElement = document.createElement('style');
  styleElement.innerHTML = styles;
  document.head.appendChild(styleElement);
  
  const clickableSelectors = [
    'a', 'button', '[role="button"]', '[onclick]', 
    'input[type="submit"]', 'input[type="button"]',
    'label[for]', '[tabindex]:not([tabindex="-1"])'
  ];
  
  const clickableElements = document.querySelectorAll(clickableSelectors.join(','));
  
  clickableElements.forEach(el => {
    el.classList.add('clickable-highlight');
  });
  
  console.log(`Выделено ${clickableElements.length} кликабельных элементов`);
  
  // Возвращаем функцию для очистки
  return function() {
    clickableElements.forEach(el => {
      el.classList.remove('clickable-highlight');
    });
    styleElement.remove();
  };
}

const clearHighlights = highlightClickableElements();
// clearHighlights(); // Вызовите чтобы убрать выделение
```
[Оглавление](#devtools)

## Проверка макета на перекрытие элементов
```javascript
function checkElementOverlaps() {
  const allElements = document.querySelectorAll('*:not(html):not(body):not(head):not(script)');
  const overlaps = [];
  
  allElements.forEach(el1 => {
    if (!el1.getBoundingClientRect) return;
    
    const rect1 = el1.getBoundingClientRect();
    if (rect1.width === 0 || rect1.height === 0) return;
    
    allElements.forEach(el2 => {
      if (el1 === el2 || !el2.getBoundingClientRect) return;
      
      const rect2 = el2.getBoundingClientRect();
      if (rect2.width === 0 || rect2.height === 0) return;
      
      const overlap = !(
        rect1.right < rect2.left || 
        rect1.left > rect2.right || 
        rect1.bottom < rect2.top || 
        rect1.top > rect2.bottom
      );
      
      if (overlap) {
        overlaps.push({
          element1: el1,
          element2: el2,
          rect1: rect1,
          rect2: rect2
        });
      }
    });
  });
  
  if (overlaps.length) {
    console.warn('Найдены перекрывающиеся элементы:', overlaps);
  } else {
    console.log('Перекрывающиеся элементы не обнаружены');
  }
  
  return overlaps;
}

checkElementOverlaps();
```
[Оглавление](#devtools)

## Снимок состояния localStorage и sessionStorage
```javascript
function captureStorageState() {
  const state = {
    localStorage: { ...localStorage },
    sessionStorage: { ...sessionStorage },
    cookies: document.cookie
  };
  
  console.log('Текущее состояние хранилищ:', state);
  return state;
}

captureStorageState();
```
[Оглавление](#devtools)

## Мониторинг событий
```javascript
function monitorEvents(eventTypes = ['click', 'submit', 'change', 'keydown', 'mousemove']) {
  eventTypes.forEach(type => {
    document.addEventListener(type, function(e) {
      console.log(`Событие ${type} на:`, e.target);
    }, true); // Используем capture phase чтобы поймать все события
  });
  
  console.log(`Мониторинг событий: ${eventTypes.join(', ')}`);
  
  // Возвращаем функцию для остановки мониторинга
  return function() {
    eventTypes.forEach(type => {
      document.removeEventListener(type, arguments.callee, true);
    });
    console.log('Мониторинг событий остановлен');
  };
}

const stopMonitoring = monitorEvents();
// stopMonitoring(); // Вызовите чтобы остановить мониторинг
```
[Оглавление](#devtools)

## Парсинг таблицы с возможностью указания колонок
```javascript
(function() {
    function parseTable(desiredColumns = null) {
        // Указать селектор таблицы 
        const tables = document.querySelectorAll('table');
        
        for (const table of tables) {
            const headers = [];
            const headerRows = table.querySelectorAll('thead tr, th');
            
            if (headerRows.length > 0) {
                for (const row of headerRows) {
                    const ths = row.tagName === 'TR' ? row.querySelectorAll('th') : [row];
                    for (const th of ths) {
                        headers.push(th.textContent.trim());
                    }
                }
                
                if (headers.length > 0) {
                    const result = [];
                    const rows = table.querySelectorAll('tbody tr, tr:not(thead tr)');
                    
                    const columnsToExtract = desiredColumns 
                        ? headers.filter(h => desiredColumns.includes(h))
                        : headers;
                    
                    const columnIndexes = [];
                    for (const col of columnsToExtract) {
                        const index = headers.indexOf(col);
                        if (index !== -1) columnIndexes.push(index);
                    }
                    
                    for (const row of rows) {
                        const cells = row.querySelectorAll('td, th');
                        if (cells.length >= headers.length) {
                            const rowData = {};
                            columnIndexes.forEach((colIndex, i) => {
                                rowData[columnsToExtract[i]] = cells[colIndex].textContent.trim();
                            });
                            result.push(rowData);
                        }
                    }
                    
                    return result;
                }
            }
        }
        
        return null;
    }
    
    // Пример вызова (укажите нужные заголовки или null для всех колонок)
    const desiredColumns = null; // Например: ['Название', 'Цена', 'Количество']
    const tableData = parseTable(desiredColumns);
    
    if (tableData) {
        console.table(tableData);
    } else {
        console.log('Таблица с заголовками не найдена');
    }
})();

```
[Оглавление](#devtools)

## Отправка запросов
GET запрос (простой вариант)
```javascript
fetch('https://example.com/api/data?param1=value1&param2=value2')
  .then(response => response.json())
  .then(data => console.log(data))
  .catch(error => console.error('Error:', error));
```

GET запрос (с настройками)
```javascript
fetch('https://example.com/api/data', {
  method: 'GET',
  headers: {
    'Content-Type': 'application/json',
    'Authorization': 'Bearer your_token_here'
  }
})
  .then(response => response.json())
  .then(data => console.log(data))
  .catch(error => console.error('Error:', error));
```

POST запрос (простой)
```javascript
fetch('https://example.com/api/data', {
  method: 'POST',
  headers: {
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    key1: 'value1',
    key2: 'value2'
  })
})
  .then(response => response.json())
  .then(data => console.log(data))
  .catch(error => console.error('Error:', error));
```

POST запрос (с авторизацией)
```javascript
fetch('https://example.com/api/data', {
  method: 'POST',
  headers: {
    'Content-Type': 'application/json',
    'Authorization': 'Bearer your_token_here'
  },
  body: JSON.stringify({
    username: 'user@example.com',
    password: 'yourpassword'
  })
})
  .then(response => response.json())
  .then(data => console.log(data))
  .catch(error => console.error('Error:', error));
```
[Оглавление](#devtools)