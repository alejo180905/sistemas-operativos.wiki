# Deliverable No. 2

## 1. Team and Roles

**Project name:** Safety Rental

| Role | Member | Main responsibility |
|---|---|---|
| Main Architect | Isabella Ocampo Sánchez | GitHub, planning, coordination, review, README, Docker, GCP and delivery |
| D1 – Usability Developer / Architect | Isabella Cadavid Posada | Interface, forms, languages and usability follow-up |
| D2 – Backend Developer | Wendy Vanessa Atehortúa | MVC, domain logic, dependency inversion, unit tests and class diagram |
| D3 – Integrations Developer | Alejandro Correa | Public API, partner API consumption, Google Routes integration and architecture diagram |

---

## 2. Corrections from Deliverable 1

**Falta:** cruzar esta tabla con el texto exacto del profesor y pegar el PR o el commit de cada fila.

| # | Correction requested by the instructor | Status | Responsible | Evidence (PR / commit) |
|---|---|---|---|---|
| 1 | Standardize the shared layout and navigation | ✅ Done | Isabella Cadavid Posada | **Falta:** enlace |
| 2 | Improve forms, validation feedback, and keep non-sensitive input | ✅ Done | Isabella Cadavid Posada | **Falta:** enlace |
| 3 | Expand and organize the interface translations | ✅ Done | Isabella Cadavid Posada | **Falta:** enlace |
| 4 | Group administrator routes under shared middleware | ⏳ Pending confirmation | Isabella Ocampo Sánchez / Wendy Vanessa Atehortúa | **Falta:** enlace |
| 5 | Render vehicle images through one shared component | ✅ Done | Isabella Cadavid Posada / Wendy Vanessa Atehortúa | **Falta:** enlace |
| 6 | Review user ID getters and centralized reservation code generation | ⏳ Pending confirmation | Wendy Vanessa Atehortúa | **Falta:** enlace |
| 7 | Remove or integrate unused utilities | ⏳ Pending | Wendy Vanessa Atehortúa | **Falta:** enlace |
| 8 | Update the diagrams so they match the code and the external communication | ⏳ Pending | Wendy Vanessa Atehortúa / Alejandro Correa | **Falta:** diagramas de las secciones 3 y 4 |

---

## 3. Updated Class Diagram

**Link:** **Falta:** enlace del diagrama de clases.

**Falta:** pegar aquí la imagen final del diagrama de clases.

<img width="1432" height="1124" alt="Class Diagram v2" src="" />

### Class Diagram Description

The diagram shows the Safety Rental MVC: six Eloquent models, controllers split into User, Admin, Authentication and Api, form requests, two policies, two HTTP clients, the public JSON resource, the shared image component, and the report interface with its PDF and Excel implementations. External calls live in `app/Http/Clients/`. There is no `app/Services/` layer.

### Main Classes

#### Models

- **User:** authentication identity, profile data and the customer's reservations. `app/Models/User.php`
- **Car:** rentable vehicle, its category, branch, reservations and availability for the public feed. `app/Models/Car.php`
- **Category:** classification, make, model and type. `app/Models/Category.php`
- **Location:** branch name, address, city, contact information, vehicles and reservations. `app/Models/Location.php`
- **Reservation:** dates, state, code, customer, vehicle, branch and payments. `app/Models/Reservation.php`
- **Payment:** simulated payment linked to a reservation. `app/Models/Payment.php`

#### Controllers

- **User:** `CatalogController`, `HomeController`, `LocaleController`, `LocationController`, `PartnerController`, `PaymentController`, `PickupRouteController`, `ProfileController`, `ReceiptController`, `ReservationController`, `VehicleController`, `WelcomeController`
- **Admin:** `CarController`, `CarRankingController`, `CategoryController`, `DashboardController`, `LocationController`, `MetricsController`, `PaymentController`, `ReservationController`, `UserController`
- **Authentication:** `ForgotPasswordController`, `LoginController`, `RegisterController`, `ResetPasswordController`, `VerificationController`
- **Api:** `VehicleApiController`

#### HTTP clients, resources and presentation

