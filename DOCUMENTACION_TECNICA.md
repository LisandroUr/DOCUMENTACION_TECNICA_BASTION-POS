# Bastion POS Seguro - Documentacion Tecnica de Arquitectura

> **Documento de Ingenieria de Software para Portfolio, CV y Auditoria Tecnica**  
> **Perfil:** Arquitectura de Software .NET & Seguridad Aplicada  
> **Estandares y Regulaciones:** ISO 27001 (Seguridad de la Informacion), RG AFIP/ARCA (Facturacion Electronica), ACID, MVVM Pattern, HACCP (Trazabilidad por Lotes).  
> **Confidencialidad:** Este documento describe la arquitectura de alto nivel, patrones de diseno, flujos transaccionales y controles de seguridad del sistema **sin exponer credenciales, secretos ni claves criptograficas privadas**.

---

## Descripcion General

**Bastion POS Seguro** es una aplicacion integral de Punto de Venta (POS) y gestion comercial de escritorio para Windows (WPF / .NET 10), disenada para operar de forma autonoma con base de datos local cifrada en reposo, auditoria forense inmutable y facturacion electronica desacoplada.

### Problematica que Resuelve
1. **Perdida de ventas por caidas de internet o indisponibilidad fiscal (AFIP/ARCA):** Los sistemas acoplados a webservices sincronos congelan la caja cuando los servidores tributarios o la conectividad sufren latencias o microcortes.
2. **Exposicion fisica de datos locales:** Un robo o acceso no autorizado al equipo o a las copias de respaldo compromete bases de datos con informacion de clientes, precios y balances si se almacenan en texto plano.
3. **Fraude interno y alteracion de registros:** Discrepancias ocultas en cierres de turno, modificacion retroactiva de comprobantes o eliminacion de movimientos en base de datos.
4. **Degradacion de rendimiento en catalogos grandes y arranque lento:** Congelamientos de la interfaz WPF por falta de virtualizacion de grillas o multiples aperturas de base cifrada al iniciar sesion.

### Propuesta de Valor Arquitectonica
* **Persistencia Local Cifrada Unica (SQLite + SQLCipher + DPAPI):** Base autonoma en `%LocalAppData%\BastionPOS\bastion.db` cifrada con SQLCipher cuya clave (`local.key`) se resguarda con DPAPI de Windows mediante `SecurityService` (con migracion transparente de claves previas en texto plano).
* **Desacoplamiento Fiscal Asincrono Post-Commit:** Las ventas se confirman localmente en una transaccion ACID y el despacho a AFIP/ARCA corre en `Task.Run` post-commit con monitor automatico de contingencia cada 10 minutos.
* **Libro Mayor Inmutable (Blockchain-Lite):** Cadena criptografica SHA-256 en `Auditorias` donde cada registro enlaza `PreviousHash` y las operaciones financieras criticas llevan firma `HMAC-SHA256`.
* **Arqueo Ciego y Respaldo Cifrado (`BPOS2` + Shadow-Copy):** Control de fondos sin mostrar el saldo esperado durante el conteo y generacion de copias autenticadas (`PBKDF2` 600.000 iteraciones + `AES-256-GCM`).
* **Asistente de IA Opcional (Solo Lectura Agregada):** Modulo desactivado por defecto con clave protegida en `ia.key` (DPAPI) y consentimiento explicito de privacidad, sin enviar datos personales de clientes ni escribir en base de datos.

---

## Stack Tecnologico

