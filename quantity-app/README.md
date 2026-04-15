# ⚡ QuantiCalc — Angular Frontend

Angular 17 frontend for the **Quantity Management App** with **Server-Side Rendering (SSR)**.

---

## 📋 Features

| Feature | Without Login | With Login |
|---|---|---|
| Unit Conversion | ✅ | ✅ |
| Addition / Subtraction | ✅ | ✅ |
| Equality Check | ✅ | ✅ |
| In-memory History | ✅ | ✅ |
| Persistent History (via API) | ❌ | ✅ |

---

## 🚀 Quick Setup

### 1. Prerequisites
```bash
node --version   # v18+ required
npm --version    # v9+ required
ng version       # Angular CLI 17+
```

### 2. Install Angular CLI (if not installed)
```bash
npm install -g @angular/cli@17
```

### 3. Install Dependencies
```bash
cd quantity-management-frontend
npm install
```

### 4. Configure API URL
Edit `src/environments/environment.ts`:
```ts
export const environment = {
  production: false,
  apiUrl: 'http://localhost:5000/api'   // ← Your .NET API URL here
};
```

### 5. Run in Development Mode
```bash
ng serve
# Open: http://localhost:4200
```

### 6. Run with SSR (Server-Side Rendering)
```bash
npm run build:ssr
npm run serve:ssr
# Open: http://localhost:4000
```

---

## 🔧 Backend (Your .NET API)

Make sure your `QuantityMeasurementAPI` has **CORS enabled**.

Add this to `Program.cs` before `app.Build()`:

```csharp
builder.Services.AddCors(options =>
{
    options.AddDefaultPolicy(policy =>
    {
        policy.WithOrigins("http://localhost:4200", "http://localhost:4000")
              .AllowAnyHeader()
              .AllowAnyMethod();
    });
});
```

And after `app.Build()`:
```csharp
app.UseCors();
```

---

## 🗂️ Project Structure

```
src/
├── app/
│   ├── core/
│   │   ├── guards/
│   │   │   └── auth.guard.ts          # Route protection
│   │   ├── interceptors/
│   │   │   └── auth.interceptor.ts    # JWT token injection
│   │   └── services/
│   │       ├── auth.service.ts        # Login, Register, Logout
│   │       └── quantity.service.ts    # API calls for calculator
│   ├── features/
│   │   ├── auth/
│   │   │   ├── login/                 # Login page
│   │   │   └── register/              # Sign Up page
│   │   ├── calculator/                # Main calculator (works without login)
│   │   └── dashboard/                 # Home page
│   ├── shared/
│   │   ├── components/navbar/         # Navigation bar
│   │   └── models/models.ts           # TypeScript interfaces
│   ├── app.component.ts
│   ├── app.config.ts                  # App providers (SSR, HTTP, Router)
│   ├── app.config.server.ts           # Server-side config
│   └── app.routes.ts                  # Lazy-loaded routes
├── environments/
│   ├── environment.ts                 # Development config
│   └── environment.production.ts     # Production config
├── index.html
├── main.ts                            # Browser bootstrap
├── main.server.ts                     # SSR bootstrap
└── styles.css                         # Global styles
server.ts                              # Express SSR server
```

---

## 🌐 Routes

| Route | Page | Auth Required |
|---|---|---|
| `/` | Home / Dashboard | No |
| `/calculator` | Quantity Calculator | No |
| `/login` | Login Page | No (redirect if logged in) |
| `/register` | Registration Page | No |

---

## 🔌 API Endpoints Used

| Method | Endpoint | Description |
|---|---|---|
| POST | `/api/Auth/login` | User login → returns JWT |
| POST | `/api/Auth/register` | User registration |
| POST | `/api/Conversion/{toUnit}` | Convert a quantity |
| POST | `/api/addition?toUnit=X` | Add two quantities |
| POST | `/api/Subtraction?toUnit=X` | Subtract quantities |
| POST | `/api/CheckEquaity` | Check equality |

---

## 📦 Unit Reference

| Category | EnumIndex | Units |
|---|---|---|
| Length | 1 | FEET, INCH, YARD, CENTIMETER |
| Weight | 2 | KILOGRAM, GRAM, POUND |
| Volume | 3 | LITRE, MILLILITRE, GALLON |
| Temperature | 4 | CELSIUS, FAHRENHEIT |

> ⚠️ Temperature does **not** support Addition/Subtraction (as per your backend logic).

---

## 🛠️ Tech Stack

- **Angular 17** — Standalone components, Signals
- **Angular SSR** — Server-Side Rendering with Express
- **Reactive Forms** — Validation with FormBuilder
- **RxJS** — Observable-based HTTP calls
- **JWT Auth** — Token stored in localStorage, injected via interceptor
- **Space Grotesk** — Google Font

---

## 📝 Notes

- The calculator works **without login** — anyone can use it freely.
- Login/Register saves history to the backend database.
- SSR improves SEO and initial page load performance.
- All routes are **lazy-loaded** for better performance.