- **PartnerApiClient:** reads and validates the partner API. `app/Http/Clients/PartnerApiClient.php`
- **GoogleMapsRoutesClient:** calls Google Routes and reads distance, duration and instructions. `app/Http/Clients/GoogleMapsRoutesClient.php`
- **VehicleResource:** builds the public JSON contract. `app/Http/Resources/VehicleResource.php`
- **CarImage** and **ImageUrlResolver:** shared vehicle image. `app/View/Components/CarImage.php`, `app/Utils/ImageUrlResolver.php`
- **ReservationPolicy** and **PaymentPolicy:** access rules for reservations and payments.

#### Interfaces and Implementations (Dependency Inversion)

- **ReportGenerator** → **PdfReportGenerator**, **ExcelReportGenerator**
- The binding is in `app/Providers/AppServiceProvider.php`
- `Admin\ReservationController` receives `ReportGenerator` and does not construct a concrete generator

### Relationships Between Classes

- **User ↔ Reservation:** one to many. A reservation belongs to one user.
- **Category ↔ Car:** one to many. A car belongs to one category.
- **Location ↔ Car** and **Location ↔ Reservation:** one to many.
- **Car ↔ Reservation:** one to many.
- **Reservation ↔ Payment:** a reservation has a selected payment and a payment history. Payment belongs to Reservation. The schema uses both `payment_id` and `reservation_id`.
- **ReportGenerator ← PdfReportGenerator** and **ExcelReportGenerator:** implements.
- **PartnerController → PartnerApiClient** and **PickupRouteController → GoogleMapsRoutesClient:** the controllers use the HTTP clients.

### Changes from Deliverable 1

- Report generation goes through `ReportGenerator`, with PDF and Excel implementations.
- The public API adds `VehicleApiController` and `VehicleResource`.
- Partner data and driving routes add `PartnerApiClient`, `GoogleMapsRoutesClient` and their controllers.
- Policies and the shared `CarImage` component are part of the diagram.
- Utilities with no caller are not drawn as active dependencies.

---

## 4. Updated Architecture Diagram

**Link:** **Falta:** enlace del diagrama de arquitectura.

**Falta:** pegar aquí la imagen final del diagrama de arquitectura. Debe mostrar cómo el otro equipo llama a Safety Rental y cómo Safety Rental llama al equipo 05 y a Google.

<img width="800" height="750" alt="Architecture Diagram v2" src="" />

### Architecture Diagram Description

Safety Rental is a Laravel MVC application. The browser receives Blade HTML. Another team calls the public JSON catalog. The server calls Team 05 and the Google Maps Routes API through HTTP clients. Eloquent persists to MySQL or MariaDB. The target deployment is GitHub, GitHub Actions, Docker Hub, Watchtower and a container on a GCP virtual machine.

### Client

The client is a desktop or mobile browser. It sends requests, shows HTML, applies CSS and runs the pickup-route script. Static files stay on the server under `public/css/`, `public/js/` and `public/images/`.

### Middleware, Routes, Controllers, Views, Models, Policies

- **Routes:** `routes/web.php`, `routes/integrations.php` and `routes/api.php`. Each route points to a controller action.
- **Middleware:** locale and role checks, plus the framework authentication and verification middleware. `app/Http/Middleware/`
- **Controllers:** orchestrate the request and return a view, a redirect, JSON or a download.
- **Validation:** form requests in `app/Http/Requests/Authentication/`, `Admin/` and `User/`.
- **Views:** Blade templates under `resources/views/`, with one shared layout.
- **Models:** Eloquent models in `app/Models/`.
- **Policies:** `ReservationPolicy` and `PaymentPolicy`.

### Services Layer

There is no `app/Services/` folder. Outbound HTTP lives in:

- `app/Http/Clients/PartnerApiClient.php`
- `app/Http/Clients/GoogleMapsRoutesClient.php`

JSON output for the public catalog is built by `app/Http/Resources/VehicleResource.php`. Reports are selected in `app/Providers/AppServiceProvider.php`.

### Persistence

Eloquent uses the configured MySQL or MariaDB connection. Migrations define the schema. Seeders and factories load development and test data.

**Falta:** confirmar el host de la base en GCP o Cloud SQL. Todavía no está verificado.