```text
+------------------------------------------------------------------------------+
|                       ARQUITECTURA DE CAPAS Y TECNOLOGIAS                    |
+------------------------------------------------------------------------------+
| CAPA DE PRESENTACION (UI / UX):                                              |
| - C# / .NET 10 (net10.0-windows7.0) | WPF (Windows Presentation Foundation)    |
| - MaterialDesignThemes 5.3.2 | LiveChartsCore.SkiaSharpView.WPF 2.0.4        |
| - MVVM propio (ViewModelBase, RelayCommand, AsyncRelayCommand)               |
| - Temas Claro/Oscuro (DarkTheme.xaml / LightTheme.xaml) + MotionHelper       |
| - CachedViewConverter con precalentamiento progresivo en ApplicationIdle     |
+------------------------------------------------------------------------------+
| CAPA DE APLICACION Y NEGOCIO:                                                |
| - Microsoft.Extensions.DependencyInjection (ServiceCollection/Provider)      |
| - Bus de Eventos desacoplado (EventAggregator) y SemaphoreSlim               |
| - QuestPDF 2026.5.0 | ClosedXML 0.105.0 | BarcodeLib 3.1.5 | QRCoder 1.8.0   |
| - System.IO.Ports 10.0.9 (Balanzas COM) | Spooler ESC/POS (RawPrinterHelper) |
+------------------------------------------------------------------------------+
| CAPA DE PERSISTENCIA (MOTOR UNICO LOCAL):                                    |
| - SQLite + SQLCipher (EF Core Sqlite.Core 10.0.8 + e_sqlcipher 2.1.11)       |
| - SqliteCipherInterceptor (PRAGMA key) + PRAGMA journal_mode=DELETE          |
| - Sincronizacion DDL en frio: EnsureCreatedAsync + SchemaEnsurerService      |
| - Integridad Decimal: decimal(18,2) para moneda y decimal(18,3) para pesos   |
+------------------------------------------------------------------------------+
| CAPA FISCAL, API LOCAL Y COMUNICACIONES:                                     |
| - AFIP/ARCA: WSAA (CMS/PKCS#7 con Pkcs 10.0.15) + WSFEv1 + AfipQrHelper      |
| - Certificados: openssl directo via ProcessStartInfo.ArgumentList + stdin    |
| - API REST Local: HttpListener en http://localhost:8765/api/v1/              |
| - Alertas Remotas: Telegram Bot API (NotificationBotService asincrono)       |
+------------------------------------------------------------------------------+
| CAPA DE SEGURIDAD, IA OPCIONAL Y CALIDAD (QA):                               |
| - Autenticacion: BCrypt.Net-Next 4.2.0 (Task.Run) + bloqueo tras 5 fallos    |
| - Criptografia: SecurityService (DPAPI, AES-256-GCM HKDF v2:, HMAC-SHA256)   |
| - Respaldos: FileEncryptionService formato BPOS2 (PBKDF2 600k + AES-GCM)     |
| - Asistente IA: AsistenteIAService + DpapiKeyStore (Gemini/Groq/OpenAI)      |
| - Pruebas y CI: BastionPOS.Tests (xUnit 2.9.3, Moq 4.20.72, 52 tests) + CI   |
+------------------------------------------------------------------------------+
```

### Detalle de Especificaciones Tecnicas
* **Sistema Operativo Soportado:** Windows 10 / Windows 11 (64-bit), ejecutable con SDK `.NET 10` o mediante despliegue autocontenido (`Publish_Standalone` / `win-x64`).
* **Integridad Numerica:** Todo monto monetario usa `decimal(18,2)` y toda cantidad o pesaje usa `decimal(18,3)` en modelos C# y SQLite, evitando errores de redondeo de punto flotante.
* **Desempeno de Inicio y Navegacion:**
  * Consolidacion de KPIs y alertas del Dashboard en una sola apertura SQLCipher (`AnalyticsService.GetDashboardResumenAsync()` y `MainViewModel.RefrescarAlertasAsync()`).
  * Validacion `BCrypt` ejecutada fuera del hilo de UI (`Task.Run`) y respaldo automatico diferido 25 segundos post-arranque.
  * Precalentamiento progresivo de vistas habilitadas en `DispatcherPriority.ApplicationIdle` a traves de `CachedViewConverter.PrewarmView`.

---

## Flujo de Datos y Arquitectura Transaccional

### Diagrama de Flujo Arquitectonico Integral

