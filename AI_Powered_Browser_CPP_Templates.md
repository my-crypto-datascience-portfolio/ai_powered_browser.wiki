## Шаблоны С++ для ML структур в AI-браузере

***

### **`DataWallet`** 

- **Singleton** для хранения состояния страницы, открытой в браузере (**TAB**).

**Реализация** - в виде отдельного компонента архитектуры Chromium.

Для каждой страницы существует свой **singleton**. 

**Code**: []

**Подробное описание шаблона**: [[**DataWallet в Trial-Browser**](https://github.com/my-crypto-datascience-portfolio/ai_powered_browser/wiki/DataWallet)]

***
### **`Контейнер для КЭШ`**

Оптимизация стандартного **stl-контейнера** для кэширования и поиска.

**Подробное описание шаблона**: [[**Концепция кэширования в Trial-Browser**](https://github.com/my-crypto-datascience-portfolio/ai_powered_browser/wiki/CPP_Templates_Cache)]

***
### **`Proxy`**

**`Локальное API браузера`** работает как **Proxy компонент** между удаленным сервером [**uServer**] и непосредственно ядром браузера (прямой доступ к страницам - к **Blink компоненту**).

***