### Incoming Communication (external apps → our services)

| External consumer | Endpoint consumed | Format |
|---|---|---|
| Following team. **Falta:** número y nombre del proyecto. | `GET /api/vehiculos` | JSON |

The endpoint is implemented. Public access from the other team is still pending.

### Outgoing Communication (our app → other services)

| Service | Provider | Purpose | Where it is used |
|---|---|---|---|
| Partner API. **Falta:** URL real. | Team 05. **Falta:** nombre del proyecto. | Show the preceding team's information | `/aliados` |
| Google Maps Routes API | Google | Driving distance, duration and instructions to the pickup branch | `/catalog/{id}/pickup-route` |
| Google Maps link | Google | Open driving directions in the browser | Pickup route, location and reservation links |

The Maps link uses `https://www.google.com/maps/dir/?api=1`. It is separate from the server-side Routes call and does not expose the API key. Simulated payments are not an external payment gateway.

### Deployment Architecture

Target flow. **Falta:** comprobar que este flujo ya está funcionando.

`GitHub → GitHub Actions → Docker Hub → Watchtower → application container on a GCP VM → configured database`

### Relationships Between Layers

- **Client ↔ Server:** the browser sends an HTTP request. Laravel matches a route, applies middleware and returns HTML, JSON, a redirect or a download.
- **Controllers → clients, models and reports:** a form request validates input first. The controller then uses models, policies, an HTTP client or `ReportGenerator`.
- **Models → database:** Eloquent talks to MySQL or MariaDB. That traffic is not HTTP.
- **HTTP clients → external APIs:** `PartnerApiClient` and `GoogleMapsRoutesClient` call Team 05 and Google Routes. The public vehicle API does not use the customer authentication middleware.

---

## 5. Usability

**Usability Architect:** Isabella Cadavid Posada

**GitHub Project (usability tasks):** https://github.com/users/IsabellaCada2506/projects/1

**User stories:** US-19, US-20, US-21 and US-22.

The interface uses one layout, a dark blue header and footer, the same typography, spacing, cards, tables, buttons and an active state in the navigation.

Shared files:

- `resources/views/layouts/app.blade.php`
- `resources/views/layouts/partials/styles.blade.php`
- `resources/views/components/navigation/navbar.blade.php`
- `resources/views/components/navigation/language-selector.blade.php`
- `resources/views/components/car-image.blade.php`

### Usability Checklist

| Aspect | Verified | Notes |
|---|---|---|
| All views share the same visual structure (colors, backgrounds, fonts) | ☑ | Shared layout and presentation components. **Falta:** revisión final en la app desplegada. |
| Forms are well designed and structurally coherent | ☑ | Labels, controls, actions and errors follow the same structure. **Falta:** enviar un formulario válido y uno inválido. |
| Forms keep entered data when there are errors (`old()`; passwords and files are not repopulated) | ☑ | `old()` keeps non-sensitive values. Passwords and file inputs stay empty. **Falta:** confirmar formulario por formulario. |
| Fields use the right type (text, select, radio, textarea, date, etc.) | ☑ | Controls match the requested data. **Falta:** revisión final de los formularios. |
| Easy-access buttons (main menu, side menus, footer) | ☑ | Shared navigation by role, plus the footer. A separate side menu is not part of this delivery. |
| **Optional:** breadcrumb navigation | ☐ | Not included. |
| **Optional:** responsive (desktop and mobile) | ☑ | Desktop home screenshots are above. The phone-sized home is in section 6. |

### Usability Issues Found and Fixed

| # | Issue | View / Form | Assigned to | Status |
|---|---|---|---|---|
| 1 | Pages did not share spacing, colors and navigation | Shared layout and module views | Isabella Cadavid Posada | ✅ |
| 2 | The current section was hard to see | Navigation | Isabella Cadavid Posada | ✅ |
| 3 | Forms did not share labels, controls and error presentation | Authentication, admin and customer forms | Isabella Cadavid Posada | ✅ |
| 4 | Invalid input cleared what the user had typed | Forms | Isabella Cadavid Posada | ✅ |
| 5 | Vehicle images were rendered in different ways | Vehicle views | Isabella Cadavid Posada / Wendy Vanessa Atehortúa | ✅ |
| 6 | The interface was only prepared for Spanish and English | Language selector and `lang/es`, `lang/en`, `lang/fr`, `lang/it`, `lang/pt`, `lang/de`, `lang/ru` | Isabella Cadavid Posada | ✅ |
| 7 | The pickup route asked for coordinates by hand | `/catalog/{id}/pickup-route` | Isabella Cadavid Posada / Alejandro Correa | ✅ |

