+++
title = "JoinSheets"
+++

# About the Project

JoinSheets is a browser-based table builder. It joins flat tables on a key,
computes fields, and exports the result in table form.

## Where to Start?

Start with the [Quick Start](https://joinsheets.github.io/docs/quick-start/)
section, or jump straight to the documentation section you need.

{{< button "/docs/quick-start/" "Quick Start" >}}
{{< button "/docs/user-guide/" "User Guide" >}}
{{< button "/docs/cookbook/" "Cookbook" >}}
{{< button "/docs/developers/" "Developer Docs" >}}

## What JoinSheets Can Do

{{< grid "3" >}}
{{< column >}}
<span class="feature-title">Joins tables</span>
Combines data sources by key using set operations --
union, subtraction, intersection, and more.
{{< /column >}}
{{< column >}}
<span class="feature-title">Supports types</span>
Text, dates, numbers, booleans, or empty values -- data is typed,
validated, and formatted automatically.
{{< /column >}}
{{< column >}}
<span class="feature-title">Computes fields</span>
Aggregation, formulas, merging data from multiple sources,
priority-based collision resolution.
{{< /column >}}
{{< column >}}
<span class="feature-title">Works the table</span>
Search, sort, group, and filter the working slice of data
right on screen, in the browser.
{{< /column >}}
{{< column >}}
<span class="feature-title">End to end</span>
Data comes in and goes out as tables: import from Excel,
process it in the browser, export back to Excel.
{{< /column >}}
{{< /grid >}}

## Best Qualities of JoinSheets

- **Simple** -- just download the repository, open `index.html`, and get to work!
- **Vanilla** -- written in plain JS, no frameworks.
- **Lightweight** -- no package manager, bundler, build, or install required.
- **Self-contained** -- no external dependencies or third-party libraries.
- **Serverless** -- everything runs locally; data never leaves the user's machine.
- **Cross-platform** -- works in any modern browser, on any operating system.
- **Safe** -- JoinSheets only reads files -- the source data is never changed.
- **Private** -- user data is never sent anywhere and is never tracked.
- **Open** -- the code is open under the Apache-2.0 license: read it, fork it, propose your own changes.

## Join JoinSheets

If you want to dig deeper, or you're thinking about contributing to the
project -- start with the course
[**"Boosting JS Project Performance with Rust"**](https://joinsheets.github.io/JoinSheetsRoast/).

{{< block "grid-2" >}}
{{< column >}}
![JavaScript, a tour of language concepts, and a Rust bonus track](/images/homepage-banner.svg)
{{< /column >}}

{{< column >}}
An advanced course for practicing web developers, built on the JoinSheets
codebase itself. By the end of the course you'll be able to read the
project's code, understand how it works under the hood, find performance
bottlenecks with DevTools, and speed up applications using Rust and
WebAssembly.

{{< button "https://joinsheets.github.io/JoinSheetsRoast/" "Start the Course" >}}

{{< /column >}}
{{< /block >}}