```text
 +---------------------------------------------------------------------------------------+
 |                                1. CAPTURA Y ENTRADA                                   |
 +---------------------------------------------------------------------------------------+
        |                                   |                                   |
 [Balanza Serial COM]             [Lector Codigo Barras]              [UI POSView / Tactil]
  (Systel / Kretz)                 (EAN-13: SKU + Peso/Precio)         (Busqueda en vivo)
        |                                   |                                   |
        v                                   v                                   v
 +---------------------------------------------------------------------------------------+
 |                       2. INTERFAZ GRAFICA Y CARRITO DE VENTA                          |
 | - POSViewModel evalua combos, promociones, cupones y reglas mayoristas                |
 | - Admite venta fraccionada (litro, metro, kg, gramo, ml, cm) y pagos mixtos           |
 +---------------------------------------------------------------------------------------+
                                            |
                                [CobrarCommand (F10/F12)]
                                            |
                                            v
 +---------------------------------------------------------------------------------------+
 |                        3. MOTOR TRANSACCIONAL ATÓMICO (ACID)                          |
 |                    VentaService.ProcesarVentaAsync (SQLite + SQLCipher)               |
 +---------------------------------------------------------------------------------------+
 | [BEGIN TRANSACTION]                                                                   |
 |  1. Valida limite de credito en Cuenta Corriente si aplica.                           |
 |  2. Descuenta stock con UPDATE SQL directo (y producto padre en fraccionados).        |
 |  3. Registra ingreso en Caja Diaria activa o abono en cuenta corriente.               |
 |  4. Acumula/canjea puntos de fidelizacion del cliente.                                |
 |  5. Firma digital HMAC-SHA256 y bloque SHA-256 en AuditoriaService (SemaphoreSlim).   |
 | [COMMIT TRANSACTION]                                                                  |
 +---------------------------------------------------------------------------------------+
                                            |
                    +-----------------------+-----------------------+
                    | Transaccion confirmada y bloqueos liberados   |
                    v                                               v
 +-------------------------------------+         +---------------------------------------+
 |   4. DESPACHO FISCAL ASINCRONO      |         |    5. SALIDA FISICA Y NOTIFICACION    |
 |     (Task.Run Post-Commit)          |         |                                       |
 +-------------------------------------+         +---------------------------------------+
 | - TRA en WSAA con CMS/PKCS#7        |         | - Ticket termico ESC/POS (apertura    |
 | - WSFEv1 (Facturas / NC)            |         |   de cajon, corte y QR oficial AFIP)  |
 | - Actualiza CAE o encola fallo      |         | - PDF de comprobante / cierre de caja |
 +-------------------------------------+         +---------------------------------------+
          |                    |
    [Exito AFIP]      [Sin Internet / Error]
          |                    |
          v                    v
   Guarda CAE en DB    Venta queda con CAE=null
                       Monitor App.xaml.cs cada 10 min
                       + Vista manual FacturacionPendienteView
```

### Diagrama Mermaid de Arquitectura

```mermaid
flowchart TD
    subgraph Entrada["1. Entrada de Datos y Perifericos"]
        A["Lector EAN-13 / Balanza COM"] --> B["WPF POSView / POSViewModel"]
        M["Operador / Cajero"] --> B
    end

    subgraph Nucleo["2. Nucleo Transaccional SQLite + SQLCipher"]
        B --> C["VentaService.ProcesarVentaAsync"]
        C --> D["Transaccion ACID Local"]
        D --> D1["Descuento Atomico de Stock SQL Directo"]
        D --> D2["Caja Diaria / Cuenta Corriente"]
        D --> D3["Auditoria Encadenada SHA-256 + HMAC"]
        D --> E["Commit en Base Local"]
    end

    subgraph FiscalSalida["3. Desacoplamiento Fiscal y Salida"]
        E -->|"Post-Commit Task.Run"| F["FiscalService / AfipAdapter"]
        F -->|"WSAA CMS/PKCS#7"| G["Servidores AFIP / ARCA"]
        G -->|"CAE Obtenido"| H["Actualizacion Asincrona Venta"]
        G -.->|"Timeout / Offline"| I["Cola de Contingencia"]
        I -->|"Timer 10 min / Manual"| F
        E --> J["Ticket Termico ESC/POS + QR Oficial"]
    end

    subgraph SeguridadRespaldo["4. Seguridad, Respaldos e IA Opcional"]
        D3 --> K["AuditoriaView y Verificacion de Integridad"]
        E -->|"Cierre de Caja"| N["Shadow-Copy Cifrado BPOS2"]
        E -->|"Eventos Criticos"| O["Telegram Bot API"]
        P["AsistenteIAWindow"] -->|"Solo lectura agregada"| Q["AsistenteIAService + DpapiKeyStore"]
    end
```