### Screenshots

**Falta:** la captura de antes del ajuste visual. La versión actual del formulario y el mismo formulario con errores quedaron así:

| Current form | After a validation error |
|---|---|
| <img width="400" alt="Registration form" src="screenshots/register.png" /> | <img width="400" alt="Registration form keeping entered values" src="screenshots/register-validation.png" /> |

---

## 6. Internationalization (7 Languages)

Safety Rental ships with seven interface languages. Spanish is the default. The selector offers Spanish, English, French, Italian, Portuguese, German and Russian. The choice is stored in the session.

| Language | Locale | Files | Home |
|---|---|---|---|
| Spanish | `es` | `lang/es/` | <img width="280" alt="Home in Spanish" src="screenshots/home-es.png" /> |
| English | `en` | `lang/en/` | <img width="280" alt="Home in English" src="screenshots/home-en.png" /> |
| French | `fr` | `lang/fr/` | <img width="280" alt="Home in French" src="screenshots/home-fr.png" /> |
| Italian | `it` | `lang/it/` | <img width="280" alt="Home in Italian" src="screenshots/home-it.png" /> |
| Portuguese | `pt` | `lang/pt/` | <img width="280" alt="Home in Portuguese" src="screenshots/home-pt.png" /> |
| German | `de` | `lang/de/` | <img width="280" alt="Home in German" src="screenshots/home-de.png" /> |
| Russian | `ru` | `lang/ru/` | <img width="280" alt="Home in Russian" src="screenshots/home-ru.png" /> |

- **Language selector:** `resources/views/components/navigation/language-selector.blade.php`
- **Controller:** `app/Http/Controllers/User/LocaleController.php`
- **Middleware:** `app/Http/Middleware/SetLocale.php`
- **Configuration:** `config/localization.php`
- Interface text uses `__()` and `@lang`. Integration text is in `integrations.php` and `pickup.php`. Stored names, addresses and vehicle data are not translated.

The same home page on a phone-sized screen:

<img width="280" alt="Home on a mobile viewport" src="screenshots/home-mobile.png" />

---

## 7. Unit Tests

| # | Test | File | What it verifies |
|---|---|---|---|
| 1 | `test_single_day_reservation_cost` | `tests/Unit/ReservationCostTest.php` | A one-day reservation costs the daily rate |
| 2 | `test_multiple_day_reservation_cost` | `tests/Unit/ReservationCostTest.php` | Several days cost the daily rate times the number of days |
| 3 | `test_same_date_returns_minimum_one_day` | `tests/Unit/ReservationCostTest.php` | The same start and end date is charged as one day |
| 4 | `test_overlapping_dates_are_detected` | `tests/Unit/ReservationOverlapTest.php` | Two crossing date ranges are detected |
| 5 | `test_non_overlapping_dates_are_not_detected` | `tests/Unit/ReservationOverlapTest.php` | Two separate date ranges are accepted |
| 6 | `test_empty_collection_does_not_overlap` | `tests/Unit/ReservationOverlapTest.php` | An empty list produces no overlap |
| 7 | `test_new_reservation_is_pending_and_cancellable` | `tests/Unit/ReservationStateTest.php` | A new reservation starts as pending and can be cancelled |
| 8 | `test_confirmed_reservation_is_cancellable` | `tests/Unit/ReservationStateTest.php` | A confirmed reservation can be cancelled |
| 9 | `test_cancelled_reservation_is_not_cancellable` | `tests/Unit/ReservationStateTest.php` | A cancelled reservation can no longer be cancelled |
| 10 | `test_state_can_be_changed_via_setter_and_reflected_by_getters` | `tests/Unit/ReservationStateTest.php` | The state setter is reflected by the getters |
| 11 | `test_cannot_deactivate_with_pending_future_reservation` | `tests/Unit/CarDeactivationTest.php` | A future pending reservation blocks deactivation |
| 12 | `test_cannot_deactivate_with_confirmed_future_reservation` | `tests/Unit/CarDeactivationTest.php` | A future confirmed reservation blocks deactivation |
| 13 | `test_can_deactivate_with_no_future_reservations` | `tests/Unit/CarDeactivationTest.php` | A car with no future reservations can be deactivated |
| 14 | `test_can_deactivate_when_only_cancelled_reservations_exist` | `tests/Unit/CarDeactivationTest.php` | Cancelled future reservations allow deactivation |

