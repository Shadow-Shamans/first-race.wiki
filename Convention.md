### intro

Документ описывает структуру проекта и правила разработки.

### Файловая структура проекта.

```
.
├── app
│   ├── App.less
│   ├── App.test.tsx
│   ├── App.tsx
│   ├── index.ts
│   └── themes
│       ├── dark.ts
│       ├── index.ts
│       └── light.ts
├── assets
│   └── logo.svg
├── components
│   └── Button
│       ├── Button.less
│       ├── Button.test.tsx
│       ├── Button.tsx
│       └── index.ts
├── feature
│   └── Auth
│       ├── authSlice.ts
│       ├── Auth.test.tsx
│       ├── Auth.tsx
│       ├── constants.ts
│       ├── index.ts
│       └── types.ts
├── main.tsx
├── pages
│   ├── ForumPage.tsx
│   ├── HomePage.tsx
│   ├── index.ts
│   ├── LoginPage.tsx
│   ├── PrivateRouteComponent.tsx
│   └── router.ts
├── store
│   ├── index.ts
│   ├── RootReducer.ts
│   └── store.ts
└── vite-env.d.ts
```

### Последовательность выполнения работ.

1. [#1](https://github.com/Shadow-Shamans/first-race/issues/1) инициализация проекта

- установить [ant](https://ant.design/docs/react/getting-started)
- настроить [переключение темы в анте](https://betterprogramming.pub/how-to-toggle-dark-theme-with-ant-design-5-0-eb68552f62b8)
- установить [React Router](https://reactrouter.com/en/main/start/tutorial)
- установить настроить [RTK](https://redux-toolkit.js.org/tutorials/typescript)
- создать [слайс User](https://redux-toolkit.js.org/tutorials/typescript#application-usage) для хранения данных пользователя
- настроить [RTKQuery](https://redux-toolkit.js.org/tutorials/rtk-query)
- установить [ReduxPersist](https://blog.logrocket.com/persist-state-redux-persist-redux-toolkit-react/)
- добавить в white list persist store Auth для хранения позльзовательских настроект между сессиями
- опционально подключить [Linaria](https://github.com/callstack/linaria#installation)

2. [#4](https://github.com/Shadow-Shamans/first-race/issues/4) React Router и React Router DOM

Для каждой страницы нужно создать роут и отдельный драфт компонент.

- Сделать компонент приватного роута.
- Роут который редиректит на 404 при запросе несуществющего
- Главная страница — мини-лендинг с презентацией игры. Сейчас можно сделать сразу вход или авторизацию.
- Страница входа.
- Страница регистрации.
- Страница пользователя — страница с информацией о пользователе, возможностью загрузить и сменить аватар, изменить пароль (используйте [API](https://ya-praktikum.tech/api/v2/swagger/#/)).
- Страница лидерборда — страница с таблицей всех игроков, в которой они отсортированы от наибольшего числа баллов к наименьшему. Сейчас использовать API необязательно, достаточно продумать экран и сверстать его на React.
- Авторизация — регистрация и страница входа (уже с API, берите API из предыдущего модуля).
- Форум — страница, на которой пользователи могут создавать темы, оставлять в этих темах комментарии и отвечать на них. API вам предстоит написать самостоятельно в восьмом спринте.

Эти два этап должны идти первыми, они закладывают фундамент для дальнейшей неблокируюещей работы. На время выполнения этих этапов команда может заниматься, часть заблокированной команды может заниматься теорией. Предоположительное время работ 2 дня. Дальнейшие работы могут быть в произвольном порядке.

### gitflow

- создаем ветку `dev` от `main`
- для работы над задачей создаем ветку `4-react-router` от ветки `dev` делаем таску
- перед отпрвкой в репозиторий делаем `git fetch` затем rebase на`dev` после этого отправляем в remote rep
- в репозитории делаем mr с номером таски #4 копируем пр и в чат кидаем на ревью
- на каждый коммент ревью делаем отдельный коммит, если считаете, что комменты однотипные, можно объединить в один коммит
- тот кто ревьювил резолвит коммент после правок

---