### Explicacion Paso a Paso del Flujo de Datos
1. **Arranque y Autenticacion:** `App.OnStartup` precarga `e_sqlcipher.dll`, llama a `SQLitePCL.Batteries_V2.Init()`, resuelve `local.key` protegida con DPAPI (`SecurityService.GetLocalKey()`), sincroniza el esquema en frio con `SchemaEnsurerService`, arranca `ApiRestService` en `localhost:8765` y presenta `LoginWindow` (`AuthService` valida `BCrypt` dentro de `Task.Run`).
2. **Inicializacion de Ventana Principal:** `MainWindow_Loaded` muestra la ventana al instante, lanza `MainViewModel.InicializarVistaInicial()`, carga el Dashboard en una unica apertura SQLite (`GetDashboardResumenAsync()`), difiere el backup automatico 25 segundos y precalienta vistas frecuentes en `ApplicationIdle`.
3. **Operacion de Venta y Desacoplamiento:** `POSViewModel` aplica promociones y reglas mayoristas; `VentaService.ProcesarVentaAsync` ejecuta la transaccion ACID y libera bloqueos antes de disparar `FiscalService.ProcesarFacturaElectronicaAsync` en `Task.Run`.
4. **Cierre de Turno:** `CerrarCajaWindow` ejecuta arqueo ciego, genera reporte PDF en `DocumentService`, crea Shadow-Copy cifrado `BPOS2` en `%LocalAppData%\BastionPOS\.shadow` y envia resumen asincrono por Telegram.

---

## Catalogo Arquitectonico de Subsistemas (23 Modulos)