**How to run:**

```bash
php artisan test
php artisan test --testsuite=Unit
```

**Result:** `php artisan test --testsuite=Unit` passed 14 tests and 33 assertions.

<img width="600" alt="Test results" src="screenshots/unit-tests.png" />

---

## 8. Own Web Service (JSON)

**Provider team:** Safety Rental

**Consumed by:** Following team. **Falta:** número y nombre del proyecto.

### Endpoint

```http
GET /api/cars
```

Local: `http://127.0.0.1:8000/api/cars`

**Falta:** la URL pública, para que el otro equipo no use localhost.

The local server returns this JSON:

<img width="700" alt="Public vehicle JSON" src="screenshots/api-cars.png" />

### Implementation

| Component | File |
|---|---|
| Route | `routes/api.php` |
| Controller | `app/Http/Controllers/Api/VehicleApiController.php` |
| Resource | `app/Http/Resources/VehicleResource.php` |
| Availability | `Car::availableForPublicFeed()` in `app/Models/Car.php` |
| CORS | `config/cors.php` |
| Detail route | `routes/integrations.php` |
| Detail controller | `app/Http/Controllers/User/VehicleController.php` |
| Detail view | `resources/views/user/vehicle/show.blade.php` |

### Fields

| Field | Type | Description |
|---|---|---|
| `data` | array | Vehicles available today |
| `data[].id` | integer | Vehicle identifier |
| `data[].make` | string or null | Make |
| `data[].model` | string or null | Model |
| `data[].category` | string or null | Category |
| `data[].location.name` | string or null | Pickup branch |
| `data[].location.city` | string or null | Pickup city |
| `data[].location.address` | string or null | Pickup address |
| `data[].daily_rate` | number | Daily rate |
| `data[].currency` | string | `COP` |
| `data[].availability` | boolean | Available in this feed |
| `data[].detail_url` | string | Public detail URL |
| `availability_basis` | string | `today` |

### Example Response

```json
{
  "data": [
    {
      "id": 1,
      "make": "Toyota",
      "model": "Corolla",
      "category": "Sedan",
      "location": {
        "name": "Sede El Poblado",
        "city": "Medellín",
        "address": "Carrera 43A # 1-50"
      },
      "daily_rate": 95000,
      "currency": "COP",
      "availability": true,
      "detail_url": "http://IP_GCP/vehicles/1"
    }
  ],
  "availability_basis": "today"
}
```

### Error Handling

Availability means today, not an arbitrary future date. When no vehicle matches, the service returns HTTP 200:

```json
{"data": [], "availability_basis": "today"}
```

Unexpected errors use Laravel's exception handling. The controller does not add a custom JSON error envelope. Production must keep debug output disabled.

---

## 9. Consumption of the Preceding Team's Service

**Provider team:** Team 05. **Falta:** nombre del proyecto.

**Their endpoint:** **Falta:** URL real de la API del equipo 05.

**Route in our app:** `/partners`. The screen title is Aliados.

<img width="700" alt="Allied service view" src="screenshots/partners.png" />

**Falta:** la URL real del equipo 05. Con la URL de ejemplo, la pantalla muestra que no hubo conexión.

| Component | File |
|---|---|
| HTTP client | `app/Http/Clients/PartnerApiClient.php` |
| Controller | `app/Http/Controllers/User/PartnerController.php` |
| Route | `routes/integrations.php`, loaded from `routes/web.php` |
| View | `resources/views/user/partner/index.blade.php` |
| Configuration | `config/integrations.php` |
| Messages | `lang/{locale}/integrations.php` |

