# FinTrack Frontend - Style Guide

### Essential Rules

These rules are mandatory and apply across the entire frontend codebase:

1. **Typed Functions**: All methods and functions must define parameter types and return types. No implicit `any`.
2. **Route–View Mapping**: Every route must be associated with a view component. No orphan routes.
3. **Single File Components**: Every view must be defined as a Single File Component (SFC) with `.vue` extension.
4. **Environment Variables**: Every environment variable must be defined in an `.env` file (and `.env.example` for documentation). Use the `VITE_` prefix for variables exposed to the client.

---

### Components

Components should stay clean, simple, and focused on presentation. Business logic belongs in composables, stores, or services.

- **Single Responsibility**: Each component should do one thing well. Split large components into smaller, reusable ones.
- **Composition API**: Use `<script setup lang="ts">` for all components. Prefer Composition API over Options API.
- **Props & Emits**: Always define props with types. Use `defineProps<T>()` and `defineEmits<T>()` with TypeScript interfaces.
- **Typed Functions**: All methods and functions must declare parameter types and return types (see Essential Rules).
- **Clear Naming**: Use PascalCase for component files and multi-word names to avoid conflicts with HTML elements (e.g., `UserCard.vue`, `TransactionList.vue`).
- **Thin Components**: Delegate data fetching, complex logic, and side effects to composables or stores.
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
- **Data Fetching**: Fetch data in `onMounted` or use composables. Avoid blocking the initial render when possible.
- **Meta Titles**: Set `meta.title` in route definitions for page titles. Access via `$route.meta.title`.
- **Organize by Feature**: Place views in folders when grouping by feature (e.g., `views/transactions/List.vue`, `views/goals/Create.vue`).

---

### Stores (Pinia)

Stores manage application state. They should represent a single domain or feature and encapsulate all state logic related to it.

- **Single Responsibility**: Each store manages one domain (e.g., `user`, `transactions`, `categories`).
- **Composition Style**: Prefer the setup/store syntax with `ref`, `computed`, and functions. Return only what needs to be exposed.
- **Type Safety**: Type state, getters, and actions. Use interfaces from `interfaces/` for store data.
- **No Direct Mutations**: Use actions to modify state. Avoid mutating store state from components directly when logic is involved.
- **Getters for Derived State**: Use `computed` for derived values. Keep the store reactive and predictable.
- **Async in Actions**: Handle API calls and async logic inside store actions. Return promises for components that need to react to completion.
- **Store Naming**: Use camelCase for store IDs (e.g., `useUserStore`, `useTransactionStore`).

```typescript
import { ref, computed } from 'vue';
import { defineStore } from 'pinia';
import type { UserInterface } from '@/interfaces/UserInterface';

export const useUserStore = defineStore('user', () => {
  const user = ref<UserInterface | null>(null);

  const isAuthenticated = computed(() => user.value !== null);

  function setUser(newUser: UserInterface) {
    user.value = newUser;
  }

  function clearUser() {
    user.value = null;
  }

  return { user, isAuthenticated, setUser, clearUser };
});
```

---

### Interfaces & Types

Interfaces define the shape of data across the application. They ensure consistency and type safety.

- **Single File per Entity**: One interface per file in `interfaces/`. Name files after the entity (e.g., `UserInterface.ts`, `TransactionInterface.ts`).
- **Interface Naming**: Use PascalCase with the `Interface` suffix for data contracts.
- **Documentation**: Document complex fields or relations. Group primitive attributes separately from relations.
- **Consistency**: Use consistent property naming (camelCase). Align with backend API response structure.
- **Optional vs Required**: Mark optional fields with `?`. Use `| null` when the value can be explicitly null.
- **Dates**: Use `Date` type for date fields. Parse API strings to `Date` when needed.
- **Relations**: Represent relations as IDs (`userId`, `categoryIds`) or typed arrays. Avoid circular dependencies.

```typescript
/**
 * User entity from the API.
 * - id, name, email, password, role: core attributes
 * - transactionIds, goalIds: related entity IDs (null when not loaded)
 */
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

### Composables

Composables encapsulate reusable logic. Use them for data fetching, form handling, and shared behavior.

- **Single Responsibility**: Each composable handles one concern (e.g., `useAuth`, `useTransactions`).
- **Naming**: Use camelCase with the `use` prefix (e.g., `useFetchTransactions`, `useFormValidation`).
- **Return Type**: Always return a typed object. Document the return shape when non-obvious.
- **Reactivity**: Use `ref` and `computed` for reactive state. Return reactive references, not raw values.
- **Cleanup**: Use `onUnmounted` for subscriptions, intervals, or event listeners.
- **Location**: Place composables in `composables/` at the project root.

```typescript
// composables/useAuth.ts
import { ref, computed } from 'vue';
import { useUserStore } from '@/stores/user';

