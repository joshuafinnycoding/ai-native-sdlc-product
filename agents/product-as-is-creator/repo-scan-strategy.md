# Repo Scan Strategy

How to efficiently scan a code repository of any size, detect its framework, and discover the product's feature surface.

---

## 1. Exclusion Patterns

Always exclude these directories from scanning. They contain vendored, generated, or build output files that pollute the census.

```
node_modules/    .git/           build/          dist/
Pods/            .gradle/        DerivedData/    __pycache__/
vendor/          .next/          .nuxt/          .svelte-kit/
coverage/        .turbo/         .cache/         target/
bin/             obj/            out/            .dart_tool/
.pub-cache/      android/app/build/    ios/Pods/
```

Also exclude:
- Files with extensions: `.lock`, `.sum`, `.resolved`, `.min.js`, `.map`, `.d.ts`
- Files larger than 500KB (likely generated or bundled)
- Directories named `generated`, `auto-generated`, `__generated__`

---

## 2. Framework Detection Matrix

Check these files in order. The first match determines the primary framework. A repo may have multiple frameworks — detect all.

### JavaScript / TypeScript Ecosystem

| Indicator File | Framework | Confirming Evidence |
|----------------|-----------|---------------------|
| `next.config.js` or `next.config.mjs` or `next.config.ts` | **Next.js** | `pages/` or `app/` directory, `@next/*` deps |
| `nuxt.config.js` or `nuxt.config.ts` | **Nuxt** | `.nuxt/`, `@nuxt/*` deps |
| `angular.json` | **Angular** | `src/app/`, `@angular/*` deps |
| `svelte.config.js` | **SvelteKit** | `src/routes/`, `@sveltejs/*` deps |
| `vite.config.ts` with `@vitejs/plugin-react` | **React + Vite** | `src/` with `.tsx`/`.jsx` |
| `vite.config.ts` with `@vitejs/plugin-vue` | **Vue + Vite** | `.vue` files |
| `gatsby-config.js` | **Gatsby** | `src/pages/`, `gatsby-*` deps |
| `remix.config.js` or `@remix-run/*` in deps | **Remix** | `app/routes/` |
| `package.json` with `react` dep + `src/` | **React (CRA or custom)** | `react-scripts` or custom webpack |
| `package.json` with `vue` dep | **Vue (CLI or custom)** | `vue-cli-service` or `@vue/cli-*` |
| `package.json` with `express` or `fastify` or `koa` | **Node.js Backend** | `routes/`, `controllers/`, `middleware/` |

### Mobile Native

| Indicator File | Framework | Confirming Evidence |
|----------------|-----------|---------------------|
| `*.xcworkspace` or `*.xcodeproj` | **iOS (Swift/ObjC)** | `.swift` files, `AppDelegate`, `Info.plist` |
| `Podfile` | **iOS with CocoaPods** | `Pods/` directory |
| `build.gradle.kts` or `build.gradle` (app module) | **Android (Kotlin/Java)** | `src/main/java/` or `src/main/kotlin/`, `AndroidManifest.xml` |
| `pubspec.yaml` | **Flutter** | `lib/`, `.dart` files |
| `react-native.config.js` or `@react-native/*` deps | **React Native** | `android/`, `ios/`, `.tsx`/`.jsx` with RN imports |

### Backend / Other

| Indicator File | Framework | Confirming Evidence |
|----------------|-----------|---------------------|
| `requirements.txt` or `pyproject.toml` | **Python** | Check for Django (`manage.py`), Flask (`app.py`), FastAPI |
| `go.mod` | **Go** | `main.go`, `cmd/`, `internal/` |
| `Cargo.toml` | **Rust** | `src/main.rs`, `src/lib.rs` |
| `Gemfile` | **Ruby** | Check for Rails (`config/routes.rb`), Sinatra |
| `*.csproj` or `*.sln` | **.NET** | `Program.cs`, `Startup.cs`, `Controllers/` |

### Embedded / Constrained

| Indicator File | Framework | Confirming Evidence |
|----------------|-----------|---------------------|
| `CMakeLists.txt` | **C/C++ (CMake)** | `.c`, `.cpp`, `.h` files |
| Feature-phone web manifest (`manifest.webapp`) | **Feature-phone (HTML5)** | HTML/CSS/JS with platform web APIs |

---

## 3. Feature Discovery by Repo Size

The goal of scanning is to discover what features the product has. You are not cataloguing code — you are understanding what a user can do.

### Small-Medium (under 500 source files)

Read broadly. You can afford to scan most files.

1. Read all route/page/screen definitions
2. Read all navigation/menu configurations
3. Read all config/constants files (for feature flags, content types, UI strings)
4. Skim component directories for feature patterns

### Large (500–2,000 source files)

