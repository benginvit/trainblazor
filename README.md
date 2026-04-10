# TrainBlazor

A starter Blazor WebAssembly project for learning Blazor development with .NET 8.

## Prerequisites

- [.NET 8 SDK](https://dotnet.microsoft.com/download/dotnet/8.0)

## Getting Started

```bash
cd TrainBlazor
dotnet run
```

Then open your browser at `https://localhost:5001` (or the URL shown in the terminal).

## Project Structure

```
TrainBlazor/
├── Program.cs              # App entry point — configures the WebAssembly host
├── App.razor               # Root component with the router
├── _Imports.razor          # Global @using directives for all components
├── Pages/
│   ├── Index.razor         # Home page (route: /)
│   ├── Counter.razor       # Interactive counter demo (route: /counter)
│   └── FetchData.razor     # Async data fetching demo (route: /fetchdata)
├── Shared/
│   ├── MainLayout.razor    # App shell with sidebar nav
│   └── NavMenu.razor       # Navigation sidebar component
└── wwwroot/
    ├── index.html          # HTML host page
    ├── css/app.css         # Global styles
    └── sample-data/
        └── weather.json    # Sample JSON data for FetchData page
```

## Key Blazor Concepts Covered

| Concept | Where to look |
|---------|--------------|
| Component basics | `Pages/Index.razor` |
| Event handling (`@onclick`) | `Pages/Counter.razor` |
| Data binding & state | `Pages/Counter.razor` |
| Async data fetching | `Pages/FetchData.razor` |
| Layouts | `Shared/MainLayout.razor` |
| Navigation / NavLink | `Shared/NavMenu.razor` |
| Routing (`@page`) | All pages |
| Dependency injection (`@inject`) | `Pages/FetchData.razor` |

## Next Steps

- Add a new page: create `Pages/Todo.razor` with `@page "/todo"`
- Try two-way binding with `@bind` on an `<input>`
- Add a service class and register it in `Program.cs`
- Explore component parameters with `[Parameter]`
