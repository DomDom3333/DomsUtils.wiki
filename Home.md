# DomsUtils

A curated collection of utilities used across several .NET projects. The solution bundles data structures, caching helpers and asynchronous tooling so they can be consumed from a single package.

## Modules

- **[BiMap](DataStructures-BiMap.md)** – bidirectional dictionaries with JSON support and observable variants.
- **[CircularBuffer](DataStructures-CircularBuffer-Base.md)** – fixed size queue offering constant time operations.
- **[Caching](Services-Caching.md)** – memory, file and S3 based caches with hybrid compositions and migration helpers.
- **[Pipeline](Services-Pipeline.md)** – composable channel pipeline for asynchronous workloads with built‑in block modifiers.
- **[Async Utils](Tooling-Async.md)** – helpers for running delegates with retries and timeouts.
- **[Enumerable Extensions](Tooling-ExtensionMethods.md)** – LINQ style helpers for `IEnumerable<T>`.

## Getting Started

Requires **.NET 9** or later.

```bash
# clone and build
git clone https://github.com/DomDom3333/DomsUtils.git
cd DomsUtils
 dotnet build
```

Reference `DomsUtils/DomsUtils.csproj` from your project or copy the built DLL.

## Quick Examples

### BiMap
```csharp
using DomsUtils.DataStructures.BiMap.Base;
var map = new BiMap<int,string> { {1,"one"}, {2,"two"} };
Console.WriteLine(map["two"]); // prints 2
```

### CircularBuffer
```csharp
var buf = new CircularBuffer<int>(4);
buf.EnqueueOverwrite(1);
buf.TryEnqueue(2);
```

See the module guides linked above for in depth explanations and more samples.

## Testing

Run the unit tests from the solution root:

```bash
 dotnet test -v q
```

## [License](License.md)
