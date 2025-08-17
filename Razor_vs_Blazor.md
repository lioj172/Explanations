# Razor vs. Blazor

## Razor

- **Razor** is a templating syntax used in ASP.NET applications.
- It mixes HTML markup with C# code using the `@` symbol.
- Used in:
  - ASP.NET MVC Views (server-side rendering)
  - Razor Pages (server-side, page-focused)

## Blazor

- **Blazor** is a framework that uses Razor syntax to build interactive web UI components with C#.
- Can run:
  - On the server (Blazor Server)
  - On the client (Blazor WebAssembly)
- Builds reusable, interactive components.

## How to Tell If It’s Blazor?

| Feature                        | Razor (MVC/View/Page) | Blazor (Component) |
|---------------------------------|-----------------------|--------------------|
| HTML & C# mix with `@`          | Yes                   | Yes                |
| `@code { ... }` block           | No                    | Yes                |
| `[Parameter]` attribute         | No                    | Yes                |
| `EventCallback<T>`              | No                    | Yes                |
| Component event binding (`@onclick`) | No              | Yes                |

### Details

- **Razor**:
  - Uses `@{ ... }` for inline code blocks.
  - No `[Parameter]` or `EventCallback<T>`.
  - Event handling is done via standard HTML or JavaScript.
- **Blazor**:
  - Uses `@code { ... }` block for C# code and logic.
  - `[Parameter]` marks properties settable by parent components.
  - `EventCallback<T>` enables event communication between components.
  - Supports component event binding like `@onclick`.

## Example Comparison

### Razor View (MVC)
```cshtml
@model IEnumerable<Order>
<table>
    @foreach(var order in Model) {
        <tr>
            <td>@order.Name</td>
        </tr>
    }
</table>
```

### Blazor Component
```razor
@foreach (Order o in Orders) {
    <tr>
        <td>@o.Name</td>
    </tr>
}
@code {
    [Parameter]
    public IEnumerable<Order> Orders { get; set; }
}
```

## Summary

- All Blazor components use Razor syntax, but not all Razor files are Blazor components.
- `@code`, `[Parameter]`, and `EventCallback` are clear indicators of Blazor.