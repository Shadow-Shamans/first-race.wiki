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

### gitflow

- создаем ветку `dev` от `main`
- для работы над задачей создаем ветку `4-react-router` от ветки `dev` делаем таску
- перед отпрвкой в репозиторий делаем `git fetch` затем rebase на`dev` после этого отправляем в remote rep
- в репозитории делаем mr с номером таски #4 копируем пр и в чат кидаем на ревью
- на каждый коммент ревью делаем отдельный коммит, если считаете, что комменты однотипные, можно объединить в один коммит
- тот кто ревьювил резолвит коммент после правок

---