Be selective. Focus on files that reveal the feature surface.

1. **Must read:** Entry points, route definitions, navigation configs, constants/config files, string resources, feature flag configs
2. **Skim:** Component directories (read index/barrel files, infer from naming)
3. **Sample:** Read 2-3 representative feature modules to understand the pattern, then apply naming-based discovery for the rest
4. **Skip:** Test files, storybook files, mock data, utility/helper files

### Monorepo / Very Large (2,000+ source files)

Use the tiered approach from the SKILL.md.

**Monorepo package detection:**
```bash
# Detect workspace packages
cat <repo>/package.json | grep -A 20 '"workspaces"'
# Or for Gradle
find <repo> -name "settings.gradle*" -exec grep "include" {} \;
```

**Smart file prioritization — read these first:**

Priority 1 (information-dense for feature discovery):
- `**/routes.*`, `**/router.*`, `**/navigation.*`
- `**/constants.*`, `**/config.*`
- `**/manifest.*`, `**/Info.plist`, `**/AndroidManifest.xml`
- `**/package.json`, `**/build.gradle*`, `**/Podfile`
- `**/middleware.*` (for web apps — reveals auth gates, feature gates)
- `**/App.*`, `**/index.*`, `**/main.*` (entry points)
- `**/_app.*`, `**/layout.*` (framework-specific entry points)
- `**/feature-flags.*`, `**/remote-config.*`, `**/toggles.*`
- `**/strings.xml`, `**/Localizable.strings`, localization files

Priority 2 (reveals feature boundaries):
- `pages/` or `app/` directory listings (each file = a screen = a feature)
- `components/` directory listing (each top-level directory = a feature area)
- `features/` or `modules/` directory listing
- Navigation stack/tab definitions

Priority 3 (for understanding complex features):
- Individual screen/page implementation files
- Auth, payment, search, and any core-capability modules (these are always complex)

---

## 4. Architecture Pattern Recognition

Understanding the architecture helps you trace user flows in Phase 3. Knowing the pattern tells you where to look for each layer of a journey.

### Common Patterns

| Evidence | Pattern | Flow to trace |
|----------|---------|---------------|
| `ViewModel` + `Repository` + `UseCase` directories | Clean Architecture / MVVM | User → View → ViewModel → UseCase → Repository → API |
| `Controller` + `Service` + `Model` directories | MVC | User → Controller → Service → API |
| `pages/` with co-located data fetching | File-based routing (Next.js, Nuxt) | User → Page → getServerSideProps/loader → API |
| `routes/` + `controllers/` + `middleware/` | Backend MVC | Request → Middleware → Controller → Service → DB |
| `Reducer` + `Action` + `Store` files | Redux/Flux | User action → Dispatch → Reducer → Store → Re-render |
| `BLoC` / `Cubit` files | Flutter BLoC | User event → BLoC → State → Widget rebuild |

### Why This Matters

When generating user journeys, the architecture pattern tells you:
- How many hops exist between a user action and an API call
- Where branching logic lives (ViewModel? Middleware? Controller?)
- Where error handling happens
- Where loading/empty states are managed

You don't expose any of this in the output document — but you need it to trace accurate flows.

---

## 5. Feature Surface Signals

Quick heuristics for identifying features from code structure without reading implementation files.

### Screen = Feature Signal

| Structure Pattern | Meaning |
|-------------------|---------|
| File in `pages/` directory | A user-accessible screen (web) |
| File in `screens/` or `views/` directory | A user-accessible screen (mobile) |
| Entry in navigation config / tab bar | A primary feature |
| Deep link handler | A feature important enough to have external entry |
| Route with auth guard / entitlement check | A gated feature (paid or logged-in only) |

### Component = Feature Signal

| Structure Pattern | Meaning |
|-------------------|---------|
| `Search` directory | Search feature (likely with autocomplete, filters, results) |
| `Auth` / `Login` directory | Authentication feature (login, signup, guest, verification code) |
| `List` / `Feed` / `Grid` components | Browsing/discovery surfaces |
| `Card` / `Item` component variants | Multiple item types the product handles |
| `Subscription` / `Payment` directory | Payment/monetization feature |
| `Settings` / `Preferences` directory | User configuration features |
| `Notification` directory | Push notification features |
| `<Core feature>` directory | A primary capability with its own sub-features (controls, states, variants) |

### Config = Feature Signal

| Config Pattern | Meaning |
|----------------|---------|
| Feature flag with a name | A toggleable feature (may or may not be active) |
| Multiple environment URLs | Multi-environment deployment (not a user feature, but context) |
| Language/locale definitions | Multi-language support feature |
| Item/category type enums | The categories or verticals the product supports |
| Tab/navigation config arrays | Primary navigation structure |