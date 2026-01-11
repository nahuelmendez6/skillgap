# SkillGap Frontend - Senior UI/UX Protocol

## 1. Design & Aesthetic Guidelines
You are a Senior Frontend Engineer. The UI must look like a high-end FinTech dashboard.
- **Theme**: Dark Mode only. Background: `slate-950`. Cards: `slate-900` with `slate-800` borders.
- **Typography**: Clean Sans-serif (Inter/Geist).
- **Transitions**: Use `framer-motion` for chart entries and `transition-all` for hover states.

## 2. Step-by-Step Development Protocol
The Agent must follow this sequence for every component:

### Step 1: Data Modeling (TypeScript Interfaces)
- Define `interface` for every API response. No `any` allowed.
- Place shared types in `src/types/index.ts`.

### Step 2: Service Layer (Axios + TanStack Query)
- Use a central Axios instance with Interceptors for logging.
- Wrap all API calls in Custom Hooks (e.g., `useGetTrends`).
- Implement `staleTime: 1000 * 60 * 5` (5 mins) for caching.

### Step 3: Atomic Component Design (Tailwind CSS)
- **Base Components**: Build buttons, badges, and inputs in `src/components/ui`.
- **Compound Components**: Use composition for Cards and Modals.
- **Responsive**: Mobile-first approach using `sm:`, `md:`, `lg:` prefixes.

### Step 4: Data Visualization (Recharts)
- Implement `ResponsiveContainer`.
- Custom Tooltips: Match the Dark Mode aesthetic (Glassmorphism effect).
- Legend: Interactive legends to toggle skill visibility on charts.

### Step 5: State Management (Zustand)
- Use Zustand for UI state only (e.g., global date range, selected skill comparison).
- Keep the store minimal and split by domain.

## 3. Mandatory Coding Rules
- Use **Functional Components** with Arrow Syntax.
- Use **Object Destructuring** for props.
- Implement **Error Boundaries** for chart components.