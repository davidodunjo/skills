# React project structure

I want to learn the layout of one feature and know where to find things in every other feature. Organize by feature first, then by responsibility. Create folders as the work requires them.

## Routes and features

Start with one feature per route under `src/features/`. Keep the route file thin. It owns URL parameters, access checks, loading and the choice of view. Keep the implementation in the feature. A list and its detail route can share a feature when they work with the same concepts.

```text
src/
├── components/
│   ├── PageTitle.tsx
│   └── data-table/
│       ├── DataTable.tsx
│       └── DataTableToolbar.tsx
├── features/
│   └── contacts/
└── routes/
    ├── __root.tsx
    ├── _public/
    │   ├── route.tsx
    │   └── sign-in.tsx
    └── _protected/
        ├── route.tsx
        └── contacts/
            ├── index.tsx
            └── $contactId.tsx
```

Use layouts such as `_protected/` when routes share a gate. Follow the router's file conventions. Introduce a shared abstraction only when a second use reveals what belongs together.

## Inside a feature

```text
contacts/
├── components/
│   ├── views/
│   │   ├── ContactsView.tsx
│   │   └── ContactView.tsx
│   ├── ui/
│   │   ├── ContactsHeader.tsx
│   │   └── contacts-list/
│   │       ├── ContactsList.tsx
│   │       └── ContactListItem.tsx
│   └── forms/
│       ├── ContactForm.tsx
│       └── email-selector/
│           ├── ContactEmailSelector.tsx
│           └── EmailInput.tsx
├── contexts/
│   └── contacts-context/
│       ├── ContactsContext.ts
│       └── ContactsProvider.tsx
├── data/
│   ├── queries/
│   │   ├── getContact.ts
│   │   └── getContacts.ts
│   ├── mutations/
│   │   ├── createContact.ts
│   │   ├── updateContact.ts
│   │   └── deleteContact.ts
│   ├── schemas/
│   │   └── contactSchema.ts
│   └── types/
│       └── Contact.ts
├── hooks/
│   └── useFilteredContacts.ts
└── lib/
    └── contactLabels.ts
```

Use `views/` for what routes render, `ui/` for the pieces that make up those views and `forms/` for forms and their inputs. Nest private children with their parent. Keep nesting as specific as ownership warrants. Moving a list from a sidebar to a dialog should leave its files in place.

When another component needs a private child, move it to the nearest folder both owners share. Keep shared feature logic in subject-specific modules under `lib/` and UI-only types in the feature's `types/`.

## Data access

Group operations by responsibility. Give each independently useful operation its own file. Put reads in `data/queries/` and writes in `data/mutations/`. Put a hook that paginates remote results in `data/queries/usePaginatedContacts.ts`. A hook that filters loaded contacts belongs in `hooks/useFilteredContacts.ts`.

Let the data source determine which files earn their place.

- REST operations use the project's HTTP client. Keep validation schemas in `data/schemas/` and hand-written transport types in `data/types/`. Infer types from schemas where possible.
- GraphQL operations follow the same read and write split. Keep reusable fragments in `data/fragments/`. Leave generated types with the generator.
- With Convex or another typed client, use generated operations directly. Add files for behaviour such as optimistic updates or query composition. Omit `data/` if every file would merely forward a call.

## Shared code and names

Keep dependencies between features explicit. Extract genuinely shared code into the appropriate folder under `src/` instead of importing another feature's internals. Keep `src/components/` flat except for components with private children and design-system conventions. Store navigation, theme and settings in typed modules under `src/configs/`.

Use kebab-case for folders, PascalCase for components, providers and named type files, and camelCase for other modules. Name hooks for their result or action, such as `useContact` or `useCreateContact`. Reserve `.tsx` for files containing JSX. Avoid automatic barrel files.

## TanStack Router

For file-based routing, reserve these folder names inside the routes directory. Merge the pattern into the app's `tsr.config.json`, preserving existing exclusions and unrelated settings. Avoid leading hyphens on folder names.

```json
{
  "routeFileIgnorePattern": "^(api|components|configs|contexts|data|dialogs|drawers|forms|fragments|hooks|lib|models|mutations|queries|schemas|services|tabs|types|ui|views)$"
}
```

Check for an inline plugin override. Keep one source of truth where possible. The pattern applies at every depth inside the routes directory. For a real URL segment named `forms`, use `forms.tsx` instead of a `forms/` directory. Check existing routes for collisions before applying the pattern. Regenerate the route tree and verify that all intended routes remain reachable.