```dotenv
PARTNER_API_URL=
PARTNER_API_ITEMS_PATH=data
```

`PARTNER_API_ITEMS_PATH=data` matches a response shaped as `{"data": [...]}`. If the provider returns a list at the JSON root, the path is left empty. The client sends a real GET, accepts JSON, validates the list and returns the items or an error key. There is no local JSON file as a fallback. Connection timeout is 3 seconds. Total timeout is 8 seconds.

| Failure | Result shown to the user |
|---|---|
| Missing or invalid URL | `unconfigured` |
| HTTP error | `unavailable` |
| Unexpected JSON shape | `invalid_response` |
| Empty list | `empty` |
| Timeout or no connection | `connection` |

The local screenshot shows the translated connection error, because `PARTNER_API_URL` is still the example host.

---

## 10. Third-Party Service Consumption

**Service:** Google Maps Routes API, `computeRoutes`

**Provider:** Google

**Purpose:** driving distance, estimated minutes and navigation instructions to the pickup branch.

**Where it appears:** `/catalog/{id}/pickup-route`

| Component | File |
|---|---|
| HTTP client | `app/Http/Clients/GoogleMapsRoutesClient.php` |
| Controller | `app/Http/Controllers/User/PickupRouteController.php` |
| Validation | `app/Http/Requests/User/CalculatePickupRouteRequest.php` |
| Routes | `routes/integrations.php` |
| View | `resources/views/user/pickupRoute/index.blade.php` |
| Browser script | `public/js/user/pickup-route.js` |
| Styles | `public/css/integrations.css` |
| Configuration | `config/integrations.php` |
| Messages | `lang/{locale}/pickup.php` and `lang/{locale}/integrations.php` |

```dotenv
GOOGLE_MAPS_API_KEY=
```

The key is sent only in the server header `X-Goog-Api-Key` to `POST https://routes.googleapis.com/directions/v2:computeRoutes`. It is not written in Blade, JavaScript or the Maps link. The customer types an origin address or shares the browser location. The destination is the branch address and city in Colombia. The request uses `DRIVE`, `TRAFFIC_AWARE`, `METRIC` and the active language. Portuguese is sent as `pt-BR`. Connection timeout is 3 seconds. Total timeout is 10 seconds.

Missing configuration, an invalid origin, a missing destination, HTTP errors, quota limits, an empty route and connection failures show a translated message. The reservation can continue if the route calculation fails.

The page can also open `https://www.google.com/maps/dir/?api=1`. That link does not use the API key.

<img width="700" alt="Pickup route" src="screenshots/pickup-route.png" />

**Falta:** una captura con kilómetros y minutos. La llave configurada es un placeholder, así que la pantalla muestra que el servicio no está disponible.

---

## 11. Dependency Inversion

**Feature:** administrator reservation reports in PDF and Excel

| Element | Name | Location |
|---|---|---|
| Interface | `ReportGenerator` | `app/Interfaces/ReportGenerator.php` |
| Concrete class A | `PdfReportGenerator` | `app/Reports/PdfReportGenerator.php` |
| Concrete class B | `ExcelReportGenerator` | `app/Reports/ExcelReportGenerator.php` |
| Binding | `AppServiceProvider` | `app/Providers/AppServiceProvider.php` |
| Consumer | `Admin\ReservationController` | `app/Http/Controllers/Admin/ReservationController.php` |

### How it works

`ReservationController` receives `ReportGenerator` in the constructor. Both classes implement `generate(Collection $reservations, array $metadata = []): Response`. `AppServiceProvider` chooses Excel when `format` is `excel` or `xlsx`. Any other value, including an empty parameter, chooses PDF. PDF uses DomPDF. Excel builds an `.xlsx` workbook. These files are generated in the application. They are not external APIs.

- PDF: `/admin/reservations/report` or `/admin/reservations/report?format=pdf`
- Excel: `/admin/reservations/report?format=excel`

```php
$this->app->bind(ReportGenerator::class, function (Application $app): ReportGenerator {
    $format = strtolower((string) request()->query('format', 'pdf'));

    if ($format === 'excel' || $format === 'xlsx') {
        return $app->make(ExcelReportGenerator::class);
    }

    return $app->make(PdfReportGenerator::class);
});
```

