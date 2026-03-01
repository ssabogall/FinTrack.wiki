# FinTrack Frontend - Style Guide

### Essential Rules

These rules are mandatory and apply across the entire frontend codebase:

1. **Typed Functions**: All methods and functions must define parameter types and return types. No implicit `any`.
2. **Route–View Mapping**: Every route must be associated with a view component. No orphan routes.
3. **Single File Components**: Every view must be defined as a Single File Component (SFC) with `.vue` extension.
4. **Environment Variables**: Every environment variable must be defined in an `.env` file (and `.env.example` for documentation). Use the `VITE_` prefix for variables exposed to the client.

---

### Components

Components are reusable UI building blocks and must not represent full pages.

- **Single Responsibility**: Each component should do one thing well. Split large components into smaller, reusable ones.
- **Props & Emits**: Always define props with types. Use `defineProps<T>()` and `defineEmits<T>()` with TypeScript interfaces.
- **Typed Functions**: All methods and functions must declare parameter types and return types (see Essential Rules).
- **Clear Naming**: Use PascalCase for component files and multi-word names to avoid conflicts with HTML elements (e.g., `UserCard.vue`, `TransactionList.vue`).
- **Template Structure**: Keep templates readable. Extract complex expressions into computed properties or methods.
- **No Raw Logic in Template**: Avoid inline business logic. Use computed properties or methods for transformations.
- **Organize by Feature**: Place shared components in `components/`. Group feature-specific components in subfolders (e.g., `components/transactions/`, `components/goals/`).

```vue
<script setup lang="ts">
interface Props {
  title: string;
  count?: number;
}

const props = withDefaults(defineProps<Props>(), { count: 0 });
defineEmits<{ (e: 'update'): void }>();
</script>

<template>
  <div class="card">
    <h3>{{ props.title }}</h3>
    <span>{{ props.count }}</span>
  </div>
</template>
```

---

### Views (Pages)

Views are route-level components responsible for composing the page layout and orchestrating data. They should remain focused on structure and composition.

- **Single File Components**: Every view must be a `.vue` SFC (see Essential Rules).
- **Route Mapping**: Each route maps to a single view component in `views/`.
- **File Naming**: Use PascalCase with the `View` suffix (e.g., `HomeView.vue`, `TransactionsView.vue`).
- **Layout Composition**: Use `RouterView` in the main layout. Views render inside the layout defined in `App.vue`.
- **Data Fetching**: All data fetching must be handled through services or stores.
- **Meta Titles**: Set `meta.title` in route definitions for page titles. Access via `$route.meta.title`.
- **Global State**: global state must be managed via Pinia stores
- **Business Logic**: views must not contain business logic
- **Organize by Feature**: Place views in folders when grouping by feature (e.g., `views/transactions/List.vue`, `views/goals/Create.vue`).

---

### Stores (Pinia)

Stores manage application state. They should represent a single domain or feature and encapsulate all state logic related to it.

- **Single Responsibility**: Each store manages one domain (e.g., `user`, `transactions`, `categories`).
- **Composition Style**: Prefer the setup/store syntax with `ref`, `computed`, and functions. Return only what needs to be exposed.
- **No Direct Mutations**: Use actions to modify state. Avoid mutating store state from components directly when logic is involved.
- **Always Typed**: Store state must always be typed.
- **Store Naming**: Use camelCase for store IDs (e.g., `useUserStore`, `useTransactionStore`).

```typescript
import { ref, computed } from 'vue';
import { defineStore } from 'pinia';
import type { UserInterface } from '@/interfaces/UserInterface';

export const useUserStore = defineStore('user', () => {
  const users= ref<UserInterface[]>([]);

  return { users };
});
```

---

### Interfaces

Interfaces define the shape of data across the application. They ensure consistency and type safety.

- **Single File per Entity**: One interface per file in `interfaces/`. Name files after the entity (e.g., `UserInterface.ts`, `TransactionInterface.ts`).
- **Interface Naming**: Use PascalCase with the `Interface` suffix for data contracts.
- **Documentation**: Document complex fields or relations. Group primitive attributes separately from relations.
- **Consistency**: Use consistent property naming (camelCase). Align with backend API response structure.
- **Dates**: Use `Date` type for date fields. Parse API strings to `Date` when needed.
- **Relations**: Represent relations as IDs (`userId`, `categoryIds`) or typed arrays. Avoid circular dependencies.

