# Appointment Management

[English](README.en.md) · [Español](README.md)

A configurable appointment system for medical, dental, psychology, veterinary and hairdressing practices. C#/.NET 10, Windows Forms and SQL Server with ADO.NET. An optional HTTPS client/server mode separates operators from database access.

## Interactive web showcase

[Open the appointment demo](https://nicolas-giron-sistema-turnos-demo.nicogiron09.chatgpt.site/). This is a web adaptation of the Windows Forms project, using fictional schedules, bookings and partial payments.

The following images show the **original Windows Forms client**, not that web adaptation:

![Weekly Windows Forms calendar with sample appointments](previews/agenda.png)

![Windows Forms payment and balance form](previews/cobros.png)

## Features

- Business type, labels, timezone/currency settings, customers and human/animal patients.
- Professionals, services, working schedules and a weekly calendar.
- Transactional SQL booking with per-professional locking to prevent concurrent overlaps.
- Administrator, Reception, Cashier and Professional roles; professionals see their own calendar.
- Partial payments, balances, idempotency, audited voiding and day/week/month income separated by currency.
- Persistent confirmation-email queue and SMTP STARTTLS; Gmail app passwords are configured outside source.
- Expiring/revocable sessions, attempt lockout and randomly salted PBKDF2 passwords.

## Architecture

| Project | Responsibility |
| --- | --- |
| `SistemaTurnos.Dominio` | Entities without SQL/UI dependencies |
| `SistemaTurnos.Aplicacion` | Use cases, authorization and contracts |
| `SistemaTurnos.Infraestructura.SqlServer` | ADO.NET repositories, transactions and email |
| `SistemaTurnos.Api` | HTTPS server with private token sessions |
| `SistemaTurnos.Infraestructura.Http` | Remote-client contract implementation |
| `SistemaTurnos.WinForms` | Forms and local/remote dependency composition |

Forms depend on Application interfaces. Local SQL composition is for development; remote mode keeps the SQL connection on the server.

## Local development

Requires Windows, .NET SDK 10 and SQL Server/Express/LocalDB. LocalDB is for a trusted Windows development identity. Separate operators should use HTTPS mode with a dedicated server identity and restricted SQL permissions.

1. Open `SistemaTurnos.sln` or a terminal at the repository root.
2. Create an **empty** database with `database/Instalar_LocalDB.sql`, using SSMS or `sqlcmd`. Do not run it against an existing database.
3. Copy `src/SistemaTurnos.WinForms/conexion.example.txt` to `conexion.txt` alongside it and configure the connection; this file is ignored. Alternatively set `SISTEMATURNOS_CONNECTION`.
4. Restore, build and start:

```powershell
dotnet restore SistemaTurnos.sln --locked-mode
dotnet build SistemaTurnos.sln -c Release --no-restore
.\Iniciar.ps1
```

First startup permits administrator creation. Configure professionals, services, schedules and business settings before booking. No real accounts, patients or credentials are distributed.

Back up existing databases before following migrations. The documented latest scripts are `006_ReforzarSeguridad.sql` and optional `007_RolServidorMinimo.sql`. Composite upgrade files overlap: do not blindly execute every SQL file.

## HTTPS client/server

Follow the [server boundary guide](MODO-SERVIDOR-SEGURO.md) for Windows identity, certificate and SQL permissions.

```powershell
.\Iniciar-ClienteSeguro.ps1 -ServidorHttps https://server-name:7443
```

The server requires `SISTEMATURNOS_CONNECTION` and an explicit certificate outside Development. Clients receive no SQL connection string. HTTP and invalid certificates are rejected; no public administrator-creation endpoint exists. Publishing the code alone does not establish this isolation.

## Tests and security

```powershell
.\Validar-Seguridad.ps1
python -m unittest discover -s tools -p 'test_*.py'
# Creates/removes only a randomly named isolated test database:
dotnet run --project tests/SistemaTurnos.Integracion -- --aislada database
# Real TLS with an in-memory ephemeral CA; no installed certificate:
.\tools\Probar-Https.ps1
```

Actions restores locked dependencies with mandatory NuGet auditing, builds and checks application/HTTP/real SQL/HTTPS behavior. Recorded local evidence includes 81 application checks, 23 in-memory HTTP checks, seven notice-comparison checks and a ten-form smoke test. SQL tests require an accessible server; LocalDB depends on the process identity. These are documented results, not new executions for this translation. See [tests](PRUEBAS.md) and [security audit](AUDITORIA-SEGURIDAD.md).

Do not commit passwords, private certificates, databases, backups, logs or connection files. Revoke exposed credentials at their provider. MFA and direct Internet exposure are not implemented deployment features.

## Documentation

- [Secure server mode](MODO-SERVIDOR-SEGURO.md), [security](AUDITORIA-SEGURIDAD.md), [dependency snapshot](AUDITORIA-DEPENDENCIAS.json), [privacy/history](AUDITORIA-PRIVACIDAD.md)
- [Weekly schedule](AGENDA-SEMANAL.md), [working hours/Gmail](HORARIOS-Y-GMAIL.md), [roles/payments](ROLES-Y-COBROS.md), [forms](FORMULARIOS.md)
- [Development instructions](DESARROLLO.md)

Detailed guides retain their original language. The layered design draws on [Body Sport Gym](https://github.com/HiroNk11/Sistema-de-Gimnasios-C---ADO.NET), with independent contracts and an optional server boundary.