| Nro | Modulo / Subsistema | Responsabilidad Tecnica Principal | Componentes Clave |
| :---: | :--- | :--- | :--- |
| **01** | **Bootstrap y Ciclo de Vida** | Precarga nativa SQLCipher, DI, manejo de errores fatales, monitor fiscal 10 min y cierre limpio. | `App.xaml.cs`, `ServiceCollection` |
| **02** | **Aprovisionamiento SQLite** | Creacion de `bastion.db`, `EnsureCreatedAsync`, DDL en frio sin Migrations, seeds y `journal_mode=DELETE`. | `SystemInitializer`, `SchemaEnsurerService` |
| **03** | **Shell Principal (`MainWindow`)** | Navegacion lateral con RBAC, alertas en vivo, inactividad ISO 27001 y cache con precalentamiento. | `MainViewModel`, `CachedViewConverter` |
| **04** | **Autenticacion y Seguridad** | Login `BCrypt` en `Task.Run`, bloqueo por 5 intentos, `local.key` DPAPI, `AES-256-GCM` `v2:` y `HMAC-SHA256`. | `AuthService`, `SecurityService`, `SessionData` |
| **05** | **Punto de Venta (POS)** | Carrito, lectura de balanza COM, parseo EAN-13, fraccionamiento, combos, cupones, cobro mixto y ESC/POS. | `POSViewModel`, `BalanzaService`, `LabelParserService` |
| **06** | **Motor de Ventas ACID** | Validacion de credito, descuento de stock SQL directo, caja, puntos, firma HMAC, auditoria y anulaciones. | `VentaService`, `FiscalService` |
| **07** | **Adaptadores Fiscales AFIP** | Autenticacion WSAA CMS/PKCS#7, WSFEv1, QR oficial y generacion segura de `.csr`/`.pfx` (`openssl` + `stdin`). | `AfipAdapter`, `FiscalConfigViewModel` |
| **08** | **Caja Diaria y Arqueo Ciego** | Apertura, movimientos manuales, arqueo a ciegas, cierre PDF, Shadow-Copy `BPOS2` y avisos Telegram. | `CajaViewModel`, `CerrarCajaWindow` |
| **09** | **Inventario y HACCP** | Catalogo, unidades, lotes de vencimiento, mermas, historial, toma fisica, Excel y CSV seguro. | `InventarioService`, `MermaService`, `ExportService` |
| **10** | **Compras y Recepcion** | Ingreso de mercaderia, recalculo automatico de margen, redondeo comercial y etiquetas PDF. | `ComprasService`, `DocumentService` |
| **11** | **Clientes y Cuentas Corrientes** | Creditos, fiados, pagos, estados de cuenta PDF y cifrado `AES-256-GCM` de PII via ValueConverters. | `ClientesService`, `ClientesViewModel` |
| **12** | **Recursos Humanos y Sueldos** | Remuneracion fija/comision, adelantos, vacaciones y liquidacion neta mensual. | `VendedorService`, `EmpleadosViewModel` |
| **13** | **Gastos Operativos** | Registro de egresos unicos o mensuales con impacto automatico en caja cuando es en efectivo. | `GastosService`, `GastosViewModel` |
| **14** | **Reglas Mayoristas** | Descuentos por volumen por producto, tipo, marca, linea, proveedor o grupo personalizado. | `ReglaMayoristasViewModel`, `ReglasMayoristasPage` |
| **15** | **Auditoria Blockchain-Lite** | Registro inmutable SHA-256 con `PreviousHash`, `SemaphoreSlim` y verificacion forense de firmas. | `AuditoriaService`, `AuditoriaViewModel` |
| **16** | **Reportes y BI** | KPIs consolidados, graficos `LiveChartsCore`, Libro IVA Digital, ranking y anulacion de comprobantes. | `AnalyticsService`, `ReportesViewModel` |
| **17** | **Contingencia Fiscal AFIP** | Reintento automatico en background cada 10 min y gestion manual de comprobantes pendientes. | `FacturacionPendienteView`, `App.xaml.cs` |
| **18** | **Configuracion, Temas y Backups** | Paridad de tokens Oscuro/Claro, `VACUUM INTO` cifrado `BPOS2`, deteccion de nube y reglas de margen. | `ThemeService`, `BackupService`, `FileEncryptionService` |
| **19** | **API REST Local** | Microservidor `GET` en `http://localhost:8765/` con `X-Api-Key` (`FixedTimeEquals`) y rate limit `429`. | `ApiRestService` |
| **20** | **Usuarios, Roles y Permisos** | ABM de operadores y matriz maestro-detalle de roles agrupada por modulo con switches y autoguardado. | `UsuariosViewModel`, `RolesViewModel`, `RolWindow` |
| **21** | **Ajuste Masivo de Precios** | Aumentos porcentuales sobre costo y venta filtrando por categoria, marca o proveedor. | `AjustePreciosViewModel`, `AjustePreciosView` |
| **22** | **Asistente de IA Opcional** | Resumen del dia, reposicion, consultas en lenguaje natural y lectura de facturas sin PII ni escritura en DB. | `AsistenteIAService`, `DpapiKeyStore`, `AsistenteIAWindow` |
| **23** | **Soporte, Demo y Diagnostico** | Seeding controlado por `Demo:EnableSeed` y recoleccion local de metricas de diagnostico. | `DataSimulationService`, `DiagnosticService` |

