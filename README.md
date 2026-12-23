# Phonebook API

A contacts REST API with JWT authentication and role-based access, built on ASP.NET Core and PostgreSQL.

![.NET 8](https://img.shields.io/badge/.NET-8.0-512BD4) ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1) ![JWT](https://img.shields.io/badge/Auth-JWT-000000)

## Features

- JWT login with two roles: Admin and User
- Only admins can add or delete contacts
- Paged contact list for signed-in users
- Search by name, phone number or email
- Swagger page for trying the API

## Endpoints

| Method | Route | Access |
|---|---|---|
| `POST` | `/api/Account/login` | Anyone |
| `GET` | `/api/Contacts?page=1&pageSize=10` | Signed-in users |
| `POST` | `/api/Contacts` | Admin |
| `DELETE` | `/api/Contacts?id=1` | Admin |
| `GET` | `/api/Contacts/Search?SearchValue=ahmed` | Anyone |

## Structure

- **Phonebook**: controllers and startup
- **Phonebook.Core**: models and interfaces
- **Phonebook.Repository**: EF Core context, migrations and data access
- **Phonebook.Services**: token creation

## Run it locally

You need the .NET 8 SDK and PostgreSQL. Set your own database password in `Phonebook/appsettings.json`, then:

```bash
git clone https://github.com/Salmanhamdy/Phonebook.git
cd Phonebook

dotnet tool install --global dotnet-ef   # once
dotnet ef database update --project Phonebook.Repository --startup-project Phonebook
dotnet run --project Phonebook --launch-profile https
```

Then open `https://localhost:7106/swagger`.

> **Demo login only.** This is a learning project: the login uses a fixed admin account and gives any other name the User role. The JWT key in `appsettings.json` is a local sample. Replace both before using it anywhere real.

## Next steps

- Replace the demo login with ASP.NET Core Identity
- Page contacts in the database instead of in memory
- Add an endpoint for editing contacts
