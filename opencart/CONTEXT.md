# OpenCart 5.0.0.0 Alpha — Shared BA Context

## Repo layout
- Base: `/home/ubuntu/projects/ECOMMERCE/opencart/upload`
- `catalog/` — storefront (controller, model, view, language)
- `admin/` — back-office (controller, model, view, language)
- `extension/opencart/` — core extensions (payment, shipping, total, module, feed, etc.)
- `system/` — engine + library + helper + config
- `install/` — web installer + seed SQL (`opencart-en-gb.sql`)
- `assets/` — JS framework + vendor libs

## Core engine (already analyzed — do not re-derive, just use)
- `system/framework.php` boots: Autoloader → Registry → Config → Log → Error/Exception handlers → Event → Factory → Loader → Request → Response → DB → Session → Cache → Template → Language → URL → Document → pre-actions → route dispatch loop → output.
- Routing: `route` query param like `product/product` or `checkout/cart.add`. `Action` parses `controller.method` (default method `index`). Dispatch loop in `framework.php` allows a controller to return another `Action` (redirect/chaining).
- `Loader` provides `controller()`, `model()`, `view()`, `language()`, `library()`, `config()`, `helper()`, `callback()`.
- Models are proxied: every public method wrapped so `model/<route>/before` and `model/<route>/after` events fire.
- `Controller`/`Model` expose registry services via `__get` (magic): `$this->db`, `$this->config`, `$this->session`, `$this->customer`, `$this->cart`, `$this->tax`, `$this->currency`, `$this->request`, `$this->response`, `$this->url`, `$this->document`, `$this->language`, `$this->load`, `$this->event`, `$this->cache`, `$this->log`.
- Responses: HTML via `$this->response->setOutput($this->load->view('route', $data))`; JSON via `$this->response->setOutput(json_encode([...]))`; redirect via `$this->response->redirect($this->url->link(...))`.
- Error convention: controllers return `['error' => 'text']` arrays for JSON endpoints; `$this->session->data['error']` for flash messages.

## Pre-actions (catalog) — run in order before route
`startup/setting` → `startup/language` → `startup/session` → `startup/customer` → `startup/currency` → `startup/tax` → `startup/application` → `startup/extension` → `startup/startup` → `startup/error` → `startup/event` → `startup/maintenance` → `startup/authorize`

## Pre-actions (admin)
`startup/setting` → `startup/session` → `startup/language` → `startup/application` → `startup/extension` → `startup/startup` → `startup/error` → `startup/event` → `startup/cli` → `startup/task` → `startup/login` → `startup/authorize` → `startup/permission`

## Event triggers used by the framework
`controller/<route>/before`, `controller/<route>/after`, `model/<route>/before`, `model/<route>/after`, `view/<route>/before`, `view/<route>/after`, `language/<route>/before`, `language/<route>/after`, `config/<route>/before`, `config/<route>/after`

## Database
- 159 tables, 930 columns. Full machine-readable schema: `.ba/db_schema.json`
- Prefix `oc_` (configurable). All tables use `store_id` scoping where applicable.
- Multi-store: every storefront query filters `store_id = config_store_id`.
- Multi-language: description tables have `(entity_id, language_id)` PK.

## Conventions for your BA output
Write in Vietnamese. For every domain produce:
1. **Actors & entry points** — routes, HTTP methods, auth requirement.
2. **Use cases** — ID, name, preconditions, main flow (numbered), alternate/exception flows, postconditions.
3. **Business rules** — exact validation regex, limits, formulas, constants. Quote the code line/file when the rule is non-obvious.
4. **State machines** — order/subscription/return statuses, transitions, who can trigger.
5. **Data model touched** — table + key fields + why.
6. **Sequence diagrams** — Mermaid `sequenceDiagram` for the main flows.
7. **Flowcharts** — Mermaid `flowchart TD` for decision-heavy logic.
8. **Edge cases & error handling** — exact error messages/keys.
9. **Events & extension points** — event triggers, extension hooks.
10. **Open questions / ambiguities** — anything the code does not make clear.

Be exhaustive and precise. A coding agent will rebuild this in another language from your spec alone — it must not need to read the PHP.