---

## Consideraciones de Seguridad y Buenas Practicas (ISO 27001)

* **Cifrado en Reposo y Proteccion de Claves (DPAPI):**
  * La base SQLite opera cifrada con SQLCipher. La clave maestra local (`%LocalAppData%\BastionPOS\local.key`) se protege con DPAPI de Windows (`dpapi:` + Base64) en `SecurityService.GetLocalKey()`, con migracion transparente de claves heredadas en texto plano.
  * Las claves externas del asistente de IA se guardan cifradas con DPAPI en `%LocalAppData%\BastionPOS\ia.key` mediante `DpapiKeyStore`.
* **Cifrado Autenticado de PII (`AES-256-GCM` + `HKDF`):**
  * Campos sensibles de `Cliente` (`Documento`, `Telefono`, `Direccion`) y credenciales fiscales (`CertificadoPassword`) se cifran con `AES-256-GCM` usando subclaves derivadas por `HKDF-SHA256` (prefijo `v2:`, retrocompatible con lectura `v1`), rechazando manipulaciones con `CryptographicException`.
* **Auditoria Forense Inmutable y Firmas `HMAC-SHA256`:**
  * Cada registro de `Auditorias` calcula su `Hash` SHA-256 encadenando `PreviousHash` bajo `SemaphoreSlim(1,1)`. Ventas, movimientos de caja, pagos, compras y gastos incorporan firma `HMAC-SHA256` verificable desde `AuditoriaView`.
* **Backups Autenticados (`BPOS2`) y Shadow-Copy:**
  * Copias generadas con `VACUUM INTO` parametrizado y cifradas con formato `BPOS2` (`PBKDF2` 600.000 iteraciones + `AES-256-GCM`), incluyendo respaldo oculto automatico en `.shadow` al cerrar caja.
* **Autenticacion y Endurecimiento de Procesos:**
  * Verificacion `BCrypt` con bloqueo por 30 minutos tras 5 intentos fallidos, `SecureString` en memoria y sin puertas traseras fijas.
  * Generacion de `.csr` y `.pfx` en `FiscalConfigViewModel` invocando `openssl` directo via `ProcessStartInfo.ArgumentList` (sin shell) y contrasena por `stdin` sin clave por defecto.
  * API REST cerrada por defecto (`503` sin `ApiRestKey`), autenticada en tiempo constante, solo `GET`, sin `PrecioCosto`, sin CORS `*` y con rate limiting por IP (`429 Too Many Requests`).
* **Privacidad del Asistente IA Opcional:**
  * Desactivado si no hay clave configurada; exige aceptacion del aviso de privacidad (`IaAvisoPrivacidadAceptado`), solo envia resumenes agregados de stock/ventas y nunca accede a nombres de clientes, documentos, cuentas corrientes ni contrasenas.

---

## Desafios Tecnicos y Resoluciones (Troubleshooting)

### 1. Latencias y Caidas en Webservices Fiscales de AFIP/ARCA
* **Desafio:** Las llamadas SOAP a WSAA/WSFE pueden demorar varios segundos o fallar por cortes de conectividad, deteniendo la atencion en caja si se ejecutan dentro de la transaccion de venta.
* **Resolucion:** Desacoplamiento estricto post-commit. `VentaService` confirma stock, caja y auditoria en SQLite, libera bloqueos e invoca `FiscalService.ProcesarFacturaElectronicaAsync` en `Task.Run`. Si falla, la venta conserva `CAE = null` y se reintenta en segundo plano cada 10 minutos o manualmente en `FacturacionPendienteView`.

