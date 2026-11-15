# 🐾 Paw Rescue

A mobile app for reporting stray, injured, sick, lost or abandoned animals in **San Pablo City, Laguna**. Users snap a photo, the app captures the GPS location, and the report is pinned on a map so volunteers can accept the rescue and keep the reporter updated until the animal is safe.

ITEC 103 – Object Oriented Programming · **.NET MAUI (MVVM) + ASP.NET Core Web API + PostgreSQL + Entity Framework Core + JWT**

**Team:** Ricafort, John Eymard A. (Leader) · Montalban, James Anthony · Lugod, Jona K. · Moyo, Reyver Jared · Camposano, Justine S.

---

## Contents
1. [Features](#features)
2. [Project structure](#project-structure)
3. [One-time setup](#one-time-setup)
4. [Option A: Run on the Android emulator (Pixel 7)](#option-a-run-on-the-android-emulator-pixel-7)
5. [Option B: Run on a real phone with a USB cable](#option-b-run-on-a-real-phone-with-a-usb-cable)
6. [Demo accounts](#demo-accounts)
7. [Troubleshooting](#troubleshooting)
8. [Team contributions](#team-contributions)

---

## Features
- **Report an animal:** photo, condition, urgency and GPS address in one form.
- **Rescue Map (OpenStreetMap):** color-coded dots by need, legend, place search, urgency/status filters, marker clustering, your location, and in-app directions.
- **Rescue Cases:** list with filters (High Priority, Open, Dogs, Cats, Birds, Rescued, My reports).
- **Rescue workflow:** Reported → Under Review → Rescue Assigned → In Progress → Rescued → Closed.
- **Notifications:** rescue accepted, status changed, new report nearby.
- **Accounts:** register, login, forgot/reset password (6-digit code), profile.
- **Admin dashboard:** statistics, user roles, activate/deactivate accounts, activity log.
- **Sample data:** 8 cats and dogs with photos around San Pablo City (created automatically).

## Project structure
```
PawRescue.sln
├── src/
│   ├── PawRescue.Domain/          Entities and business rules (User, AnimalReport, Location, …)
│   ├── PawRescue.Application/     Services (Auth, Report, Rescue, Notification, Admin) and interfaces
│   ├── PawRescue.Infrastructure/  PostgreSQL (EF Core), repositories, JWT, storage, sample data
│   ├── PawRescue.Api/             REST API controllers, Swagger, sample photos (wwwroot/samples)
│   └── PawRescue.Mobile/          .NET MAUI app (Views, ViewModels, Services, Styles)
├── tests/PawRescue.Tests/         xUnit unit tests
├── database/schema.sql            PostgreSQL schema + sample queries
├── CHANGELOG.md                   What changed and when
└── CONTRIBUTING.md                Team Git workflow
```

---

## One-time setup

Do this once per laptop.

### 1. Install the software
| Download | Notes |
|---|---|
| **Visual Studio 2026 Community** (visualstudio.microsoft.com) | In the installer, tick **ASP.NET and web development** and **.NET Multi-platform App UI development**. This also installs the .NET 10 SDK and the Android SDK. |
| **PostgreSQL 16+** (postgresql.org/download/windows) | Keep port **5432**. **Write down the password** you set for the `postgres` user. You can skip/cancel **Stack Builder** at the end. |
| **Git** (git-scm.com) | Default options are fine. |

Check .NET in a new Command Prompt (it should start with `10.`):
```
dotnet --version
```
Then install the Android build tools for .NET (Command Prompt **as Administrator**):
```
dotnet workload install maui-android
```

### 2. Get the project
```
git clone https://github.com/codeweli/PawRescue-Team.git
cd PawRescue-Team
```

### 3. Set your database password
Open `src/PawRescue.Api/appsettings.json` and put **your** PostgreSQL password in the connection string:
```json
"Default": "Host=localhost;Port=5432;Database=paw_rescue;Username=postgres;Password=YOUR_PASSWORD"
```
You don't need to create tables: the API creates the `paw_rescue` database, all tables, the admin account and the sample animals the first time it runs.

### 4. Turn on virtualization (needed for the emulator only)
1. **Ctrl + Shift + Esc** → **Performance** → **CPU** → check **Virtualization: Enabled**. If it says Disabled, enable **Intel VT-x** / **AMD SVM** in your laptop's BIOS.
2. Start menu → **Turn Windows features on or off** → tick **Windows Hypervisor Platform** and **Virtual Machine Platform** → OK → restart.

---

## Option A: Run on the Android emulator (Pixel 7)

### Step 1: Create the virtual phone (once)
1. Open **Visual Studio 2026** (you don't need to open the project yet).
2. Go to **Tools → Android → Android Device Manager**.
3. Click **+ New**.
4. Choose:
   - **Base device:** `Pixel 7`
   - **OS / API level:** `Android 15 (API 35)`
   - **Image:** one that says **Google APIs** (x86_64)
5. Click **Create** and wait for the download to finish (about 1.5 GB). Accept any license prompts.
6. Rename it to **`PawPhone`** if you want to start it from the command line later (optional).

### Step 2: Start the virtual phone
In **Android Device Manager**, click **▶ Start** next to your Pixel 7 and wait for the Android home screen (1–2 minutes).

Or from Command Prompt:
```
"C:\Program Files (x86)\Android\android-sdk\emulator\emulator.exe" -avd PawPhone
```

**Set the phone's location to San Pablo City** (so "Needs help nearby" and Directions work): in the emulator's side toolbar click **⋯ (Extended controls) → Location** → search **San Pablo Cathedral, Laguna** → **Set location**.

### Step 3: Open 2 Command Prompt windows

**CMD 1: Start the API (backend)**
```
cd C:\path\to\PawRescue-Team\src\PawRescue.Api
dotnet run
```
Wait for **`Now listening on: http://0.0.0.0:5080`**. Keep this window open.
(Optional check: open http://localhost:5080/swagger in your browser.)

**CMD 2: Build and open the app on the virtual phone**
```
cd C:\path\to\PawRescue-Team\src\PawRescue.Mobile
dotnet build -t:Run -f net10.0-android
```
The first build takes 5–15 minutes. Paw Rescue then opens on the Pixel 7.

> Replace `C:\path\to\PawRescue-Team` with where you cloned the project. Tip: open the folder in File Explorer, click the address bar, and copy the path.

### Next time
1. Start the Pixel 7 (Device Manager → ▶ Start).
2. CMD 1: `dotnet run` in `src\PawRescue.Api`.
3. Tap the **Paw Rescue** icon on the phone, or run CMD 2 again if you changed code in the app.

### Using Visual Studio instead of CMD 2
Open `PawRescue.sln` → right-click **PawRescue.Mobile** → **Set as Startup Project** → pick your **Pixel 7** in the device dropdown next to ▶ → press **▶**. (Keep CMD 1 running for the API.)

---

## Option B: Run on a real phone with a USB cable

### Step 1: Prepare the phone (once)
1. **Settings → About phone** → tap **Build number** 7 times until it says "You are now a developer". (Xiaomi: tap **MIUI version**.)
2. **Settings → Developer options** → turn on **USB debugging** (Xiaomi: also **Install via USB**).
3. Plug the phone into the laptop with a USB cable (a data cable, not charge-only) and tap **Allow** on the "Allow USB debugging?" popup.

Check that the laptop sees the phone:
```
"C:\Program Files (x86)\Android\android-sdk\platform-tools\adb.exe" devices
```
You should see your phone with the word `device` next to it.

### Step 2: Point the app to your laptop
The phone can't use `10.0.2.2` (that address only works inside the emulator), so use your laptop's IP address:

1. Connect the phone and the laptop to the **same Wi-Fi** (or turn on the phone's hotspot and connect the laptop to it).
2. In Command Prompt run `ipconfig` and copy the **IPv4 Address** under Wi-Fi, e.g. `192.168.1.10`.
3. In `src/PawRescue.Mobile/Services/Infrastructure.cs`, change the `BaseUrl` line to:
   ```csharp
   public static string BaseUrl => "http://192.168.1.10:5080/";
   ```
4. In `src/PawRescue.Api/appsettings.json`, set the photo address to the same IP:
   ```json
   "PublicBaseUrl": "http://192.168.1.10:5080"
   ```
5. Allow the API through Windows Firewall (Command Prompt **as Administrator**, once):
   ```
   netsh advfirewall firewall add rule name="PawRescue API" dir=in action=allow protocol=TCP localport=5080
   ```
6. Test from the phone: open Chrome on the phone and go to `http://192.168.1.10:5080/health`. You should see `{"status":"ok", ...}`.

> **Don't commit these two IP changes to GitHub.** Change them back to the emulator values (`10.0.2.2`) before pushing, or your teammates' emulators will stop connecting.

### Step 3: Open 2 Command Prompt windows

**CMD 1: API**
```
cd C:\path\to\PawRescue-Team\src\PawRescue.Api
dotnet run
```

**CMD 2: Install and open the app on the phone (keep the USB cable plugged in)**
```
cd C:\path\to\PawRescue-Team\src\PawRescue.Mobile
dotnet build -t:Run -f net10.0-android
```
Paw Rescue installs and opens on your phone. After that you can unplug the cable; the app talks to the laptop over Wi-Fi as long as CMD 1 is running.

> Photos of the **sample animals** keep the address they were created with. If they don't load on the phone, stop the API, delete the `paw_rescue` database in pgAdmin (right-click → Delete/Drop), and run `dotnet run` again so the samples are recreated with your laptop's IP.

---

## Demo accounts
| Role | Email | Password |
|---|---|---|
| Reporter | `reporter@pawrescue.local` | `Demo@12345` |
| Volunteer | `volunteer@pawrescue.local` | `Demo@12345` |
| Administrator | `admin@pawrescue.local` | `Admin@12345` |

Password-reset codes are printed in the **API window** (CMD 1), since email sending is a planned feature.

### Run the unit tests
```
dotnet test tests/PawRescue.Tests
```

---

## Troubleshooting
| Problem | Fix |
|---|---|
| `NETSDK1045` / "does not support targeting .NET 10.0" | Install the .NET 10 SDK (comes with VS 2026). The repo's `global.json` already asks for .NET 10. |
| "Visual Studio version does not support .NET 10" | Use **Visual Studio 2026**, not 2022, or use the CMD steps above. |
| `XA5207` "android.jar for API level 36 not installed" | In an **Administrator** Command Prompt, inside `src\PawRescue.Mobile`: `dotnet build -t:InstallAndroidDependencies -f net10.0-android "-p:AndroidSdkDirectory=C:\Program Files (x86)\Android\android-sdk" "-p:AcceptAndroidSDKLicenses=True"` |
| `password authentication failed` when starting the API | The password in `appsettings.json` doesn't match your PostgreSQL password. |
| App says "No connection" | The API isn't running (CMD 1), or on a real phone: wrong IP, different Wi-Fi, or firewall rule missing. |
| Map is grey / empty | The phone or emulator has no internet (the map tiles load online). |
| "Your location is outside the Philippines" | The emulator's default GPS is in California. Set a Philippine location (Extended controls → Location). |
| Build error mentioning `ColoredPin` or `Microsoft.Maui.Controls.Maps` | Delete `src\PawRescue.Mobile\Controls\` (old Google Maps code). |
| App opens then closes | Save the crash log: `adb logcat -c`, open the app, then `adb logcat -d > crash.txt` and check for `FATAL EXCEPTION`. |

---

## Team contributions
| Member | Contribution |
|---|---|
| **Ricafort, John Eymard A.** (Leader) | Project setup, GitHub repository, database, UI redesign from Figma, sample data, integration and testing |
| **Montalban, James Anthony** | Rescue Map: OpenStreetMap, search filters, colored pins, clustering, directions |
| **Moyo, Reyver Jared** | Notifications: repository, service, Alerts screen and unit tests |
| **Lugod, Jona K.** | Forgot / reset password with a 6-digit code |
| **Camposano, Justine S.** | Admin tools: user roles, activate/deactivate accounts, activity log |

See **CONTRIBUTING.md** for the Git workflow and **CHANGELOG.md** for the full list of changes.