export function useAuth() {
  const userStore = useUserStore();
  const isLoading = ref(false);

  const isLoggedIn = computed(() => userStore.isAuthenticated);

  async function login(email: string, password: string) {
    isLoading.value = true;
    try {
      // API call logic
    } finally {
      isLoading.value = false;
    }
  }

  return { isLoggedIn, isLoading, login };
}
```

---

### Router

Routes define the navigation structure. Keep them simple, consistent, and aligned with the application structure.

- **Route–View Association**: Every route must point to a view component (see Essential Rules).
- **Named Routes**: Always use named routes. Reference them via `{ name: 'home' }` or `router.push({ name: 'transaction.show', params: { id } })`.
- **Route Naming**: Use dot notation for nested concepts (e.g., `transaction.list`, `transaction.show`, `transaction.create`).
- **Simple Paths**: Use descriptive, RESTful paths. Avoid verbs in the path—HTTP and route names convey the action.
  - Good: `/transactions`, `/transactions/:id`, `/goals/create`
  - Avoid: `/getTransactions`, `/transactionDetails`
- **Meta Fields**: Use `meta` for title, layout, or auth requirements. Access in components via `$route.meta`.
- **Lazy Loading**: Use dynamic imports for route components to enable code splitting: `component: () => import('@/views/TransactionsView.vue')`.
- **Parameter Naming**: Use meaningful param names (e.g., `:id`, `:transactionId`).

```typescript
const routes = [
  { path: '/', name: 'home', component: HomeView, meta: { title: 'Dashboard' } },
  { path: '/transactions', name: 'transaction.list', component: TransactionsView, meta: { title: 'Transactions' } },
  { path: '/transactions/:id', name: 'transaction.show', component: TransactionDetailView, meta: { title: 'Transaction' } },
  { path: '/transactions/create', name: 'transaction.create', component: TransactionCreateView, meta: { title: 'New Transaction' } },
];
```

---

### Services

Services handle API communication and external integrations. Keep them separate from components and stores.

- **Single Responsibility**: Each service focuses on one API domain (e.g., `authService`, `transactionService`).
- **Location**: Place services in `services/` (e.g., `services/api/transactionService.ts`).
- **Return Types**: Always return typed responses. Use interfaces for request/response shapes.
- **Error Handling**: Throw or return typed errors. Let callers (stores, composables) handle user-facing messages.
- **No Vue Imports**: Services should not import Vue or Pinia. They are plain TypeScript modules.
- **Base URL**: Use environment variables from `.env` for API base URL (see Essential Rules).

```typescript
// services/api/transactionService.ts
import type { TransactionInterface } from '@/interfaces/TransactionInterface';

const BASE_URL = import.meta.env.VITE_API_URL ?? '/api';

export async function fetchTransactions(): Promise<TransactionInterface[]> {
  const response = await fetch(`${BASE_URL}/transactions`);
  if (!response.ok) throw new Error('Failed to fetch transactions');
  return response.json();
}

export async function fetchTransactionById(id: number): Promise<TransactionInterface> {
  const response = await fetch(`${BASE_URL}/transactions/${id}`);
  if (!response.ok) throw new Error('Transaction not found');
  return response.json();
}
```

---

### Styling

- **Tailwind CSS**: Use Tailwind utility classes for styling. Avoid custom CSS unless necessary.
- **Design Tokens**: Use project colors and spacing from Tailwind config. Prefer semantic tokens (e.g., `text-[#0B2C3D]` for primary text).
- **Scoped Styles**: Use `<style scoped>` when component-specific CSS is needed. Prefer Tailwind in the template.
- **No Inline Styles**: Avoid `style` attributes unless for dynamic values (e.g., `:style="{ color: item.color }"`).
- **Responsive**: Use Tailwind breakpoints (`sm:`, `md:`, `lg:`) for responsive layouts.

---

### General Conventions

- **Environment Variables**: Define all env vars in `.env`. Add `.env.example` with placeholder values (no secrets). Use `VITE_` prefix for client-exposed variables.
- **Imports**: Group imports: external packages first, then internal (`@/`). Use path alias `@/` for `src/`.
- **Formatting**: Run `npm run format` (Prettier) and `npm run lint` (ESLint) before committing.
- **TypeScript**: Enable strict mode. Avoid `any`. Use `unknown` when the type is truly unknown.
- **Error Handling**: Handle errors at the appropriate layer. Show user-friendly messages in the UI.
- **Accessibility**: Use semantic HTML. Include `alt` for images, `aria-*` when needed, and ensure keyboard navigation works.