### 2. Errores `SQLite Error 8` y `SQLite Error 14` con SQLCipher en Windows
* **Desafio:** EF Core Migrations (`MigrateAsync`), el parametro `Password` en el connection string, `ClearAllPools()` en el pipeline de inicio y el modo WAL provocaban bloqueos de solo lectura y fallas de apertura.
* **Resolucion:** Precarga estricta de `e_sqlcipher.dll` y `Batteries_V2.Init()` al inicio de `App.OnStartup`, inyeccion de `PRAGMA key` exclusivamente en `SqliteCipherInterceptor`, sincronizacion DDL en frio mediante `EnsureCreatedAsync` + `SchemaEnsurerService`, `Pooling = false` y `PRAGMA journal_mode=DELETE`.

### 3. Tiempo de Espera Post-Login y Primer Cambio de Panel
* **Desafio:** Al operar con `Pooling = false` en SQLCipher, cada apertura de `DbContext` ejecuta el handshake criptografico de apertura. Ejecutar 17 consultas en conexiones separadas al entrar al Dashboard, validar `BCrypt` en el hilo de UI, correr el respaldo `BPOS2` inmediato y parsear XAML bajo demanda producia demoras visibles tras el login y al abrir cada pestana por primera vez.
* **Resolucion:**
  1. `AuthService` mueve `BCrypt.Verify` a `Task.Run`.
  2. `AnalyticsService.GetDashboardResumenAsync()` y `MainViewModel.RefrescarAlertasAsync()` consolidan las consultas iniciales de 17 aperturas a **2** conexiones unicas `.AsNoTracking()`.
  3. `MainWindow_Loaded` muestra la shell de inmediato, difiere el backup automatico 25 segundos y precalienta progresivamente las vistas habilitadas en `DispatcherPriority.ApplicationIdle` via `CachedViewConverter.PrewarmView`.

### 4. Virtualizacion de Grillas y Consumo de Memoria en WPF
* **Desafio:** Contenedores `ScrollViewer` globales anulaban la virtualizacion de `DataGrid` y la reasignacion forzada de `DataContext` reconstruia el arbol visual al navegar.
* **Resolucion:** `MainWindow` aloja `ContentControl` sin `ScrollViewer` global, `ModernDataGrid` conserva `VirtualizingPanel` con reciclado, `CachedViewConverter` evita reasignar `DataContext` si ya coincide y `AnalyticsService` usa `.AsNoTracking()` y cache TTL.

### 5. Concurrencia en Auditoria y Consistencia en Venta Fraccionada
* **Desafio:** Inserciones concurrentes podian colisionar sobre el ultimo `PreviousHash` y las ventas de productos fraccionados debian reflejarse atomicamente sobre el producto matriz.
* **Resolucion:** `AuditoriaService` serializa el encadenamiento con `SemaphoreSlim(1,1)` dentro de la transaccion; `VentaService` descuenta stock con `UPDATE` SQL directo controlando saldo disponible y propagando la deduccion al `ProductoPadreId`.

---

## Garantia de Calidad (QA) y CI

* **Suite Automatizada (`BastionPOS.Tests`):** 52 casos verificados con xUnit 2.9.3, Moq 4.20.72, EF Core InMemory y SQLite `:memory:` cubriendo:
  * Reglas de dominio (`Producto`, `Cliente`).
  * Criptografia y proteccion de secretos (`SecurityService` `v2:` y DPAPI en `local.key` con migracion transparente, `FileEncryptionService` `BPOS2`, `DpapiKeyStore`).
  * Seguridad de acceso y auditoria (`AuthService` con `BCrypt` y bloqueo, `AuditoriaService` con cadena SHA-256 y deteccion de manipulacion financiera).
  * Motor transaccional y analitica (`VentaService` con stock atomico, rechazo de sobreventa y anulacion; `AnalyticsService` y `FiscalService` excluyendo ventas anuladas).
  * Exportacion CSV anti-inyeccion de formulas, fabrica de proveedores IA y limitador de tasa (`429`) en `ApiRestService`.
* **Integracion Continua:** Pipeline en `.github/workflows/ci.yml` sobre `windows-latest` con .NET 10 ejecutando restauracion, compilacion `Release` y toda la suite de pruebas en `push` y `pull_request`.