**Falta:** descargar el PDF y el Excel, abrirlos y confirmar que respetan los filtros del reporte.

---

## 12. Docker Deployment on GCP and Continuous Deployment

**Application IP:** **Falta:** URL o IP pública. Quedará como [http://IP_GCP](http://IP_GCP)

**Domain (optional):** **Falta:** pegar el dominio solo si existe. Si no hay, borrar esta línea.

**Docker Hub image:** `iocampos1/safetyrental`

### Deployment Flow

```
git push / merge to main
        ↓
GitHub Actions (builds image)
        ↓
Docker Hub (publishes iocampos1/safetyrental:latest)
        ↓
Watchtower (detects new image on GCP VM)
        ↓
Container updated automatically
```

**Falta:** este flujo todavía no está comprobado. El ZIP revisado no incluía `Dockerfile` ni `.github/workflows/docker-image.yml`.

### Required GitHub Secrets (names only)

`DOCKERHUB_USER`, `DOCKERHUB_TOKEN1`

Runtime configuration, kept out of the image and out of Git:

`APP_KEY`, `APP_URL`, `APP_ENV`, `APP_DEBUG`, `DB_HOST`, `DB_DATABASE`, `DB_USERNAME`, `DB_PASSWORD`, `GOOGLE_MAPS_API_KEY`, `PARTNER_API_URL`, `PARTNER_API_ITEMS_PATH`

### Workflow

File: `.github/workflows/docker-image.yml`

- **Pull request to `main`:** builds the image only.
- **Push / merge to `main`:** builds and publishes the image to Docker Hub.

### Commands on the GCP VM

The environment file stays on the VM. It is not committed.

```bash
docker run -d --name safetyrental \
  -p 80:80 \
  --restart unless-stopped \
  --env-file /secure/path/safetyrental.env \
  iocampos1/safetyrental:latest

docker run -d --name watchtower \
  --restart unless-stopped \
  -v /var/run/docker.sock:/var/run/docker.sock \
  containrrr/watchtower --interval 60 safetyrental
```

### Evidence

**Falta:** estas cuatro capturas.

- [ ] GitHub Actions en verde → <img width="500" alt="GitHub Actions run" src="" />
- [ ] Imagen actualizada en Docker Hub → <img width="500" alt="Docker Hub image" src="" />
- [ ] Log de Watchtower actualizando el contenedor → <img width="500" alt="Watchtower log" src="" />
- [ ] Cambio visible en la app sin entrar a la VM → <img width="500" alt="Updated application" src="" />

---

## 13. Additional Improvements

| Improvement | Description | Responsible |
|---|---|---|
| Shared vehicle image | `CarImage` and `ImageUrlResolver` render vehicle images in one place | Isabella Cadavid Posada / Wendy Vanessa Atehortúa |
| Seven languages | Spanish, English, French, Italian, Portuguese, German and Russian | Isabella Cadavid Posada |
| PDF and Excel reports | `ReportGenerator` with two implementations | Wendy Vanessa Atehortúa |
| Pickup route | Address or browser location, plus a Google Maps link, on `/catalog/{id}/pickup-route` | Isabella Cadavid Posada / Alejandro Correa |
| Factories and seeders | Development and test data for the domain | Wendy Vanessa Atehortúa |

Pagination, file upload, a separate side menu and a home carousel are not part of this delivery.

---

## 15. Laravel Implementation

**Repository Link:** [Safety Rental Repository](https://github.com/IsabellaCada2506/safety-rental)

**Wiki:** [Safety Rental Wiki](https://github.com/IsabellaCada2506/safety-rental/wiki)

**Project Link:** [Safety Rental GitHub Project](https://github.com/users/IsabellaCada2506/projects/1)

**GCP Link:** **Falta:** [Safety Rental](http://IP_GCP/)

**Docker Hub:** [iocampos1/safetyrental](https://hub.docker.com/r/iocampos1/safetyrental)

**Class diagram:** **Falta:** enlace final.

**Architecture diagram:** **Falta:** enlace final.
