Chessie
=======

This project brings railway-oriented programming to .NET.

<div class="row">
  <div class="span1"></div>
  <div class="span6">
    <div class="well well-small" id="nuget">
      The Chessie library can be <a href="https://nuget.org/packages/Chessie">installed from NuGet</a>:
      <pre>PM> Install-Package Chessie</pre>
    </div>
  </div>
  <div class="span1"></div>
</div>

Using Chessie with Paket
------------------------

Chessie is a single-file module, so it's convenient to get it with [Paket GitHub dependencies][deps].
To do so, just add the following line to your `paket.dependencies` file:

    github fsprojects/Chessie src/Chessie/ErrorHandling.fs

and the following line to your `paket.references` file for the desired project:

    File:ErrorHandling.fs

Alternatively, add `nuget Chessie` to your `paket.dependencies` file and `Chessie` to your
`paket.references` file to get Chessie from NuGet with Paket, or use
`Install-Package Chessie` from NuGet directly.


Samples & documentation
-----------------------

Tutorials:

* Read the [railway-oriented programming tutorial](railway.html) to see how to use Chessie
  for validation with `bind`, `lift` and friends.
* [Combining terminal and non-terminal errors](pass-warn-fail.html) shows the `pass`/`warn`/`fail`
  workflow and the `|Pass|Warn|Fail|` pattern.
* [A Tale of 3 Nightclubs in F#](a-tale-of-3-nightclubs-fsharp.html) shows fail-fast validation
  with the `trial { }` computation expression and collecting all failures with `collect`.
* [A Tale of 3 Nightclubs in C#](a-tale-of-3-nightclubs.html) shows the same example with LINQ
  query syntax, a `join` for applicative validation, and `Collect()`.

More samples live in the test projects in the GitHub repository, which double as runnable
examples:

* F#: [SimpleValidation.fs][simple-fs], [NightClubs.fs][nightclubs-fs],
  [BuilderTests.fs][builder-fs] (computation expressions) and [TrialTests.fs][trial-fs]
  (`ofChoice`, `mapFailure`, `Catch`).
* C#: [SimpleValidation.cs][simple-cs], [NightClubsValidation.cs][nightclubs-cs] and
  [ExtensionsTests.cs][extensions-cs].
* VB.NET: [SimpleValidation.vb][simple-vb] and [NightClubsValidation.vb][nightclubs-vb].

The [API Reference](reference/index.html) contains automatically generated documentation for
all types, modules and functions in the library, taken from the XML documentation comments
in `ErrorHandling.fs`. This includes additional brief samples on using most of the functions.


Articles and videos
-------------------

* Blog post: Scott Wlaschin, [Railway oriented programming](https://fsharpforfunandprofit.com/posts/recipe-part2/).
* Talk page with slides and recordings: [Railway Oriented Programming](https://fsharpforfunandprofit.com/rop/).
* Slide deck: [Railway Oriented Programming on SlideShare](https://www.slideshare.net/slideshow/railway-oriented-programming/32242318).
* Video: [Railway Oriented Programming on Vimeo](https://vimeo.com/97344498).

Contributing and copyright
--------------------------

The project is hosted on [GitHub][gh] where you can [report issues][issues], fork 
the project and submit pull requests. If you're adding a new public API, please also 
consider adding [samples][content] that can be turned into a documentation. You might
also want to read the [library design notes][readme] to understand how it works.

The library is available under Apache 2.0 license, which allows modification and 
redistribution for both commercial and non-commercial purposes. For more information see the 
[License file][license] in the GitHub repository. 

  [content]: https://github.com/fsprojects/Chessie/tree/master/docs/content
  [gh]: https://github.com/fsprojects/Chessie
  [issues]: https://github.com/fsprojects/Chessie/issues
  [readme]: https://github.com/fsprojects/Chessie/blob/master/README.md
  [license]: https://github.com/fsprojects/Chessie/blob/master/LICENSE.txt
  [deps]: https://fsprojects.github.io/Paket/github-dependencies.html
  [simple-fs]: https://github.com/fsprojects/Chessie/blob/master/tests/Chessie.Tests/SimpleValidation.fs
  [nightclubs-fs]: https://github.com/fsprojects/Chessie/blob/master/tests/Chessie.Tests/NightClubs.fs
  [builder-fs]: https://github.com/fsprojects/Chessie/blob/master/tests/Chessie.Tests/BuilderTests.fs
  [trial-fs]: https://github.com/fsprojects/Chessie/blob/master/tests/Chessie.Tests/TrialTests.fs
  [simple-cs]: https://github.com/fsprojects/Chessie/blob/master/tests/Chessie.CSharp.Test/SimpleValidation.cs
  [nightclubs-cs]: https://github.com/fsprojects/Chessie/blob/master/tests/Chessie.CSharp.Test/NightClubsValidation.cs
  [extensions-cs]: https://github.com/fsprojects/Chessie/blob/master/tests/Chessie.CSharp.Test/ExtensionsTests.cs
  [simple-vb]: https://github.com/fsprojects/Chessie/blob/master/tests/Chessie.VisualBasic.Tests/SimpleValidation.vb
  [nightclubs-vb]: https://github.com/fsprojects/Chessie/blob/master/tests/Chessie.VisualBasic.Tests/NightClubsValidation.vb
