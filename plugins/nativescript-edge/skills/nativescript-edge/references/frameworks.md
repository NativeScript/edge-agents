# Framework rules for phone projects

These add to the rules in the skill; where they differ, these win. Find the project's framework and read that section; a project with none of these is NativeScript core with XML views or code-built views.

## Vue

- Vue projects (nativescript-vue, imported as 'nativescript-vue' or 'vue') compile .vue single-file components at the edge: main.ts returns createApp(App).mount().$el.nativeView.
- Templates use NativeScript elements (Frame, Page, StackLayout, Label, Button with @tap), not HTML.
- A component's `<style>` blocks apply app-wide; scoped is ignored.

## React

- React projects (@nativescript-community/react on dominative) use .tsx with the automatic JSX runtime: lowercase NativeScript elements (`<page>`, `<gridlayout>`, `<label text=...>`), className, onTap. main.ts renders into document.createElement('frame') from 'dominative' and returns the frame; a `<page>` rendered into it is navigated to.

## Solid

- Solid projects (any file importing 'solid-js') are Solid 2 and compile .tsx with its universal renderer bound to @nativescript-community/solid-js: same lowercase elements, class, and events as on:tap (never onTap). main.ts: render(App, frame).
- Solid 2 is not 1.x: createEffect(compute, apply) takes two functions; onMount is onSettled; stores come from 'solid-js' (no 'solid-js/store'); Loading, Errored and `<For keyed={false}>` replace Suspense, ErrorBoundary and Index; refs replace use: directives.
- A signal read right after its setter still returns the old value until the update flushes (flush() applies it now).
- Write signals in handlers or onSettled, not in a component body or memo.

## Svelte

- Svelte projects are Svelte 4 with @nativescript-community/svelte-native: camelCase elements (`<stackLayout>`), on:tap, `<script lang="ts">` (use 'import type' for type-only imports). main.ts navigates a detached frame to the root page.
- `<style>` is scoped the Svelte way.

## Angular

- Angular projects are standalone components compiled just in time on the device, zoneless (signals): main.ts awaits bootstrapApplication(AppComponent, { providers: [provideZonelessChangeDetection()] }), takes the root `<Page>` from (app.injector.get(APP_ROOT_VIEW) as AppHostView).ngAppRoot and returns a Frame navigated to it. templateUrl is inlined at the edge; styleUrls are dropped because every .css under app/ already applies app-wide.
- Import NativeScriptCommonModule and use NO_ERRORS_SCHEMA.

## TanStack

- TanStack projects (@tanstack/react-router) run one route tree in a browser and on phones.
- Each app/routes/*.tsx exports a Route (createRoute, or createRootRoute in __root.tsx) that app/routeTree.ts adds to the tree; route files can't have $ in their names.
- On phones every route is a native page on a native stack: its header comes from the route's native option ({ title }), not from markup.
- Newer projects have app/native/tabs.tsx: a native tab bar with a router and a stack for each tab (TABS lists them; the browser's nav is in routes/__root.tsx, so change both), and app/native/header.tsx for header buttons.
- Screens are HTML elements (div, h1, p, span, input) with className and onClick; phones render them through MasonKit, whose CSS has px, flexbox and grid, and only a `<div>` scrolls (wrap content in components/Screen).
- Link with components/AppLink or useNavigate.
- Branch on isNative or platform from app/platform.ts, and import @nativescript/core or call native APIs only on the native side; app/web/ is the browser's entry and app/native/ the phones'.
- A browser joins as a device of platform web (the IDE's Device pane runs one): check a change there and on a phone.
- Its `viewTree` is the DOM.