```typescript
export interface UserInterface {
  id: number;
  name: string;
  email: string;
  password: string;
  role: string;
  createdAt: Date;
  updatedAt: Date;

  // relations
  transactionIds: number[] | null;
  goalIds: number[] | null;
}
```

---

### DTOs

- **Input data only**: A DTO describes what the user or system sends to create/update (no `id` or fields generated by backend/store).
- **Derived from interface**: Use `Omit<Interface, 'id' | 'createdAt'>` (or whatever fields the service sets) to keep a single source of truth.
- **Example**: `CreateBookDTO = Omit<BookInterface, 'id'>`, `CreateReviewDTO = Omit<ReviewInterface, 'id' | 'createdAt'>`.

---

### Router

Routes define the navigation structure. Keep them simple, consistent, and aligned with the application structure.

- **Route–View Association**: Every route must point to a view component.
- **Routes**: must never directly reference reusable components
- **Named Routes**: Always use named routes. Reference them via `{ name: 'home' }`.
- **Route Naming**: Use dot notation for nested concepts (e.g., `transaction.index`, `transaction.show`, `transaction.create`).
- **Simple Paths**: Use descriptive, RESTful paths. Avoid verbs in the path—HTTP and route names convey the action.
  - Good: `/transactions`, `/transactions/:id`, `/goals/create`
  - Avoid: `/getTransactions`, `/transactionDetails`
- **Meta Fields**: Use `meta` for title, layout, or auth requirements. Access in components via `$route.meta`.
- **Parameter Naming**: Use meaningful param names (e.g., `:id`, `:transactionId`).
- **Authentication guards**: Authentication guards must be defined in the router, not in views.

```typescript
const routes = [
  { path: '/', name: 'home', component: HomeView, meta: { title: 'Dashboard' } },
  { path: '/transactions', name: 'transaction.list', component: TransactionsView, meta: { title: 'Transactions' } },
  { path: '/transactions/:id', name: 'transaction.show', component: TransactionDetailView, meta: { title: 'Transaction' } },
  { path: '/transactions/create', name: 'transaction.create', component: TransactionCreateView, meta: { title: 'New Transaction', requiresAuth: true } },
];
```

---

### Services

Services encapsulate business logic and access to stores.

- **Classes with static methods**: One service per domain (e.g. `BookService`, `ReviewService`). Do not instantiate; call as `BookService.getBooks()`.
- **Read operations**: Read methods return interface types (e.g. `BookInterface[]`, `ReviewInterface | undefined`) and read from the store via the composable (`useBookStore()`, etc.).
- **Create operations**: Create methods accept a **DTO**, not the full entity. The service assigns `id` and generated fields (e.g. `createdAt`) and pushes to the store.
  - Pattern: `const id = useXStore().items.length + 1;` and `useXStore().items.push({ id, ...dto, createdAt: new Date() });` (when applicable).


---



## Utils (`src/utils/`)

Utils are **reusable logic with no dependency on domain or stores**: formatting, generic validation, etc.

- **Utils as classes**: Utils are implemented as **classes with static methods**. Do not export loose functions. One file per concern (e.g. `formatters.ts` exports the `Formatters` class).
- **No side effects**: Do not mutate global state or call services. Input → predictable output.
- **Usage**: Call from components or services as `Formatters.formatToCOP(price)` or `Formatters.formatDate(date)`.

---

### General Conventions

- **Environment Variables**: Define all env vars in `.env`. Add `.env.example` with placeholder values (no secrets). Use `VITE_` prefix for client-exposed variables.
- **Imports**: Group imports: external packages first, then internal (`@/`). Use path alias `@/` for `src/`.
- **Formatting**: Run `npm run format` (Prettier) and `npm run lint` (ESLint) before committing.
- **TypeScript**: Enable strict mode. Avoid `any`. Use `unknown` when the type is truly unknown.
- **Error Handling**: Handle errors at the appropriate layer. Show user-friendly messages in the UI.
- **Accessibility**: Use semantic HTML. Include `alt` for images, `aria-*` when needed, and ensure keyboard navigation works.
