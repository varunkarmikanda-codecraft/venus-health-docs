# Angular Coding Guidelines

---

## Table of Contents

1. [Project Structure & Architecture](#1-project-structure--architecture)
2. [Naming Conventions](#2-naming-conventions)
3. [Components & Directives](#3-components--directives)
4. [Dependency Injection](#4-dependency-injection)
5. [Signals & State Management](#5-signals--state-management)
6. [TypeScript Usage](#6-typescript-usage)
7. [Templates](#7-templates)
8. [Styling with Tailwind CSS](#8-styling-with-tailwind-css)
9. [Services & HTTP](#9-services--http)
10. [Routing](#10-routing)
11. [Security Best Practices](#11-security-best-practices)
12. [Testing Standards](#12-testing-standards)
13. [Performance](#13-performance)
14. [CI/CD & Toolchain](#14-cicd--toolchain)

---

## 1. Project Structure & Architecture

### Why this matters

Angular projects grow large quickly. Feature-based folders keep related code co-located so a developer can understand and modify a feature without hunting across a `components/`, `services/`, and `pipes/` tree. A consistent layout makes every project navigable on day one and prevents the "only Alice knows where that lives" problem.

### 1.1 Folder Layout

```
my-app/
├── src/
│   ├── app/
│   │   ├── core/                      # App-wide singletons: auth, logging, http interceptors
│   │   │   ├── auth/
│   │   │   │   ├── auth.service.ts
│   │   │   │   └── auth.guard.ts
│   │   │   ├── http/
│   │   │   │   └── api-error.interceptor.ts
│   │   │   └── core.providers.ts      # provideCore() — imported once in app.config.ts
│   │   ├── shared/                    # Reusable components, pipes, directives with no feature state
│   │   │   ├── ui/
│   │   │   │   ├── button/
│   │   │   │   │   ├── button.ts
│   │   │   │   │   ├── button.html
│   │   │   │   │   │    (no .css — use Tailwind utility classes in the template)
│   │   │   │   └── modal/
│   │   │   ├── pipes/
│   │   │   │   └── date-format.pipe.ts
│   │   │   └── directives/
│   │   │       └── auto-focus.directive.ts
│   │   ├── features/                  # One sub-directory per feature area
│   │   │   ├── patients/
│   │   │   │   ├── patient-list/
│   │   │   │   │   ├── patient-list.ts
│   │   │   │   │   └── patient-list.html      # no .css — Tailwind classes in template
│   │   │   │   ├── patient-detail/
│   │   │   │   │   ├── patient-detail.ts
│   │   │   │   │   └── patient-detail.html    # no .css — Tailwind classes in template
│   │   │   │   ├── patient.service.ts
│   │   │   │   ├── patient.model.ts
│   │   │   │   └── patients.routes.ts
│   │   │   └── appointments/
│   │   │       ├── appointment-form/
│   │   │       ├── appointment.service.ts
│   │   │       ├── appointment.model.ts
│   │   │       └── appointments.routes.ts
│   │   ├── app.config.ts              # Application providers
│   │   ├── app.routes.ts              # Root route definitions
│   │   └── app.ts                     # Root component
│   ├── environments/
│   │   ├── environment.ts             # dev config
│   │   └── environment.prod.ts        # production config
│   ├── assets/
│   ├── styles.css                         # @import "tailwindcss" — only global stylesheet
│   ├── index.html
│   └── main.ts                        # Bootstrap entry point — never imported by tests
├── scripts/
├── .eslintrc.json
├── angular.json
├── tsconfig.json
├── tsconfig.app.json
├── tsconfig.spec.json
└── package.json
```

### 1.2 Folder Organisation Rules

| Rule                                 | Rationale                                                                                                                                            |
| ------------------------------------ | ---------------------------------------------------------------------------------------------------------------------------------------------------- |
| Organise by **feature**, not by type | `features/patients/` > `components/`, `services/`, `pipes/` — everything for a feature is in one place                                               |
| One concept per file                 | One component, directive, pipe, or service per file                                                                                                  |
| Co-locate unit tests                 | `patient-list.spec.ts` lives next to `patient-list.ts` — not in a separate `tests/` directory                                                        |
| Component files share one name       | `patient-list.ts` + `patient-list.html` — same base name. No `.css` unless the component has styles that cannot be expressed with Tailwind utilities |
| `core/` = app-wide singletons        | Auth, interceptors, global error handling. Provided once via `app.config.ts`                                                                         |
| `shared/` = stateless, reusable      | Components, pipes, directives with no feature-specific business logic                                                                                |
| `features/` = feature verticals      | Each feature owns its components, services, models, and routes                                                                                       |

### 1.3 Bootstrap Pattern

```ts
// src/main.ts — entry point only, never imported in tests or libraries
import { bootstrapApplication } from '@angular/platform-browser';
import { App } from './app/app';
import { appConfig } from './app/app.config';

bootstrapApplication(App, appConfig).catch(console.error);
```

```ts
// src/app/app.config.ts
import { ApplicationConfig, provideZoneChangeDetection } from '@angular/core';
import { provideRouter, withComponentInputBinding } from '@angular/router';
import { provideHttpClient, withInterceptors } from '@angular/common/http';
import { routes } from './app.routes';
import { apiErrorInterceptor } from './core/http/api-error.interceptor';

export const appConfig: ApplicationConfig = {
  providers: [
    provideZoneChangeDetection({ eventCoalescing: true }),
    provideRouter(routes, withComponentInputBinding()),
    provideHttpClient(withInterceptors([apiErrorInterceptor])),
  ],
};
```

**Why `withComponentInputBinding()`:** Allows route params and query params to be bound directly to component `input()` signals — eliminates boilerplate `ActivatedRoute` injection in most route components.

### 1.4 No NgModules for New Code

Angular 21 uses standalone components by default. Do not create `NgModule` wrappers for new feature code. Import only what a component actually uses directly in its `imports` array.

```ts
// ❌ NgModule — legacy pattern, do not create new ones
@NgModule({
  declarations: [PatientList],
  imports: [CommonModule, ReactiveFormsModule],
  exports: [PatientList],
})
export class PatientModule {}

// ✅ Standalone component — import exactly what you need
@Component({
  selector: 'app-patient-list',
  imports: [DatePipe, RouterLink, PatientCard],
  templateUrl: './patient-list.html',
})
export class PatientList {}
```

---

## 2. Naming Conventions

### Why this matters

Consistent names let you locate a file from its class name (or vice versa) without memorising paths. Angular's CLI generates files following these conventions, and the whole ecosystem — tooling, linters, docs — expects them.

### 2.1 File Names

| Construct         | File name pattern             | Example                      |
| ----------------- | ----------------------------- | ---------------------------- |
| Component         | `feature-name.ts`             | `patient-list.ts`            |
| Service           | `feature-name.service.ts`     | `patient.service.ts`         |
| Directive         | `feature-name.directive.ts`   | `auto-focus.directive.ts`    |
| Pipe              | `feature-name.pipe.ts`        | `date-format.pipe.ts`        |
| Guard             | `feature-name.guard.ts`       | `auth.guard.ts`              |
| Resolver          | `feature-name.resolver.ts`    | `patient-detail.resolver.ts` |
| Interceptor       | `feature-name.interceptor.ts` | `api-error.interceptor.ts`   |
| Model / Interface | `feature-name.model.ts`       | `patient.model.ts`           |
| Routes            | `feature-name.routes.ts`      | `patients.routes.ts`         |
| Unit test         | `<source-file>.spec.ts`       | `patient-list.spec.ts`       |

Words in file names are always separated by hyphens (`kebab-case`). Never use `camelCase` or `snake_case` for file names.

### 2.2 Class Names

Do **not** append type suffixes (`Component`, `Service`, `Directive`, `Pipe`) to class names. The `@Component`, `@Injectable`, `@Directive`, and `@Pipe` decorators already communicate the type — the suffix is redundant. Use a name that describes _what the class represents_, not what Angular type it is.

| Construct              | Convention                                                             | Example                              |
| ---------------------- | ---------------------------------------------------------------------- | ------------------------------------ |
| Component              | `PascalCase` — no `Component` suffix                                   | `PatientList`, `PatientCard`         |
| Service                | `PascalCase` — no `Service` suffix; use a name that describes the role | `PatientApi`, `PatientState`, `Auth` |
| Directive              | `PascalCase` — no `Directive` suffix                                   | `AutoFocus`, `ClickOutside`          |
| Pipe                   | `PascalCase` — no `Pipe` suffix                                        | `DateFormat`, `TruncateText`         |
| Guard (function)       | camelCase + `Guard` suffix                                             | `authGuard`                          |
| Interceptor (function) | camelCase + `Interceptor` suffix                                       | `apiErrorInterceptor`                |
| Interface / Model      | `PascalCase`                                                           | `Patient`, `AppointmentDto`          |
| Constant               | `SCREAMING_SNAKE_CASE`                                                 | `MAX_PAGE_SIZE`, `API_BASE_URL`      |

> **Service naming tip:** When a model interface and a service would share the same name (e.g., `Patient`), disambiguate by role: `PatientApi` for HTTP access, `PatientState` for reactive state, `PatientStore` for combined state + persistence.

### 2.3 Selector Prefixes

All component and directive selectors must use a short application-specific prefix to avoid clashing with HTML element names or third-party libraries.

```ts
// Application prefix: 'oh' (omni-health)

// ✅ Components — element selectors with prefix
@Component({ selector: 'oh-patient-list', ... })
export class PatientList { }

// ✅ Directives — attribute selectors, camelCase, with prefix
@Directive({ selector: '[ohAutoFocus]', ... })
export class AutoFocus { }

// ❌ No prefix — risk of clashing with HTML or third-party
@Component({ selector: 'patient-list', ... })
export class PatientList { }
```

Define the prefix in `angular.json` so `ng generate` enforces it automatically:

```json
// angular.json
{
  "projects": {
    "my-app": {
      "prefix": "oh"
    }
  }
}
```

### 2.4 Member Names

```ts
@Component({ ... })
export class PatientList {
  // Inputs, outputs, queries — camelCase
  readonly patientId   = input.required<string>();
  readonly patientSaved = output<Patient>();

  // Boolean properties — is/has/can prefix
  readonly isLoading = signal(false);
  readonly hasError  = computed(() => this.error() !== null);
  readonly canEdit   = computed(() => this.currentUser()?.role === 'admin');

  // Private services — no underscore prefix needed; access modifier communicates visibility
  private readonly patientApi = inject(PatientApi);
}
```

---

## 3. Components & Directives

### Why this matters

Components are the primary unit of UI in Angular. Keeping them focused, structurally consistent, and correctly typed prevents the accumulating complexity that makes large apps hard to change without breaking something.

### 3.1 One Concept Per Component

Each component should do one thing. If a component file is growing large or its template has deeply nested logic, split it.

```
❌ PatientDashboard — handles list, detail, form, and chart all in one
✅ PatientList      — renders the patient list
✅ PatientDetail    — renders detail for one patient
✅ PatientForm      — manages the add/edit form
✅ PatientChart     — renders the health chart
```

### 3.2 Class Member Ordering

Angular-specific properties (DI, inputs, outputs, queries) go first — before regular class members and before methods. This makes the component's public API and dependencies immediately visible.

```ts
@Component({
  selector: 'oh-patient-card',
  imports: [DatePipe, RouterLink],
  templateUrl: './patient-card.html',
  changeDetection: ChangeDetectionStrategy.OnPush,
})
export class PatientCard implements OnInit {
  // 1. Injected dependencies
  private readonly patientApi = inject(PatientApi);
  private readonly router = inject(Router);

  // 2. Inputs, outputs, two-way bindings, queries
  readonly patientId = input.required<string>();
  readonly compact = input(false);
  readonly patientSaved = output<Patient>();

  // 3. Signals / computed state
  readonly patient = signal<Patient | null>(null);
  readonly isLoading = signal(false);
  protected fullName = computed(() => {
    const p = this.patient();
    return p ? `${p.firstName} ${p.lastName}` : '';
  });

  // 4. Lifecycle hooks
  ngOnInit() {
    this.loadPatient();
  }

  // 5. Methods — public first, private last
  savePatient(data: PatientFormData): void {
    this.doSave(data);
  }

  private loadPatient(): void {
    this.isLoading.set(true);
    // ...
  }

  private doSave(data: PatientFormData): void {
    // ...
  }
}
```

### 3.3 `readonly` on Angular-Initialised Properties

Mark all `input()`, `output()`, `model()`, `viewChild()`, and `contentChild()` properties as `readonly`. Angular sets these up — your code should never reassign them.

```ts
// ✅ correct
readonly patientId   = input.required<string>();
readonly patientSaved = output<Patient>();
readonly nameInput   = viewChild.required<ElementRef>('nameInput');

// ❌ reassignable — will break Angular's initialisation
patientId   = input.required<string>();
patientSaved = output<Patient>();
```

### 3.4 `protected` for Template-Only Members

Members used only in the template are not part of the component's public TypeScript API. Mark them `protected`.

```ts
@Component({
  template: `<p>{{ displayName() }}</p>
    <p>{{ formattedDate() }}</p>`,
})
export class AppointmentSummary {
  readonly appointment = input.required<Appointment>();

  // Protected — template uses these, external code does not
  protected displayName = computed(() => this.appointment().patientName);
  protected formattedDate = computed(() => formatDate(this.appointment().date));
}
```

### 3.5 Implement Lifecycle Hook Interfaces

Always import and `implement` lifecycle interfaces. The interface ties the hook name to the correct spelling — a typo like `ngOnint` is a compile-time error, not a silent no-op.

```ts
import { Component, OnInit, OnDestroy } from '@angular/core';

@Component({ ... })
export class DataTable implements OnInit, OnDestroy {
  ngOnInit(): void {
    this.loadData();
  }

  ngOnDestroy(): void {
    this.subscription.unsubscribe();
  }
}
```

### 3.6 Keep Lifecycle Hooks Thin

Lifecycle hooks describe _when_ they run, not _what_ they do. Extract logic into well-named methods.

```ts
// ❌ behaviour buried in a hook with a meaningless name
ngOnInit() {
  this.http.get('/patients').subscribe(data => {
    this.patients.set(data);
    this.isLoading.set(false);
    this.analytics.track('patients_loaded');
  });
}

// ✅ named methods — readable and independently testable
ngOnInit() {
  this.loadPatients();
}

private loadPatients(): void {
  this.isLoading.set(true);
  this.patientApi.getAll().subscribe(patients => {
    this.patients.set(patients);
    this.isLoading.set(false);
  });
}
```

### 3.7 `OnPush` Change Detection by Default

New components should always declare `changeDetection: ChangeDetectionStrategy.OnPush`. Signals-based reactivity makes this trivially correct — Angular re-renders only when a signal read by the template changes.

```ts
@Component({
  selector: 'oh-patient-list',
  imports: [...],
  templateUrl: './patient-list.html',
  changeDetection: ChangeDetectionStrategy.OnPush, // always
})
export class PatientList { }
```

### 3.8 Anti-patterns Checklist

| Anti-pattern                                          | Problem                                        | Fix                                            |
| ----------------------------------------------------- | ---------------------------------------------- | ---------------------------------------------- |
| Logic-heavy constructor                               | Runs before DI is fully resolved; hard to test | Move to `ngOnInit` or `inject` callback        |
| Mutating `@Input` values                              | Creates unexpected side effects in parent      | Treat inputs as immutable; derive new values   |
| Subscribing in template with `async` pipe on a signal | Signals don't need `async` pipe                | Use signal directly: `{{ mySignal() }}`        |
| Component subscribing and never unsubscribing         | Memory leak                                    | Use `takeUntilDestroyed()` or `toSignal()`     |
| `ngClass` / `ngStyle` directives                      | Extra performance overhead                     | Use `[class.name]` and `[style.prop]` bindings |
| Deeply nested component trees with prop drilling      | Tight coupling, noisy change propagation       | Lift state to a service with signals           |

---

## 4. Dependency Injection

### Why this matters

Angular's DI system is powerful but has footguns: constructor-injected services can be hard to read with many dependencies, and registering services at the wrong scope causes unexpected shared or duplicate state. Consistent patterns here prevent subtle bugs and keep components lean.

### 4.1 Prefer `inject()` Over Constructor Parameters

The `inject()` function is the preferred way to access dependencies. It's more readable with many dependencies, supports better type inference, and works naturally with `useDefineForClassFields`.

```ts
// ✅ inject() — clear, concise, no constructor boilerplate
@Component({ ... })
export class PatientList {
  private readonly patientService    = inject(PatientApi);
  private readonly router            = inject(Router);
  private readonly destroyRef        = inject(DestroyRef);
}

// ❌ constructor injection — becomes unwieldy with many services
@Component({ ... })
export class PatientList {
  constructor(
    private readonly patientApi: PatientApi,
    private readonly router: Router,
    private readonly destroyRef: DestroyRef,
  ) {}
}
```

### 4.2 Service Registration Scope

| Scope              | How                                   | When to use                                        |
| ------------------ | ------------------------------------- | -------------------------------------------------- |
| App-wide singleton | `@Injectable({ providedIn: 'root' })` | Most services — auth, data access, logging         |
| Feature-scoped     | `providers: [...]` in a route config  | Services that should be fresh per route activation |
| Component-scoped   | `providers: [...]` in `@Component`    | Services tightly coupled to one component tree     |

```ts
// ✅ Default — tree-shakeable app-wide singleton
@Injectable({ providedIn: 'root' })
export class PatientApi { }

// ✅ Feature-scoped — new instance per lazy route
// patients.routes.ts
export const patientsRoutes: Routes = [{
  path: '',
  providers: [PatientFormState], // fresh instance for this route subtree
  children: [ ... ],
}];
```

### 4.3 Injection Tokens for Non-Class Dependencies

Use `InjectionToken` for providing primitive values, configuration objects, or environment-specific implementations.

```ts
// src/core/tokens.ts
import { InjectionToken } from '@angular/core';

export const API_BASE_URL = new InjectionToken<string>('API_BASE_URL');
export const APP_CONFIG = new InjectionToken<AppConfig>('APP_CONFIG');

// app.config.ts
providers: [{ provide: API_BASE_URL, useValue: environment.apiBaseUrl }];

// Usage
@Injectable({ providedIn: 'root' })
export class ApiClient {
  private readonly baseUrl = inject(API_BASE_URL);
}
```

---

## 5. Signals & State Management

### Why this matters

Signals are Angular's primary reactivity model from Angular 17 onwards. They eliminate most manual subscription management, enable fine-grained change detection, and make state transformations composable without RxJS overhead. New code should default to signals.

### 5.1 Core Primitives

```ts
import { signal, computed, effect } from '@angular/core';

// signal() — writable reactive value
const count = signal(0);
count.set(1);
count.update((n) => n + 1);

// computed() — derived value, re-evaluated lazily when dependencies change
const doubled = computed(() => count() * 2);

// effect() — side effect that runs whenever its signal dependencies change
// Use sparingly — primarily for logging, DOM interop, or analytics
effect(() => {
  console.log('count changed:', count());
});
```

### 5.2 Component Signals Pattern

```ts
@Component({
  selector: 'oh-patient-list',
  imports: [PatientCard],
  template: `
    @if (isLoading()) {
      <oh-spinner />
    } @else if (error()) {
      <oh-error-banner [message]="error()!" />
    } @else {
      @for (patient of patients(); track patient.id) {
        <oh-patient-card [patientId]="patient.id" />
      }
    }
  `,
  changeDetection: ChangeDetectionStrategy.OnPush,
})
export class PatientList implements OnInit {
  private readonly patientApi = inject(PatientApi);

  readonly patients = signal<Patient[]>([]);
  readonly isLoading = signal(false);
  readonly error = signal<string | null>(null);

  readonly hasPatients = computed(() => this.patients().length > 0);

  ngOnInit() {
    this.loadPatients();
  }

  private loadPatients(): void {
    this.isLoading.set(true);
    this.error.set(null);

    this.patientApi
      .getAll()
      .pipe(takeUntilDestroyed(inject(DestroyRef)))
      .subscribe({
        next: (patients) => this.patients.set(patients),
        error: (err) => this.error.set(err.message),
        complete: () => this.isLoading.set(false),
      });
  }
}
```

### 5.3 `toSignal()` — Bridge RxJS to Signals

When an Observable is the data source (HTTP, router, forms), convert it to a signal at the boundary. This keeps templates and component logic in the signals world.

```ts
@Component({ ... })
export class PatientSearch {
  private readonly patientApi = inject(PatientApi);

  readonly searchTerm = signal('');

  // toSignal converts the Observable into a signal, handles unsubscription automatically
  readonly results = toSignal(
    toObservable(this.searchTerm).pipe(
      debounceTime(300),
      distinctUntilChanged(),
      switchMap(term => this.patientApi.search(term)),
    ),
    { initialValue: [] as Patient[] },
  );
}
```

### 5.4 Signal Inputs and Outputs (Angular 17+)

Prefer the modern functional API over decorator-based `@Input`/`@Output` for all new components.

```ts
// ✅ Modern signal-based API (Angular 17+)
@Component({ ... })
export class PatientCard {
  readonly patientId    = input.required<string>();       // required input
  readonly compact      = input(false);                    // optional with default
  readonly patientSaved = output<Patient>();               // output event
  readonly status       = model<AppointmentStatus>();      // two-way binding
}

// Usage in template:
// <oh-patient-card [patientId]="id" [(status)]="appointmentStatus" />

// ❌ Legacy decorator API — avoid for new code
@Component({ ... })
export class PatientCard {
  @Input({ required: true }) patientId!: string;
  @Input() compact = false;
  @Output() patientSaved = new EventEmitter<Patient>();
}
```

### 5.5 Shared State — Signal-Based Services

For state shared across multiple components, use a service with signals. This is the Angular equivalent of a store — no NgRx required for most apps.

```ts
// src/features/patients/patient-state.service.ts
@Injectable({ providedIn: 'root' })
export class PatientState {
  private readonly patientApi = inject(PatientApi);

  // Private writable — only this service mutates
  private readonly _patients = signal<Patient[]>([]);
  private readonly _selected = signal<Patient | null>(null);
  private readonly _isLoading = signal(false);

  // Public read-only — components consume these
  readonly patients = this._patients.asReadonly();
  readonly selected = this._selected.asReadonly();
  readonly isLoading = this._isLoading.asReadonly();

  readonly patientCount = computed(() => this._patients().length);

  loadAll(): void {
    this._isLoading.set(true);
    this.patientApi.getAll().subscribe({
      next: (ps) => this._patients.set(ps),
      complete: () => this._isLoading.set(false),
    });
  }

  select(patient: Patient): void {
    this._selected.set(patient);
  }
}
```

### 5.6 When to Use `effect()` — and When Not To

`effect()` is for synchronising Angular state to the outside world (DOM, localStorage, analytics). Do not use it to derive state — use `computed()` for that.

```ts
// ✅ effect() for side effects
effect(() => {
  localStorage.setItem('theme', this.theme());
});

// ❌ effect() to derive state — use computed() instead
effect(() => {
  this.fullName.set(`${this.firstName()} ${this.lastName()}`); // wrong
});

// ✅ computed() for derived state
protected fullName = computed(() => `${this.firstName()} ${this.lastName()}`);
```

---

## 6. TypeScript Usage

### Why this matters

Angular apps are TypeScript-first. Strict mode catches null dereferences, missing cases, and wrong argument types before runtime. The further from strict the codebase drifts, the more often TypeScript becomes a syntax tax with none of the safety.

### 6.1 tsconfig

```json
// tsconfig.json
{
  "compilerOptions": {
    "target": "ES2022",
    "module": "ES2022",
    "moduleResolution": "bundler",
    "lib": ["ES2022", "DOM"],
    "useDefineForClassFields": false,

    // Strict — non-negotiable
    "strict": true,
    "noImplicitAny": true,
    "strictNullChecks": true,
    "strictFunctionTypes": true,
    "strictPropertyInitialization": true,
    "noImplicitThis": true,
    "useUnknownInCatchVariables": true,

    // Additional safety
    "noUnusedLocals": true,
    "noUnusedParameters": true,
    "noImplicitReturns": true,
    "noFallthroughCasesInSwitch": true,
    "forceConsistentCasingInFileNames": true,

    "experimentalDecorators": true,
    "emitDecoratorMetadata": true,
    "skipLibCheck": true
  }
}
```

**Why `useDefineForClassFields: false`:** Angular decorators rely on TypeScript's legacy decorator behaviour. Setting this to `false` ensures `@Input()` and similar decorators work correctly alongside strict mode.

### 6.2 Models and Interfaces

```ts
// src/features/patients/patient.model.ts

// Interfaces for data shapes
export interface Patient {
  readonly id: string;
  readonly firstName: string;
  readonly lastName: string;
  readonly dateOfBirth: string; // ISO 8601
  readonly email: string;
  status: PatientStatus;
}

// Type for unions
export type PatientStatus = 'active' | 'inactive' | 'pending';

// DTO — what the API sends/receives (may differ from the domain model)
export interface PatientDto {
  id: string;
  first_name: string; // snake_case from API
  last_name: string;
  date_of_birth: string;
  email: string;
  status: PatientStatus;
}

// Mapper function — transform at the HTTP boundary
export function mapPatientDto(dto: PatientDto): Patient {
  return {
    id: dto.id,
    firstName: dto.first_name,
    lastName: dto.last_name,
    dateOfBirth: dto.date_of_birth,
    email: dto.email,
    status: dto.status,
  };
}
```

### 6.3 Never Use `any`

```ts
// ❌ any defeats TypeScript entirely
handleApiResponse(response: any) {
  this.patients.set(response.data);
}

// ✅ unknown + type guard or Zod validation at the boundary
handleApiResponse(response: unknown) {
  if (!isPatientListResponse(response)) throw new Error('Unexpected API shape');
  this.patients.set(response.data);
}

// ✅ catch blocks — use unknown, not any
try {
  await this.savePatient();
} catch (err: unknown) {
  const message = err instanceof Error ? err.message : 'Unknown error';
  this.error.set(message);
}
```

### 6.4 Discriminated Unions for State

```ts
// ❌ nullable fields that must be checked everywhere
interface LoadState {
  isLoading: boolean;
  data?: Patient[];
  error?: string;
}

// ✅ discriminated union — TypeScript narrows each branch correctly
type LoadState<T> =
  | { status: 'idle' }
  | { status: 'loading' }
  | { status: 'success'; data: T }
  | { status: 'error';   message: string };

@Component({ ... })
export class PatientList {
  readonly state = signal<LoadState<Patient[]>>({ status: 'idle' });

  // Template: @switch on state().status — each branch has correct narrowed type
}
```

---

## 7. Templates

### Why this matters

Templates are the most-read part of any Angular component. Keeping them declarative, free of complex logic, and using the modern control flow syntax makes them scannable and maintainable.

### 7.1 Use Modern Control Flow (`@if`, `@for`, `@switch`)

Angular 17+ introduced built-in control flow. Use it for all new code — it is faster than directive-based control flow and has better TypeScript narrowing.

```html
<!-- ✅ Modern control flow -->
@if (isLoading()) {
<oh-spinner />
} @else if (error()) {
<oh-error [message]="error()!" />
} @else { @for (patient of patients(); track patient.id) {
<oh-patient-card [patientId]="patient.id" />
} @empty {
<p>No patients found.</p>
} }

<!-- ❌ Legacy structural directives — avoid for new code -->
<oh-spinner *ngIf="isLoading()"></oh-spinner>
<ng-container *ngIf="!isLoading()">
  <oh-patient-card
    *ngFor="let p of patients(); trackBy: trackById"
    [patientId]="p.id"
  />
</ng-container>
```

**Always provide `track` in `@for`** to help Angular efficiently update the DOM when the list changes. Track by a stable unique identifier, not by index.

```html
<!-- ✅ Track by stable ID -->
@for (item of items(); track item.id) { ... }

<!-- ❌ Track by index — causes unnecessary re-renders when items are reordered -->
@for (item of items(); track $index) { ... }
```

### 7.2 Keep Templates Declarative — No Complex Logic

Move anything beyond simple expressions into a `computed()` signal in the component class.

```html
<!-- ❌ Complex logic in template — hard to test, hard to read -->
<span>{{ patient().firstName + ' ' + patient().lastName | uppercase }}</span>
<div
  [class]="patient().status === 'active' ? 'badge-green' : patient().status === 'pending' ? 'badge-yellow' : 'badge-red'"
>
  <!-- ✅ Computed in component class — testable, named -->
  <span>{{ fullName() }}</span>
  <div [class]="statusBadgeClass()"></div>
</div>
```

```ts
protected fullName       = computed(() => `${this.patient().firstName} ${this.patient().lastName}`);
protected statusBadgeClass = computed(() => ({
  'badge-green':  this.patient().status === 'active',
  'badge-yellow': this.patient().status === 'pending',
  'badge-red':    this.patient().status === 'inactive',
}));
```

### 7.3 Class and Style Bindings

Prefer `[class.name]` and `[style.property]` over `[ngClass]` and `[ngStyle]`. The built-in bindings have lower overhead and align with standard HTML.

```html
<!-- ✅ Native class/style bindings -->
<div
  [class.active]="isActive()"
  [class.compact]="compact()"
  [style.color]="textColor()"
>
  <!-- ✅ Object form for multiple classes -->
  <div [class]="{ active: isActive(), compact: compact() }">
    <!-- ❌ NgClass / NgStyle — extra overhead, avoid -->
    <div
      [ngClass]="{ active: isActive(), compact: compact() }"
      [ngStyle]="{ color: textColor() }"
    ></div>
  </div>
</div>
```

### 7.4 Event Handler Naming

Name event handlers for what they _do_, not the triggering event.

```html
<!-- ✅ Describes the action -->
<button (click)="savePatient()">Save</button>
<input (blur)="validateEmail()" />
<form (submit)="submitRegistration()">
  <!-- ❌ Describes the event — no information about what happens -->
  <button (click)="handleClick()">Save</button>
  <input (blur)="onBlur()" />
</form>
```

### 7.5 Template Anti-patterns

| Anti-pattern                        | Problem                                    | Fix                                                                                                |
| ----------------------------------- | ------------------------------------------ | -------------------------------------------------------------------------------------------------- |
| Function calls in template binding  | Called on every change detection cycle     | Use `computed()` signal                                                                            |
| Missing `track` in `@for`           | Full DOM re-render on array change         | `track item.id`                                                                                    |
| `*ngIf` / `*ngFor` in new code      | Legacy, slower, weaker type narrowing      | `@if` / `@for`                                                                                     |
| Direct DOM manipulation in template | Bypasses Angular, breaks SSR compatibility | Use bindings and directives                                                                        |
| `innerHTML` with user content       | XSS vulnerability                          | Angular sanitizes by default; never bypass with `bypassSecurityTrust*` unless absolutely necessary |

---

## 8. Styling with Tailwind CSS

### Why this matters

Tailwind CSS is the only styling mechanism in this project. Keeping styles in the template as utility classes eliminates dead CSS, removes the need for per-component style files, and makes visual changes immediately discoverable from the template without toggling between files.

### 8.1 Setup

```css
/* src/styles.css — the only global stylesheet */
@import 'tailwindcss';
```

```json
// angular.json
{
  "projects": {
    "my-app": {
      "architect": {
        "build": {
          "options": {
            "styles": ["src/styles.css"]
          }
        }
      }
    }
  }
}
```

No separate `_variables.css`, `global.css`, or per-component `.css` files. The `styles.css` file at `src/` root contains only the Tailwind import and any other utilities/theme specific to your design that you might add.

### 8.2 Utility Classes in Templates

All layout, colour, spacing, and typography decisions are expressed as Tailwind utility classes directly in the component template.

```html
<!-- ✅ Tailwind classes in template — no accompanying .css file needed -->
<div class="flex flex-col gap-4 p-6 rounded-lg bg-white shadow-sm">
  <h2 class="text-xl font-semibold text-gray-900">{{ patient().fullName }}</h2>
  <span [class]="statusClass()">{{ patient().status }}</span>
  <button
    class="px-4 py-2 rounded-md bg-blue-600 text-white text-sm font-medium
           hover:bg-blue-700 focus-visible:outline focus-visible:outline-2
           focus-visible:outline-offset-2 focus-visible:outline-blue-600
           disabled:opacity-50 disabled:cursor-not-allowed"
    [disabled]="isLoading()"
    (click)="savePatient()"
  >
    {{ isLoading() ? 'Saving…' : 'Save' }}
  </button>
</div>
```

For conditional classes, use `computed()` rather than inline ternaries — same rule as any template logic:

```ts
protected statusClass = computed(() => {
  const base = 'inline-flex items-center px-2.5 py-0.5 rounded-full text-xs font-medium';
  const variants: Record<PatientStatus, string> = {
    active:   'bg-green-100 text-green-800',
    inactive: 'bg-gray-100 text-gray-800',
    pending:  'bg-yellow-100 text-yellow-800',
  };
  return `${base} ${variants[this.patient().status]}`;
});
```

### 8.3 When a Component `.css` File Is Acceptable

Only add a component-scoped `.css` file when the styling **cannot** be expressed with Tailwind utilities:

| Acceptable                                                             | Not acceptable                                                  |
| ---------------------------------------------------------------------- | --------------------------------------------------------------- |
| Complex CSS animations (`@keyframes`)                                  | Spacing, colour, layout that Tailwind covers                    |
| Overriding a third-party component's encapsulated styles (`::ng-deep`) | Custom font sizes that should be a Tailwind `theme()` extension |
| CSS custom properties that a child component must inherit              | Conditional classes (use `computed()` instead)                  |

When a file is needed, name it following the component convention: `patient-card.css` alongside `patient-card.ts` and `patient-card.html`.

### 8.4 No Inline `style` Attributes

Never set styles via the `style` HTML attribute. Use `[style.property]` bindings for truly dynamic values, or Tailwind classes for everything else.

```html
<!-- ❌ Inline style attribute — bypasses Tailwind, untraceable -->
<div style="color: red; padding: 16px;">
  <!-- ✅ Dynamic value that Tailwind can't express — use style binding -->
  <div [style.width.px]="chartWidth()">
    <!-- ✅ Conditional appearance — use Tailwind with computed() -->
    <div [class]="alertClass()"></div>
  </div>
</div>
```

### 8.5 Extending Tailwind

Define design tokens (brand colours, font stacks, spacing scale) as Tailwind theme extensions in `styles.css`, not as CSS custom properties in separate files.

```css
/* src/styles.css */
@import 'tailwindcss';

@theme {
  --color-brand-primary: #0ea5e9;
  --color-brand-secondary: #7c3aed;
  --color-surface: #f8fafc;
  --font-sans: 'Inter', sans-serif;
}
```

Usage in templates:

```html
<button class="bg-brand-primary text-white hover:bg-brand-primary/90">
  Save
</button>
```

---

## 9. Services & HTTP

### Why this matters

Services are the layer that connects components to data. Keeping HTTP logic in services (never components) and handling errors at one centralised point prevents scattered error handling and duplicated HTTP code.

### 8.1 Service Pattern

```ts
// src/features/patients/patient.service.ts
@Injectable({ providedIn: 'root' })
export class PatientApi {
  private readonly http = inject(HttpClient);
  private readonly baseUrl = inject(API_BASE_URL);

  getAll(): Observable<Patient[]> {
    return this.http
      .get<PatientDto[]>(`${this.baseUrl}/patients`)
      .pipe(map((dtos) => dtos.map(mapPatientDto)));
  }

  getById(id: string): Observable<Patient> {
    return this.http
      .get<PatientDto>(`${this.baseUrl}/patients/${id}`)
      .pipe(map(mapPatientDto));
  }

  create(data: CreatePatientRequest): Observable<Patient> {
    return this.http
      .post<PatientDto>(`${this.baseUrl}/patients`, data)
      .pipe(map(mapPatientDto));
  }

  update(id: string, data: UpdatePatientRequest): Observable<Patient> {
    return this.http
      .patch<PatientDto>(`${this.baseUrl}/patients/${id}`, data)
      .pipe(map(mapPatientDto));
  }
}
```

### 8.2 Centralised HTTP Error Handling

Handle HTTP errors in an interceptor — not in every service or component.

```ts
// src/core/http/api-error.interceptor.ts
import { HttpInterceptorFn, HttpErrorResponse } from '@angular/common/http';
import { inject } from '@angular/core';
import { catchError, throwError } from 'rxjs';
import { Router } from '@angular/router';

export const apiErrorInterceptor: HttpInterceptorFn = (req, next) => {
  const router = inject(Router);

  return next(req).pipe(
    catchError((err: HttpErrorResponse) => {
      switch (err.status) {
        case 401:
          router.navigate(['/login']);
          break;
        case 403:
          router.navigate(['/forbidden']);
          break;
        case 503:
          router.navigate(['/maintenance']);
          break;
      }
      return throwError(() => err);
    }),
  );
};
```

```ts
// Register in app.config.ts
provideHttpClient(withInterceptors([apiErrorInterceptor]));
```

### 8.3 Environments — No Direct Access Outside `environment.ts`

Never reference `environment.prod.ts` or `environment.ts` directly in services or components. Use an `InjectionToken` so the value can be overridden in tests.

```ts
// environments/environment.ts
export const environment = {
  production: false,
  apiBaseUrl: 'http://localhost:4200/api',
};

// app.config.ts
import { environment } from '../environments/environment';

export const appConfig: ApplicationConfig = {
  providers: [{ provide: API_BASE_URL, useValue: environment.apiBaseUrl }],
};

// ❌ Direct env access in service — hard to test
@Injectable({ providedIn: 'root' })
export class PatientApi {
  private readonly baseUrl = environment.apiBaseUrl; // wrong
}
```

### 8.4 Unsubscribing from Observables

Always unsubscribe to prevent memory leaks. The `takeUntilDestroyed()` operator is the cleanest approach.

```ts
// ✅ takeUntilDestroyed — automatic cleanup when component is destroyed
@Component({ ... })
export class PatientList {
  private readonly destroyRef      = inject(DestroyRef);
  private readonly patientApi  = inject(PatientApi);

  ngOnInit() {
    this.patientApi.getAll()
      .pipe(takeUntilDestroyed(this.destroyRef))
      .subscribe(patients => this.patients.set(patients));
  }
}

// ✅ toSignal — even simpler: subscribes and unsubscribes automatically
readonly patients = toSignal(this.patientApi.getAll(), { initialValue: [] });

// ❌ Manual subscription with no cleanup — memory leak
ngOnInit() {
  this.patientApi.getAll().subscribe(patients => this.patients.set(patients)); // leaked
}
```

---

## 10. Routing

### Why this matters

Lazy loading is the single most impactful initial-load performance optimisation available in Angular. Every feature should be lazy unless it is needed on first render.

### 9.1 Feature Routes

```ts
// src/app/app.routes.ts
import { Routes } from '@angular/router';

export const routes: Routes = [
  { path: '', redirectTo: 'dashboard', pathMatch: 'full' },
  {
    path: 'dashboard',
    loadComponent: () =>
      import('./features/dashboard/dashboard').then((m) => m.Dashboard),
  },
  {
    path: 'patients',
    loadChildren: () =>
      import('./features/patients/patients.routes').then(
        (m) => m.patientsRoutes,
      ),
  },
  {
    path: 'appointments',
    loadChildren: () =>
      import('./features/appointments/appointments.routes').then(
        (m) => m.appointmentsRoutes,
      ),
  },
  {
    path: '**',
    loadComponent: () =>
      import('./shared/ui/not-found/not-found').then((m) => m.NotFound),
  },
];
```

```ts
// src/features/patients/patients.routes.ts
import { Routes } from '@angular/router';
import { authGuard } from '../../core/auth/auth.guard';

export const patientsRoutes: Routes = [
  {
    path: '',
    canActivate: [authGuard],
    children: [
      {
        path: '',
        loadComponent: () =>
          import('./patient-list/patient-list').then((m) => m.PatientList),
      },
      {
        path: ':id',
        loadComponent: () =>
          import('./patient-detail/patient-detail').then(
            (m) => m.PatientDetail,
          ),
      },
      {
        path: 'new',
        loadComponent: () =>
          import('./patient-form/patient-form').then((m) => m.PatientForm),
      },
    ],
  },
];
```

### 9.2 Route Parameters via `input()` Binding

With `withComponentInputBinding()` enabled, route params bind directly to signal inputs — no `ActivatedRoute` injection required.

```ts
// ✅ Route param bound directly to input
@Component({ ... })
export class PatientDetail implements OnInit {
  readonly id = input.required<string>(); // bound from route param ':id'

  ngOnInit() {
    this.loadPatient(this.id());
  }
}

// ❌ Manual ActivatedRoute injection — verbose, unnecessary with withComponentInputBinding()
@Component({ ... })
export class PatientDetail implements OnInit {
  private readonly route = inject(ActivatedRoute);

  ngOnInit() {
    const id = this.route.snapshot.paramMap.get('id')!;
    this.loadPatient(id);
  }
}
```

### 9.3 Guards as Functions

Write guards as plain functions, not classes. Functional guards are simpler and compose naturally.

```ts
// src/core/auth/auth.guard.ts
import { inject } from '@angular/core';
import { CanActivateFn, Router } from '@angular/router';
import { Auth } from './auth.service';

export const authGuard: CanActivateFn = () => {
  const auth = inject(Auth);
  const router = inject(Router);

  if (auth.isAuthenticated()) {
    return true;
  }
  return router.createUrlTree(['/login']);
};
```

---

## 11. Security Best Practices

### Why this matters

Angular's template compiler is the first line of defence against XSS. But it can be bypassed, and there are attack surfaces that Angular cannot protect automatically (URL sanitization, direct DOM access). Security issues in a healthcare application carry regulatory and patient safety consequences beyond typical web apps.

### 10.1 Angular's Built-in XSS Protection

Angular escapes all interpolated values by default. Never disable this.

```html
<!-- ✅ Angular escapes this — safe, even if patientName contains <script> -->
<p>{{ patient.name }}</p>

<!-- ✅ Property binding is also safe -->
<div [textContent]="patient.notes"></div>

<!-- ❌ innerHTML with user content — sanitize first if absolutely needed -->
<div [innerHTML]="patient.notes"></div>
```

If you must render HTML from a trusted source:

```ts
import { DomSanitizer } from '@angular/platform-browser';

@Component({ ... })
export class PatientNotes {
  private readonly sanitizer = inject(DomSanitizer);

  // Only ever use with content from your own trusted system — not user input
  readonly trustedHtml = computed(() =>
    this.sanitizer.bypassSecurityTrustHtml(this.trustedContent())
  );
}
```

**Never use `bypassSecurityTrust*` on user-controlled content.** If it must be displayed, strip HTML server-side before storing.

### 10.2 Safe URL Handling

Angular sanitizes `href` and `src` bindings automatically, but only for known-safe schemes. Validate URLs before using `bypassSecurityTrustUrl`.

```ts
// ✅ Angular sanitizes — 'javascript:' URLs are stripped
<a [href]="userProvidedUrl">Link</a>

// ❌ Bypassing sanitization on a user-provided URL — XSS risk
<a [href]="sanitizer.bypassSecurityTrustUrl(userInput)">Link</a>

// ✅ Validate and allowlist before trusting
private isSafeUrl(url: string): boolean {
  return url.startsWith('https://') || url.startsWith('/');
}
```

### 10.3 HTTP Security

```ts
// app.config.ts — enable XSRF protection
provideHttpClient(
  withInterceptors([apiErrorInterceptor]),
  withXsrfConfiguration({
    cookieName: 'XSRF-TOKEN', // default; ensure your API sets this cookie
    headerName: 'X-XSRF-TOKEN',
  }),
);
```

### 10.4 Content Security Policy

Set a strict CSP header from your web server or `index.html` `<meta>` tag. Angular does not need `unsafe-eval` or `unsafe-inline` for scripts.

```html
<!-- index.html -->
<meta
  http-equiv="Content-Security-Policy"
  content="default-src 'self';
               script-src  'self';
               style-src   'self' 'unsafe-inline';
               img-src     'self' data: https:;
               connect-src 'self' https://api.omnihealth.example.com;"
/>
```

### 10.5 Security Anti-patterns

| Anti-pattern                                     | Risk                         | Fix                                                     |
| ------------------------------------------------ | ---------------------------- | ------------------------------------------------------- |
| `bypassSecurityTrustHtml` on user input          | XSS                          | Strip HTML server-side; never trust client input        |
| Storing auth tokens in `localStorage`            | Accessible to XSS            | Use `HttpOnly` cookies                                  |
| Printing sensitive data in console logs          | Info leak in production      | Remove debug logs before shipping                       |
| Direct DOM access with `document.getElementById` | Bypasses Angular's sanitizer | Use `ElementRef` with caution; prefer template bindings |
| No XSRF protection on state-changing requests    | CSRF attack                  | Enable `withXsrfConfiguration()`                        |

---

## 12. Testing Standards

### Why this matters

Angular components have templates, change detection, and DI — all of which require structured testing beyond plain unit tests. Well-structured tests enable refactoring with confidence and document intended behaviour.

### 11.1 Test Pyramid

| Layer     | Target | Tools                               | What to test                                |
| --------- | ------ | ----------------------------------- | ------------------------------------------- |
| Unit      | 70%    | Jest / Karma                        | Services, pipes, utility functions — no DOM |
| Component | 20%    | `TestBed` + Angular Testing Library | Component rendering and interaction         |
| E2E       | 10%    | Playwright / Cypress                | Critical user journeys end-to-end           |

### 11.2 Service Unit Tests

Services with no DOM dependencies should be tested as plain TypeScript — no `TestBed` overhead.

```ts
// src/features/patients/patient.service.spec.ts
import { TestBed } from '@angular/core/testing';
import {
  HttpTestingController,
  provideHttpClientTesting,
} from '@angular/common/http/testing';
import { provideHttpClient } from '@angular/common/http';
import { PatientApi } from './patient.service';
import { API_BASE_URL } from '../../core/tokens';
import {
  buildPatientDto,
  buildPatient,
} from '../../../test/factories/patient.factory';

describe('PatientApi', () => {
  let service: PatientApi;
  let http: HttpTestingController;

  beforeEach(() => {
    TestBed.configureTestingModule({
      providers: [
        provideHttpClient(),
        provideHttpClientTesting(),
        { provide: API_BASE_URL, useValue: 'http://test' },
        PatientApi,
      ],
    });
    service = TestBed.inject(PatientApi);
    http = TestBed.inject(HttpTestingController);
  });

  afterEach(() => http.verify());

  it('maps API response to Patient model', () => {
    const dto = buildPatientDto();
    const expected = buildPatient({ id: dto.id, firstName: dto.first_name });

    service.getAll().subscribe((patients) => {
      expect(patients[0]).toEqual(expected);
    });

    http.expectOne('http://test/patients').flush([dto]);
  });
});
```

### 11.3 Component Tests with Angular Testing Library

```ts
// src/features/patients/patient-card/patient-card.spec.ts
import { render, screen } from '@testing-library/angular';
import { userEvent } from '@testing-library/user-event';
import { PatientCard } from './patient-card';
import { PatientApi } from '../patient.service';
import { buildPatient } from '../../../test/factories/patient.factory';

describe('PatientCard', () => {
  it('renders patient name', async () => {
    const patient = buildPatient({ firstName: 'Jane', lastName: 'Doe' });
    const mockService = { getById: jest.fn(() => of(patient)) };

    await render(PatientCard, {
      inputs: { patientId: patient.id },
      providers: [{ provide: PatientApi, useValue: mockService }],
    });

    expect(screen.getByText('Jane Doe')).toBeTruthy();
  });

  it('emits patientSaved when Save is clicked', async () => {
    const patient = buildPatient();
    const mockService = {
      getById: jest.fn(() => of(patient)),
      update: jest.fn(() => of(patient)),
    };
    const savedSpy = jest.fn();

    await render(PatientCard, {
      inputs: { patientId: patient.id },
      on: { patientSaved: savedSpy },
      providers: [{ provide: PatientApi, useValue: mockService }],
    });

    await userEvent.click(screen.getByRole('button', { name: /save/i }));
    expect(savedSpy).toHaveBeenCalledWith(patient);
  });
});
```

### 11.4 Test Factories

Never hardcode raw objects in tests. Factories make tests resilient to model changes.

```ts
// test/factories/patient.factory.ts
import { Patient, PatientDto } from '../../src/features/patients/patient.model';

let idCounter = 0;
const nextId = () => `patient-${++idCounter}`;

export function buildPatient(overrides: Partial<Patient> = {}): Patient {
  return {
    id: nextId(),
    firstName: 'John',
    lastName: 'Smith',
    dateOfBirth: '1985-03-15',
    email: 'john.smith@example.com',
    status: 'active',
    ...overrides,
  };
}

export function buildPatientDto(
  overrides: Partial<PatientDto> = {},
): PatientDto {
  const id = nextId();
  return {
    id,
    first_name: 'John',
    last_name: 'Smith',
    date_of_birth: '1985-03-15',
    email: 'john.smith@example.com',
    status: 'active',
    ...overrides,
  };
}
```

### 11.5 Testing Anti-patterns

| Anti-pattern                                      | Problem                           | Fix                                                  |
| ------------------------------------------------- | --------------------------------- | ---------------------------------------------------- |
| Testing implementation details (private methods)  | Couples tests to internals        | Test through public/template API                     |
| `NO_ERRORS_SCHEMA` in all tests                   | Silently swallows missing imports | Properly import or stub dependencies                 |
| Asserting only that a method was called           | Doesn't verify correct behaviour  | Also assert on the resulting state or output         |
| Shared mutable state between tests                | Flaky, ordering-dependent         | Reset with `beforeEach`                              |
| No `async`/`await` or `fakeAsync` for async tests | Race conditions, false passes     | Wrap async tests correctly                           |
| Skipped tests left in codebase                    | Dead weight, erodes coverage      | Fix or delete; never commit `.skip` without a ticket |

---

## 13. Performance

### Why this matters

Angular's default change detection visits every component on every event. Signals and `OnPush` cut this to only components whose signal dependencies changed. Applied consistently, this is the difference between smooth and janky on complex UIs.

### 12.1 `OnPush` + Signals — The Default Stack

```ts
// Every new component: OnPush + signals
@Component({
  changeDetection: ChangeDetectionStrategy.OnPush,
})
export class PatientList {
  // Signals drive change detection automatically — OnPush never blocks updates
  readonly patients = signal<Patient[]>([]);
}
```

`OnPush` with signals is safe: Angular knows exactly which signals were read during rendering and re-renders only when those signals change.

### 12.2 Lazy Load Every Feature

```ts
// ✅ Every feature route uses loadComponent or loadChildren
{
  path: 'patients',
  loadChildren: () => import('./features/patients/patients.routes').then(m => m.patientsRoutes),
}

// ❌ Eager import — bundles the entire feature into the initial chunk
import { PatientsComponent } from './features/patients/patients';
{ path: 'patients', component: PatientsComponent }
```

### 12.3 `@defer` for Below-the-Fold Content

Angular 17+ `@defer` allows rendering heavy components only when they enter the viewport.

```html
<!-- Heavy chart component — load only when it scrolls into view -->
@defer (on viewport) {
<oh-health-trend-chart [patientId]="patientId()" />
} @placeholder {
<div class="chart-skeleton"></div>
} @loading (minimum 200ms) {
<oh-spinner />
}
```

### 12.4 Track by Stable ID in `@for`

```html
<!-- ✅ Tracks by unique ID — Angular reuses DOM nodes for unchanged items -->
@for (patient of patients(); track patient.id) {
<oh-patient-card [patientId]="patient.id" />
}

<!-- ❌ Track by index — DOM fully reconstructed when list is reordered -->
@for (patient of patients(); track $index) { ... }
```

### 12.5 Avoid Function Calls in Templates

Every function call in a template binding is re-evaluated on every change detection run — even with `OnPush`.

```html
<!-- ❌ fullName() is a plain method — called on every CD cycle -->
<p>{{ getFullName(patient()) }}</p>

<!-- ✅ computed() — cached, evaluated only when dependencies change -->
<p>{{ fullName() }}</p>
```

```ts
protected fullName = computed(() => {
  const p = this.patient();
  return `${p.firstName} ${p.lastName}`;
});
```

### 12.6 `image` Optimisation

Use Angular's `NgOptimizedImage` directive for all `<img>` tags. It handles lazy loading, priority hints, and correct `srcset` generation automatically.

```html
<!-- ✅ -->
<img
  ngSrc="assets/patient-avatar.png"
  width="64"
  height="64"
  alt="Patient avatar"
/>

<!-- ❌ -->
<img src="assets/patient-avatar.png" />
```

```ts
@Component({
  imports: [NgOptimizedImage],
  ...
})
```

### 12.7 Performance Anti-patterns

| Anti-pattern                                          | Impact                                 | Fix                                |
| ----------------------------------------------------- | -------------------------------------- | ---------------------------------- |
| Default change detection on all components            | Checks entire tree on every event      | `OnPush` everywhere                |
| Eager-loaded feature modules                          | Large initial bundle, slow first paint | `loadChildren` / `loadComponent`   |
| No `track` in `@for`                                  | Full DOM re-render on list change      | `track item.id`                    |
| Function calls in template bindings                   | Re-evaluated every CD cycle            | `computed()` signal                |
| Subscribing to the same Observable in multiple places | Multiple HTTP requests                 | `toSignal()` with `shareReplay(1)` |
| `ngStyle` / `ngClass`                                 | Higher overhead than native bindings   | `[class.name]` / `[style.prop]`    |
| Unoptimised images                                    | Slow LCP, no lazy loading              | `NgOptimizedImage`                 |

---

## 14. CI/CD & Toolchain

### Why this matters

Automated checks make the main branch releasable at any time. A consistent toolchain prevents "works on my machine" and style debates.

### 13.1 Toolchain

| Tool                       | Purpose                         | Config                    |
| -------------------------- | ------------------------------- | ------------------------- |
| Angular CLI                | Scaffolding, build, serve, test | `angular.json`            |
| TypeScript                 | Type checking                   | `tsconfig.json`           |
| ESLint + `@angular-eslint` | Linting Angular-specific rules  | `.eslintrc.json`          |
| Prettier                   | Formatting                      | `.prettierrc`             |
| Vitest                     | Unit and component tests        | `vitest.config.ts`        |
| Playwright                 | E2E tests                       | `playwright.config.ts`    |
| Husky + lint-staged        | Pre-commit hooks                | `.husky/`, `package.json` |

### 13.2 ESLint Config

```json
// .eslintrc.json
{
  "root": true,
  "overrides": [
    {
      "files": ["*.ts"],
      "extends": [
        "eslint:recommended",
        "plugin:@typescript-eslint/recommended",
        "plugin:@typescript-eslint/recommended-requiring-type-checking",
        "plugin:@angular-eslint/recommended",
        "plugin:@angular-eslint/template/process-inline-templates"
      ],
      "rules": {
        "@angular-eslint/component-selector": [
          "error",
          { "type": "element", "prefix": "oh", "style": "kebab-case" }
        ],
        "@angular-eslint/directive-selector": [
          "error",
          { "type": "attribute", "prefix": "oh", "style": "camelCase" }
        ],
        "@typescript-eslint/no-explicit-any": "error",
        "@typescript-eslint/no-floating-promises": "error",
        "no-console": ["error", { "allow": ["error"] }]
      }
    },
    {
      "files": ["*.html"],
      "extends": [
        "plugin:@angular-eslint/template/recommended",
        "plugin:@angular-eslint/template/accessibility"
      ]
    }
  ]
}
```

### 13.3 Git Hooks

```json
// package.json
{
  "lint-staged": {
    "src/**/*.ts": ["eslint --max-warnings 0 --fix", "prettier --write"],
    "src/**/*.html": ["eslint --max-warnings 0"],
    "src/styles.css": ["prettier --write"]
  }
}
```

```bash
# .husky/pre-commit
npx lint-staged

# .husky/pre-push
npm run type-check && npm run test -- --watch=false --browsers=ChromeHeadless
```

### 13.4 GitHub Actions Workflow

```yaml
# .github/workflows/ci.yml
name: CI

on:
  push:
    branches: [main, develop]
  pull_request:
    branches: [main]

jobs:
  lint-and-type-check:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with: { node-version: '22', cache: npm }
      - run: npm ci
      - run: npm run lint
      - run: npm run type-check

  unit-tests:
    needs: lint-and-type-check
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with: { node-version: '22', cache: npm }
      - run: npm ci
      - run: npm run test -- --watch=false --browsers=ChromeHeadless --code-coverage
      - uses: actions/upload-artifact@v4
        with: { name: coverage, path: coverage/ }

  build:
    needs: unit-tests
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with: { node-version: '22', cache: npm }
      - run: npm ci
      - run: npm run build -- --configuration production
      - uses: actions/upload-artifact@v4
        with: { name: dist, path: dist/ }

  e2e:
    needs: build
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with: { node-version: '22', cache: npm }
      - run: npm ci
      - run: npx playwright install --with-deps chromium
      - run: npm run e2e
      - uses: actions/upload-artifact@v4
        if: failure()
        with: { name: playwright-report, path: playwright-report/ }
```

### 13.5 Build Optimisation

```json
// angular.json — production build configuration
{
  "configurations": {
    "production": {
      "budgets": [
        { "type": "initial", "maximumWarning": "500kB", "maximumError": "1MB" },
        {
          "type": "anyComponentStyle",
          "maximumWarning": "4kB",
          "maximumError": "8kB"
        }
      ],
      "outputHashing": "all",
      "optimization": true,
      "sourceMap": false,
      "namedChunks": false,
      "aot": true,
      "buildOptimizer": true
    }
  }
}
```

**Enforce bundle budgets** — the `maximumError` threshold breaks the build if exceeded, preventing accidental bundle bloat from reaching production.

### 13.6 Deployment Checklist

Before every production deployment:

- [ ] All CI stages green on the commit being deployed
- [ ] Bundle size within budget thresholds (`ng build --configuration production`)
- [ ] Environment variables set correctly for production
- [ ] CSP headers configured on the web server
- [ ] `robots.txt` and `sitemap.xml` up to date (if public-facing)
- [ ] No `console.log` / `debugger` statements in production code
- [ ] Auth token expiry and refresh logic tested
- [ ] Rollback plan: previous `dist/` artifact retained

---
