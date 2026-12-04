# Portafolio — Siglo XXI

**Siglo XXI** is a full-stack restaurant management system built with an **Oracle 12c** database, a **Spring Boot** REST API, an **ASP.NET MVC** web client, and a native **Android** mobile app. It supports role-based operations across administration, finance, warehouse/inventory, kitchen, bar, and table service—including reservations, table assignment, menu & ingredient management, supplier orders, kitchen/bar order tracking, billing, and reporting—alongside a mobile client for browsing dishes, managing a cart, placing orders, and viewing receipts.

---

## Architecture

![Architecture Diagram](readme/mermaid-diagram.svg)

The system follows a multi-tier client–server architecture orchestrated with Docker Compose on a shared `Veranum` bridge network, with the Android client connecting from outside Docker:

- **Database (`db/` — `db-oracle`, port `1521`):** Oracle 12c instance initialized on first startup with `db/script.sql` (tables, sequences, and triggers) and seeded with `db/INSERT PORTAFOLIO.txt`.
- **Backend API (`Server/` — `server-spring-boot`, port `8082`):** Spring Boot REST API (`Server/spring-boot-backend-apirest`) that waits for `db-oracle` to pass its healthcheck and connects via JDBC (`jdbc:oracle:thin:@db-oracle:1521:xe`). Serves JSON endpoints and handles authentication for both the web and mobile clients.
- **Web Client (`Cliente/SigloXXI/` — `cliente-sigloxxi`, port `8080`):** ASP.NET MVC (.NET Framework 4.7.2) application running on Mono + `xsp4`. Communicates with the backend over HTTP via `API_URL` (`http://server-spring-boot:8082` inside Docker, or `http://localhost:8082` when run locally).
- **Mobile Client (`Android/sigloxxi/` — outside Docker):** Native Android app that consumes the Spring Boot REST API on port `8082` (using `10.0.2.2:8082` from an emulator or the host's LAN IP from a physical device) and maintains local cart/dish/order state in SQLite.

---

## Demo

### Web Client (`http://localhost:8080`)
![Web Client Demo](readme/localhost_8080%20-%20Google%20Chrome%202026-12-04%2015-06-13.gif)

### Android App (`Android/sigloxxi`)
![Android App Demo](readme/Screen_recording_20261204_145535.gif)

---

## Prerequisites

- **Docker & Docker Compose** (for the database, backend API, and web client)
- **Android Studio** (with Android SDK **API 29**, Build Tools **29.0.2**, and **JDK 11 or 17** for Gradle `7.5` / AGP `7.4.2`)

---

## 1. Start Database, Backend API, and Web Client (Docker)

From the repository root (`portafolio-duoc/`):

```bash
docker compose up --build -d
```

This starts three containers on the `Veranum` network:

| Service | Container | Port | Notes |
| --- | --- | --- | --- |
| Oracle 12c DB | `db-oracle` | `1521` | Automatically runs `db/script.sql` on first startup to create tables, sequences, and triggers |
| Spring Boot API | `server-spring-boot` | `8082` | Waits for `db-oracle` healthcheck; connects to `jdbc:oracle:thin:@db-oracle:1521:xe` |
| Web Client | `cliente-sigloxxi` | `8080` | Connects to `http://server-spring-boot:8082` via `API_URL` |

> **Note:** On the first run, Oracle 12c takes a couple of minutes to initialize. You can monitor progress with:
> ```bash
> docker compose logs -f db-oracle server-spring-boot
> ```

### Load Seed Data (Required for Login & Sample Data)

`db/script.sql` only creates the schema. To populate the database with sample records and default users (including `ADMINISTRADOR`, `FINANZAS`, `BODEGA`, `COCINERO`, `BAR`, and `MESERO`), execute `db/INSERT PORTAFOLIO.txt` against the running `db-oracle` container.

On PowerShell (Windows):
```powershell
Get-Content "db/INSERT PORTAFOLIO.txt" -Raw | docker exec -i db-oracle bash -c "sqlplus -s system/oracle@//localhost:1521/xe"
```

On Bash (Linux/macOS):
```bash
docker exec -i db-oracle sqlplus -s system/oracle@//localhost:1521/xe < db/INSERT\ PORTAFOLIO.txt
```

**Seeded user credentials** (password for all seeded accounts is `asd123asd`):
- `ADMINISTRADOR` (Role 1)
- `FINANZAS` (Role 2 — also used by the Android app)
- `BODEGA` (Role 3)
- `COCINERO` (Role 4)
- `BAR` (Role 5)
- `MESERO` (Role 6)

---

## 2. Access the Web Client & Verify the API

Once the containers are running and seed data is loaded:
- **Web Client:** Open [http://localhost:8080](http://localhost:8080) in your browser.
- **Backend API:** Available at [http://localhost:8082](http://localhost:8082).

If you run the Web Client locally outside Docker (e.g., via Visual Studio on Windows), `Cliente/SigloXXI/SigloXXI.Data/JsonHelper.cs` automatically falls back to `http://localhost:8082` when `API_URL` is not set.

---

## 3. Run the Android App (`Android/sigloxxi`)

### Step 1: Ensure the Backend & Seed Data Are Running
The Android app authenticates with the `FINANZAS` / `asd123asd` account and fetches data from the Spring Boot API on port `8082`. Make sure `db-oracle` (with `db/INSERT PORTAFOLIO.txt` loaded) and `server-spring-boot` are up before launching the app.

### Step 2: Open the Project in Android Studio
1. Launch **Android Studio** and choose **Open**.
2. Select the `Android/sigloxxi` folder (not the repository root).
3. Wait for Gradle sync to finish (configured with **Gradle `7.5`** and **Android Gradle Plugin `7.4.2`**).

### Step 3: Verify SDK & Gradle JDK Settings
If Gradle sync fails due to SDK or JDK mismatches:
- **Gradle JDK:** Go to **Settings / Preferences → Build, Execution, Deployment → Build Tools → Gradle** and set **Gradle JDK** to **JDK 11** or **JDK 17** (AGP `7.4.2` does not support JDK 8, and Gradle `7.5` does not support JDK 21+).
- **Android SDK:** Open **SDK Manager** and ensure **Android 10.0 (Q) — API Level 29** and **Android SDK Build-Tools 29.0.2** are installed (`compileSdkVersion 29`, `minSdkVersion 23`, `targetSdkVersion 29`).

### Step 4: Configure the API URL (Emulator vs. Physical Device)
The base URL is defined in `Android/sigloxxi/app/src/main/java/com/example/sigloxxi/helpers/ServiceGenerator.java`:

```java
public static final String API_BASE_URL = "http://10.0.2.2:8082";
```

- **Android Emulator (default):** Keep `http://10.0.2.2:8082`. Inside the Android Emulator, `10.0.2.2` routes to `localhost` on your host machine.
- **Physical Android Device:** Replace `10.0.2.2` with your computer's local network IP address (e.g., `http://192.168.1.50:8082`), ensure your phone and computer are on the same Wi-Fi network, and allow inbound traffic on TCP port `8082` in your firewall.

*(Cleartext HTTP traffic is already enabled in `Android/sigloxxi/app/src/main/AndroidManifest.xml` via `android:usesCleartextTraffic="true"`.)*

### Step 5: Build and Run
- **From Android Studio:** Select an emulator (or connected device) and click **Run** (`Shift + F10`).
- **From Command Line:**
  - Windows:
    ```powershell
    cd Android/sigloxxi
    .\gradlew.bat assembleDebug
    ```
  - Linux/macOS:
    ```bash
    cd Android/sigloxxi
    ./gradlew assembleDebug
    ```
  To install directly onto a running emulator or connected device:
  ```bash
  ./gradlew installDebug
  ```
