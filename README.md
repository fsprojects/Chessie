[![Issue Stats](http://issuestats.com/github/fsprojects/Chessie/badge/issue)](http://issuestats.com/github/fsprojects/Chessie)
[![Issue Stats](http://issuestats.com/github/fsprojects/Chessie/badge/pr)](http://issuestats.com/github/fsprojects/Chessie)
[![Build status](https://ci.appveyor.com/api/projects/status/bnjmxqvu3yvp389j?svg=true)](https://ci.appveyor.com/project/SteffenForkmann/chessie)
[![Build status](https://travis-ci.org/fsprojects/Chessie.svg?branch=master)](https://travis-ci.org/fsprojects/Chessie)

# Chessie

This project brings railway-oriented programming to .NET.

Chessie is a single-file library (`src/Chessie/ErrorHandling.fs`). Its `Result<'success, 'message>`
type has two cases: `Ok(value, messages)` for the success track, where the messages normally hold
warnings, and `Bad(messages)` for the failure track. The `Chessie.ErrorHandling.Trial` module
provides `ok`/`pass`/`warn`/`fail`, the combinators `bind`, `lift`, `apply`, `collect` and
`either`, the `(|Pass|Warn|Fail|)` pattern, the `trial { }` computation expression and an
`asyncTrial { }` counterpart for asynchronous code. The `Chessie.ErrorHandling.CSharp` namespace
adds extension methods (for example `Match`, `Either`, `Map`, `Collect`, `SucceededWith` and
`FailedWith`) so the same workflows can be composed from C# and VB.NET. See the API reference
linked below for the full list.

## Installation

From NuGet:

    PM> Install-Package Chessie

With Paket, from NuGet: add `nuget Chessie` to `paket.dependencies` and `Chessie` to the
`paket.references` file of your project.

With Paket, as a single file (no package restore needed for the library itself): add the
following line to your `paket.dependencies` file:

    github fsprojects/Chessie src/Chessie/ErrorHandling.fs

and the following line to the `paket.references` file of your project:

    File:ErrorHandling.fs

## Quick start (F#)

```fsharp
open Chessie.ErrorHandling

type Request =
    { Name : string
      EMail : string }

let validate1 input =
    if input.Name = "" then fail "Name must not be blank"
    else ok input

let validate2 input =
    if input.Name.Length > 50 then fail "Name must not be longer than 50 chars"
    else ok input

let canonicalizeEmail input =
    { input with EMail = input.EMail.Trim().ToLower() }

let combinedValidation =
    validate1
    >> bind validate2
    >> (lift canonicalizeEmail)

{ Name = "Scott"; EMail = "SCOTT@CHESSIE.com" } |> combinedValidation
// Ok ({ Name = "Scott"; EMail = "scott@chessie.com" }, [])

{ Name = ""; EMail = "scott@chessie.com" } |> combinedValidation
// Bad ["Name must not be blank"]

{ Name = "Scott"; EMail = "SCOTT@CHESSIE.com" }
|> combinedValidation
|> returnOrFail // unwraps the value, or throws with the failure messages
```

This example is covered by the tests in `tests/Chessie.Tests/SimpleValidation.fs`.
The `trial { }` computation expression is an alternative way to compose the same steps;
see `tests/Chessie.Tests/BuilderTests.fs` and the nightclub tutorials below.

## Quick start (C#)

```csharp
using Chessie.ErrorHandling;
using Chessie.ErrorHandling.CSharp;

public static Result<Person, string> CheckAge(Person p)
{
    if (p.Age < 18)
        return Result<Person, string>.FailWith("Too young!");
    if (p.Age > 40)
        return Result<Person, string>.FailWith("Too old!");
    return Result<Person, string>.Succeed(p);
}

public static Result<decimal, string> CostToEnter(Person p)
{
    return from a in CheckAge(p)
           select a.Gender == Gender.Female ? 0m : 5m;
}
```

`CostToEnter` returns `Ok` with the price on the success track and `Bad` with the failure
messages otherwise. Call `Match(...)` or `Either(...)` to branch on the result, or
`SucceededWith()` / `FailedWith()` to unwrap it. The full version of this sample, including
checks that accumulate all failures instead of stopping at the first one, is in
`tests/Chessie.CSharp.Test/NightClubsValidation.cs`.

## Documentation and tutorials

Documentation site: http://fsprojects.github.io/Chessie

API reference (generated from the XML documentation comments in `ErrorHandling.fs`):
https://fsprojects.github.io/Chessie/reference/index.html

Tutorials (sources in `docs/content`, generated pages on the documentation site):

- [Railway-oriented programming](https://fsprojects.github.io/Chessie/railway.html):
  validation steps connected with `bind` and `lift`, plus logging with `eitherTee`/`successTee`.
- [Combining terminal and non-terminal errors](https://fsprojects.github.io/Chessie/pass-warn-fail.html):
  staying on the success track with `pass`/`warn`, matching with `|Pass|Warn|Fail|`, and
  turning warnings into failures with `failOnWarnings`.
- [A Tale of 3 Nightclubs (F#)](https://fsprojects.github.io/Chessie/a-tale-of-3-nightclubs-fsharp.html):
  fail-fast validation with `trial { }`, and validation that collects every failure with `collect`.
- [A Tale of 3 Nightclubs (C#)](https://fsprojects.github.io/Chessie/a-tale-of-3-nightclubs.html):
  the same example using LINQ query syntax, a `join` for applicative validation, and `Collect()`.

## Samples in the test projects

The test projects double as runnable samples:

- F#: `tests/Chessie.Tests/SimpleValidation.fs`, `tests/Chessie.Tests/NightClubs.fs`,
  `tests/Chessie.Tests/BuilderTests.fs` (computation expressions) and
  `tests/Chessie.Tests/TrialTests.fs` (`ofChoice`, `mapFailure`, `Catch`).
- C#: `tests/Chessie.CSharp.Test/SimpleValidation.cs`,
  `tests/Chessie.CSharp.Test/NightClubsValidation.cs` and
  `tests/Chessie.CSharp.Test/ExtensionsTests.cs`.
- VB.NET: `tests/Chessie.VisualBasic.Tests/SimpleValidation.vb` and
  `tests/Chessie.VisualBasic.Tests/NightClubsValidation.vb`.

## Articles and videos

- Scott Wlaschin, [Railway oriented programming](https://fsharpforfunandprofit.com/posts/recipe-part2/)
  (blog post, the article the F# tutorial above is based on).
- Scott Wlaschin, [Railway Oriented Programming talk page](https://fsharpforfunandprofit.com/rop/)
  (links to the slides and recordings of the talk).
- Slide deck: [Railway Oriented Programming on SlideShare](https://www.slideshare.net/slideshow/railway-oriented-programming/32242318).
- Video: [Railway Oriented Programming on Vimeo](https://vimeo.com/97344498).

## Building and testing

On Windows run `build.cmd`, on Linux/macOS with Mono run `./build.sh`. Both restore Paket
dependencies and run the FAKE script in `build.fsx`. For example `./build.sh RunTests` builds
the solution and runs the NUnit tests, and `./build.sh CleanDocs` regenerates the
documentation in `docs/output`.

## Maintainer(s)

- [@forki](https://github.com/forki)
- [@pblasucci](https://github.com/pblasucci)
- [@mexx](https://github.com/mexx)
- [@theimowski](https://github.com/theimowski)

The default maintainer account for projects under "fsprojects" is [@fsprojectsgit](https://github.com/fsprojectsgit) - F# Community Project Incubation Space (repo management)
