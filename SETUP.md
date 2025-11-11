# ─────────────────────────────────────────────

# Create base folders and solution

# ─────────────────────────────────────────────

mkdir src,tests;
dotnet new sln -n Server;

# ─────────────────────────────────────────────

# Create main class library projects

# ─────────────────────────────────────────────

dotnet new classlib -f net8.0 -n Server.Domain -o src/Server.Domain;
Remove-Item src/Server.Domain/Class1.cs -Force -ErrorAction SilentlyContinue;

dotnet new classlib -f net8.0 -n Server.Application -o src/Server.Application;
Remove-Item src/Server.Application/Class1.cs -Force -ErrorAction SilentlyContinue;

dotnet new classlib -f net8.0 -n Server.Persistence -o src/Server.Persistence;
Remove-Item src/Server.Persistence/Class1.cs -Force -ErrorAction SilentlyContinue;

dotnet new classlib -f net8.0 -n Server.Infrastructure -o src/Server.Infrastructure;
Remove-Item src/Server.Infrastructure/Class1.cs -Force -ErrorAction SilentlyContinue;

dotnet new classlib -f net8.0 -n Server.Presentation -o src/Server.Presentation;
Remove-Item src/Server.Presentation/Class1.cs -Force -ErrorAction SilentlyContinue;

# ─────────────────────────────────────────────

# Create empty ASP.NET Core WebApi

# ─────────────────────────────────────────────

dotnet new webapi -f net8.0 -n Server.WebApi -o src/Server.WebApi --no-https;
Remove-Item src/Server.WebApi/WeatherForecast.cs,src/Server.WebApi/Controllers -Recurse -Force -ErrorAction SilentlyContinue;

# ─────────────────────────────────────────────

# Add all projects to solution

# ─────────────────────────────────────────────

dotnet sln Server.sln add src/Server.Domain/Server.Domain.csproj;
dotnet sln Server.sln add src/Server.Application/Server.Application.csproj;
dotnet sln Server.sln add src/Server.Persistence/Server.Persistence.csproj;
dotnet sln Server.sln add src/Server.Infrastructure/Server.Infrastructure.csproj;
dotnet sln Server.sln add src/Server.Presentation/Server.Presentation.csproj;
dotnet sln Server.sln add src/Server.WebApi/Server.WebApi.csproj;

# ─────────────────────────────────────────────

# Layered references (Clean Architecture rules)

# ─────────────────────────────────────────────

dotnet add src/Server.Application/Server.Application.csproj reference src/Server.Domain/Server.Domain.csproj;

dotnet add src/Server.Persistence/Server.Persistence.csproj reference src/Server.Application/Server.Application.csproj;
dotnet add src/Server.Persistence/Server.Persistence.csproj reference src/Server.Domain/Server.Domain.csproj;

dotnet add src/Server.Infrastructure/Server.Infrastructure.csproj reference src/Server.Application/Server.Application.csproj;
dotnet add src/Server.Infrastructure/Server.Infrastructure.csproj reference src/Server.Domain/Server.Domain.csproj;

dotnet add src/Server.Presentation/Server.Presentation.csproj reference src/Server.Application/Server.Application.csproj;

dotnet add src/Server.WebApi/Server.WebApi.csproj reference src/Server.Application/Server.Application.csproj;
dotnet add src/Server.WebApi/Server.WebApi.csproj reference src/Server.Persistence/Server.Persistence.csproj;
dotnet add src/Server.WebApi/Server.WebApi.csproj reference src/Server.Infrastructure/Server.Infrastructure.csproj;
dotnet add src/Server.WebApi/Server.WebApi.csproj reference src/Server.Presentation/Server.Presentation.csproj;

# ─────────────────────────────────────────────

# Create empty xUnit test projects

# ─────────────────────────────────────────────

dotnet new xunit -f net8.0 -n Server.Domain.Tests -o tests/Server.Domain.Tests;
Remove-Item tests/Server.Domain.Tests/UnitTest1.cs -Force -ErrorAction SilentlyContinue;
dotnet add tests/Server.Domain.Tests/Server.Domain.Tests.csproj reference src/Server.Domain/Server.Domain.csproj;

dotnet new xunit -f net8.0 -n Server.Application.Tests -o tests/Server.Application.Tests;
Remove-Item tests/Server.Application.Tests/UnitTest1.cs -Force -ErrorAction SilentlyContinue;
dotnet add tests/Server.Application.Tests/Server.Application.Tests.csproj reference src/Server.Application/Server.Application.csproj;

dotnet new xunit -f net8.0 -n Server.Persistence.Tests -o tests/Server.Persistence.Tests;
Remove-Item tests/Server.Persistence.Tests/UnitTest1.cs -Force -ErrorAction SilentlyContinue;
dotnet add tests/Server.Persistence.Tests/Server.Persistence.Tests.csproj reference src/Server.Persistence/Server.Persistence.csproj;

dotnet new xunit -f net8.0 -n Server.Infrastructure.Tests -o tests/Server.Infrastructure.Tests;
Remove-Item tests/Server.Infrastructure.Tests/UnitTest1.cs -Force -ErrorAction SilentlyContinue;
dotnet add tests/Server.Infrastructure.Tests/Server.Infrastructure.Tests.csproj reference src/Server.Infrastructure/Server.Infrastructure.csproj;

dotnet new xunit -f net8.0 -n Server.Presentation.Tests -o tests/Server.Presentation.Tests;
Remove-Item tests/Server.Presentation.Tests/UnitTest1.cs -Force -ErrorAction SilentlyContinue;
dotnet add tests/Server.Presentation.Tests/Server.Presentation.Tests.csproj reference src/Server.Presentation/Server.Presentation.csproj;

dotnet new xunit -f net8.0 -n Server.WebApi.Tests -o tests/Server.WebApi.Tests;
Remove-Item tests/Server.WebApi.Tests/UnitTest1.cs -Force -ErrorAction SilentlyContinue;
dotnet add tests/Server.WebApi.Tests/Server.WebApi.Tests.csproj reference src/Server.WebApi/Server.WebApi.csproj;

# ─────────────────────────────────────────────

# Add test projects to solution

# ─────────────────────────────────────────────

dotnet sln Server.sln add tests/Server.Domain.Tests/Server.Domain.Tests.csproj;
dotnet sln Server.sln add tests/Server.Application.Tests/Server.Application.Tests.csproj;
dotnet sln Server.sln add tests/Server.Persistence.Tests/Server.Persistence.Tests.csproj;
dotnet sln Server.sln add tests/Server.Infrastructure.Tests/Server.Infrastructure.Tests.csproj;
dotnet sln Server.sln add tests/Server.Presentation.Tests/Server.Presentation.Tests.csproj;
dotnet sln Server.sln add tests/Server.WebApi.Tests/Server.WebApi.Tests.csproj;
