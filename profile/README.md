# Welcome to control-toolbox!

The **control-toolbox** ecosystem brings together [Julia](https://julialang.org) packages for mathematical control and its applications.

Three packages cover optimal control together: a modeller, a solver and a collection of problems. They complement each other, and each of them can also be used on its own.

<div align="center">
<table>
  <tr>
    <td align="center" valign="top" width="33%">
      <a href="https://github.com/control-toolbox/OptimalControlModels.jl"><img src="https://raw.githubusercontent.com/control-toolbox/control-toolbox.github.io/main/docs/public/assets/img/packages/OptimalControlModels.svg" alt="OptimalControlModels.jl logo" width="120"></a><br>
      <b><a href="https://github.com/control-toolbox/OptimalControlModels.jl">OptimalControlModels.jl</a></b><br>
      <em>Modeller</em><br><br>
      <a href="https://control-toolbox.org/OptimalControlModels.jl/stable/"><img src="https://img.shields.io/badge/docs-stable-blue.svg" alt="Documentation of OptimalControlModels.jl"></a>
    </td>
    <td align="center" valign="top" width="33%">
      <a href="https://github.com/control-toolbox/OptimalControl.jl"><img src="https://raw.githubusercontent.com/control-toolbox/control-toolbox.github.io/main/docs/public/assets/img/packages/OptimalControl.svg" alt="OptimalControl.jl logo" width="120"></a><br>
      <b><a href="https://github.com/control-toolbox/OptimalControl.jl">OptimalControl.jl</a></b><br>
      <em>Solver</em><br><br>
      <a href="https://control-toolbox.org/OptimalControl.jl/stable/"><img src="https://img.shields.io/badge/docs-stable-blue.svg" alt="Documentation of OptimalControl.jl"></a>
    </td>
    <td align="center" valign="top" width="33%">
      <a href="https://github.com/control-toolbox/OptimalControlProblems.jl"><img src="https://raw.githubusercontent.com/control-toolbox/control-toolbox.github.io/main/docs/public/assets/img/packages/OptimalControlProblems.svg" alt="OptimalControlProblems.jl logo" width="120"></a><br>
      <b><a href="https://github.com/control-toolbox/OptimalControlProblems.jl">OptimalControlProblems.jl</a></b><br>
      <em>Collection of problems</em><br><br>
      <a href="https://control-toolbox.org/OptimalControlProblems.jl/stable/"><img src="https://img.shields.io/badge/docs-stable-blue.svg" alt="Documentation of OptimalControlProblems.jl"></a>
    </td>
  </tr>
</table>
</div>

- [OptimalControlModels.jl](https://github.com/control-toolbox/OptimalControlModels.jl) is a **modeller**: it describes optimal control problems, quantum control included, with a functional API or an abstract syntax close to the mathematics, for any solver or tool.
- [OptimalControl.jl](https://github.com/control-toolbox/OptimalControl.jl) is a **solver**: it solves optimal control problems defined by ordinary differential equations, by direct and indirect methods, on CPU and GPU.
- [OptimalControlProblems.jl](https://github.com/control-toolbox/OptimalControlProblems.jl) is a **collection of optimal control problems**, for testing and benchmarking. Each problem is available in one or more modelings (**OptimalControl**, **OptimalControlModels**, **JuMP**, **ModelingToolkit**), ready to be solved with the solver of your choice.

## Documentation

Each package has its own documentation, linked from the cards above. To learn how to define and solve optimal control problems in Julia, start with the documentation of [OptimalControl.jl](https://control-toolbox.org/OptimalControl.jl/stable/), which includes:

- step-by-step examples of optimal control problems;
- guides on problem definition, solver initialisation, solution plotting, and Hamiltonian flow;
- tutorials on combining direct and indirect methods, and on working with discretised problems;
- applications in the calculus of variations, MRI, space mechanics, and more.

To describe optimal control problems whatever the solver, see the documentation of [OptimalControlModels.jl](https://control-toolbox.org/OptimalControlModels.jl/stable/). For a collection of benchmark problems that you can discretise and solve with the solver of your choice, see the documentation of [OptimalControlProblems.jl](https://control-toolbox.org/OptimalControlProblems.jl/stable/).

## Installation

To install **OptimalControl.jl** please <a href="https://docs.julialang.org/en/v1/manual/getting-started/">open
Julia's interactive session (known as REPL)</a> and press <kbd>]</kbd> key in the REPL to use the package mode, then add the package:

```julia
julia> ]
pkg> add OptimalControl
```

The other packages are installed the same way, with `add OptimalControlModels` or `add OptimalControlProblems`.

> [!TIP]
> If you are new to Julia, please follow these [guidelines](https://github.com/orgs/control-toolbox/discussions/64).

> [!NOTE]
> Sometimes the above command can fail due to the default Julia registry ('General') not being installed.
> You can check that the registry is installed with
> 
> ```shell
> pkg> registry st
> Registry Status 
> [23338594] General (https://github.com/JuliaRegistries/General.git)
> ```
> 
> If the General registry is missing, simply add it
> 
> ```shell
> pkg> registry add General
> ```
> 
> then retry the `add` command.

## Main repositories

The control-toolbox [repositories](https://github.com/orgs/control-toolbox/repositories?type=all) include the three main packages presented above, and also more internal packages:

* [CTBase.jl](https://github.com/control-toolbox/CTBase.jl): fundamentals of the control-toolbox ecosystem
* [CTDirect.jl](https://github.com/control-toolbox/CTDirect.jl): direct transcription of an optimal control problem and resolution
* [CTFlows.jl](https://github.com/control-toolbox/CTFlows.jl): classical flow, Hamiltonian flow, flow from optimal control problem
* [CTLie.jl](https://github.com/control-toolbox/CTLie.jl): differential geometry for Hamiltonian optimal control (Lie derivatives, Poisson brackets, Hamiltonian lifts)
* [CTModels.jl](https://github.com/control-toolbox/CTModels.jl): models of optimal control problem, solution
* [CTParser.jl](https://github.com/control-toolbox/CTParser.jl): parser to define an optimal control problem with an abstract syntax
* [CTSolvers.jl](https://github.com/control-toolbox/CTSolvers.jl): solvers for the control-toolbox ecosystem

| **Package**               | **Version**                                  | **CI Status**                        | **Coverage**                               | **Documentation** |
:---------------------------|:---------------------------------------------|:-------------------------------------|:-------------------------------------------|:------------------|
| OptimalControlModels.jl   | [![Version][version-om-img]][version-om-url] | [![CI Status][ci-om-img]][ci-om-url] | [![Covering Status][co-om-img]][co-om-url] | [![Doc stable][doc-om-stable-img]][doc-om-stable-url] [![Doc dev][doc-om-dev-img]][doc-om-dev-url] |
| OptimalControl.jl         | [![Version][version-oc-img]][version-oc-url] | [![CI Status][ci-oc-img]][ci-oc-url] | [![Covering Status][co-oc-img]][co-oc-url] | [![Doc stable][doc-oc-stable-img]][doc-oc-stable-url] [![Doc dev][doc-oc-dev-img]][doc-oc-dev-url] |
| OptimalControlProblems.jl | [![Version][version-op-img]][version-op-url] | [![CI Status][ci-op-img]][ci-op-url] | [![Covering Status][co-op-img]][co-op-url] | [![Doc stable][doc-op-stable-img]][doc-op-stable-url] [![Doc dev][doc-op-dev-img]][doc-op-dev-url] |
| CTBase.jl                 | [![Version][version-ba-img]][version-ba-url] | [![CI Status][ci-ba-img]][ci-ba-url] | [![Covering Status][co-ba-img]][co-ba-url] | [![Doc stable][doc-ba-stable-img]][doc-ba-stable-url] [![Doc dev][doc-ba-dev-img]][doc-ba-dev-url] |
| CTDirect.jl               | [![Version][version-di-img]][version-di-url] | [![CI Status][ci-di-img]][ci-di-url] | [![Covering Status][co-di-img]][co-di-url] | [![Doc stable][doc-di-stable-img]][doc-di-stable-url] [![Doc dev][doc-di-dev-img]][doc-di-dev-url] |
| CTFlows.jl                | [![Version][version-fl-img]][version-fl-url] | [![CI Status][ci-fl-img]][ci-fl-url] | [![Covering Status][co-fl-img]][co-fl-url] | [![Doc stable][doc-fl-stable-img]][doc-fl-stable-url] [![Doc dev][doc-fl-dev-img]][doc-fl-dev-url] |
| CTLie.jl                  | [![Version][version-li-img]][version-li-url] | [![CI Status][ci-li-img]][ci-li-url] | [![Covering Status][co-li-img]][co-li-url] | [![Doc stable][doc-li-stable-img]][doc-li-stable-url] [![Doc dev][doc-li-dev-img]][doc-li-dev-url] |
| CTModels.jl               | [![Version][version-mo-img]][version-mo-url] | [![CI Status][ci-mo-img]][ci-mo-url] | [![Covering Status][co-mo-img]][co-mo-url] | [![Doc stable][doc-mo-stable-img]][doc-mo-stable-url] [![Doc dev][doc-mo-dev-img]][doc-mo-dev-url] |
| CTParser.jl               | [![Version][version-pa-img]][version-pa-url] | [![CI Status][ci-pa-img]][ci-pa-url] | [![Covering Status][co-pa-img]][co-pa-url] | [![Doc stable][doc-pa-stable-img]][doc-pa-stable-url] [![Doc dev][doc-pa-dev-img]][doc-pa-dev-url] |
| CTSolvers.jl              | [![Version][version-so-img]][version-so-url] | [![CI Status][ci-so-img]][ci-so-url] | [![Covering Status][co-so-img]][co-so-url] | [![Doc stable][doc-so-stable-img]][doc-so-stable-url] [![Doc dev][doc-so-dev-img]][doc-so-dev-url] |

## Contributing

[issue-url]: https://github.com/issues?q=is%3Aopen%20is%3Aissue%20user%3Acontrol-toolbox%20archived%3Afalse%20-repo%3Acontrol-toolbox%2Fbocop
[first-good-issue-url]: https://github.com/issues?q=is%3Aopen+is%3Aissue+user%3Acontrol-toolbox+archived%3Afalse+-repo%3Acontrol-toolbox%2Fbocop+label%3A"good+first+issue"

Any contributions are welcome, check out [how to contribute to a Github project](https://docs.github.com/en/get-started/exploring-projects-on-github/contributing-to-a-project). 
If it is your first contribution, you can also check [this first contribution tutorial](https://github.com/firstcontributions/first-contributions).
You can find first good issues (if any 🙂) [here][first-good-issue-url] and the list of control-toolbox issues at the [control-toolbox list of issues][issue-url].

For any package, if you think you found a bug or if you have a feature request or suggestion, feel free to open an issue.
Before opening a pull request, start an issue or a discussion on the topic, please.
If you want to ask a question, feel free to start a [discussion](https://github.com/orgs/control-toolbox/discussions).

>[!NOTE]
> If you want to add an application or a package to the control-toolbox ecosystem, please follow this [set up tutorial](https://github.com/orgs/control-toolbox/discussions/65).

## Citing us

If you use one of these packages in your work, please cite it:

- **OptimalControl.jl**: see [how to cite it](https://github.com/control-toolbox/OptimalControl.jl?tab=readme-ov-file#citing-us).
- **OptimalControlProblems.jl**: see [how to cite it](https://github.com/control-toolbox/OptimalControlProblems.jl?tab=readme-ov-file#citing-us), or use its [Zenodo record](https://doi.org/10.5281/zenodo.17013180).

## Misc

- <picture><source srcset="https://raw.githubusercontent.com/control-toolbox/control-toolbox.github.io/main/docs/public/assets/img/ct-logo-white.svg" media="(prefers-color-scheme: dark)"><img src="https://raw.githubusercontent.com/control-toolbox/control-toolbox.github.io/main/docs/public/assets/img/ct-logo.svg" alt="ct logo" width=40></picture> calligraphy by [Alain Hurtig](https://www.alain.les-hurtig.org)
- [bocop](https://github.com/control-toolbox/bocop): Bocop3, a direct solver for optimal control problem developed in C++
- [control-toolbox wiki](https://github.com/control-toolbox/control-toolbox.github.io/wiki)

<!-- Badge definitions of the table above -->

[version-om-img]: https://juliahub.com/docs/General/OptimalControlModels/stable/version.svg
[version-om-url]: https://juliahub.com/ui/Packages/General/OptimalControlModels
[ci-om-img]: https://github.com/control-toolbox/OptimalControlModels.jl/actions/workflows/CI.yml/badge.svg?branch=main
[ci-om-url]: https://github.com/control-toolbox/OptimalControlModels.jl/actions/workflows/CI.yml?query=branch%3Amain
[co-om-img]: https://codecov.io/gh/control-toolbox/OptimalControlModels.jl/branch/main/graph/badge.svg
[co-om-url]: https://codecov.io/gh/control-toolbox/OptimalControlModels.jl
[doc-om-dev-img]: https://img.shields.io/badge/docs-dev-8A2BE2.svg
[doc-om-dev-url]: https://control-toolbox.org/OptimalControlModels.jl/dev/
[doc-om-stable-img]: https://img.shields.io/badge/docs-stable-blue.svg
[doc-om-stable-url]: https://control-toolbox.org/OptimalControlModels.jl/stable/

[version-oc-img]: https://juliahub.com/docs/General/OptimalControl/stable/version.svg
[version-oc-url]: https://juliahub.com/ui/Packages/General/OptimalControl
[ci-oc-img]: https://github.com/control-toolbox/OptimalControl.jl/actions/workflows/CI.yml/badge.svg?branch=main
[ci-oc-url]: https://github.com/control-toolbox/OptimalControl.jl/actions/workflows/CI.yml?query=branch%3Amain
[co-oc-img]: https://codecov.io/gh/control-toolbox/OptimalControl.jl/branch/main/graph/badge.svg
[co-oc-url]: https://codecov.io/gh/control-toolbox/OptimalControl.jl
[doc-oc-dev-img]: https://img.shields.io/badge/docs-dev-8A2BE2.svg
[doc-oc-dev-url]: https://control-toolbox.org/OptimalControl.jl/dev/
[doc-oc-stable-img]: https://img.shields.io/badge/docs-stable-blue.svg
[doc-oc-stable-url]: https://control-toolbox.org/OptimalControl.jl/stable/

[version-op-img]: https://juliahub.com/docs/General/OptimalControlProblems/stable/version.svg
[version-op-url]: https://juliahub.com/ui/Packages/General/OptimalControlProblems
[ci-op-img]: https://github.com/control-toolbox/OptimalControlProblems.jl/actions/workflows/CI.yml/badge.svg?branch=main
[ci-op-url]: https://github.com/control-toolbox/OptimalControlProblems.jl/actions/workflows/CI.yml?query=branch%3Amain
[co-op-img]: https://codecov.io/gh/control-toolbox/OptimalControlProblems.jl/branch/main/graph/badge.svg
[co-op-url]: https://codecov.io/gh/control-toolbox/OptimalControlProblems.jl
[doc-op-dev-img]: https://img.shields.io/badge/docs-dev-8A2BE2.svg
[doc-op-dev-url]: https://control-toolbox.org/OptimalControlProblems.jl/dev/
[doc-op-stable-img]: https://img.shields.io/badge/docs-stable-blue.svg
[doc-op-stable-url]: https://control-toolbox.org/OptimalControlProblems.jl/stable/

[version-ba-img]: https://juliahub.com/docs/General/CTBase/stable/version.svg
[version-ba-url]: https://juliahub.com/ui/Packages/General/CTBase
[ci-ba-img]: https://github.com/control-toolbox/CTBase.jl/actions/workflows/CI.yml/badge.svg?branch=main
[ci-ba-url]: https://github.com/control-toolbox/CTBase.jl/actions/workflows/CI.yml?query=branch%3Amain
[co-ba-img]: https://codecov.io/gh/control-toolbox/CTBase.jl/branch/main/graph/badge.svg
[co-ba-url]: https://codecov.io/gh/control-toolbox/CTBase.jl
[doc-ba-dev-img]: https://img.shields.io/badge/docs-dev-8A2BE2.svg
[doc-ba-dev-url]: https://control-toolbox.org/CTBase.jl/dev/
[doc-ba-stable-img]: https://img.shields.io/badge/docs-stable-blue.svg
[doc-ba-stable-url]: https://control-toolbox.org/CTBase.jl/stable/

[version-di-img]: https://juliahub.com/docs/General/CTDirect/stable/version.svg
[version-di-url]: https://juliahub.com/ui/Packages/General/CTDirect
[ci-di-img]: https://github.com/control-toolbox/CTDirect.jl/actions/workflows/CI.yml/badge.svg?branch=main
[ci-di-url]: https://github.com/control-toolbox/CTDirect.jl/actions/workflows/CI.yml?query=branch%3Amain
[co-di-img]: https://codecov.io/gh/control-toolbox/CTDirect.jl/branch/main/graph/badge.svg
[co-di-url]: https://codecov.io/gh/control-toolbox/CTDirect.jl
[doc-di-dev-img]: https://img.shields.io/badge/docs-dev-8A2BE2.svg
[doc-di-dev-url]: https://control-toolbox.org/CTDirect.jl/dev/
[doc-di-stable-img]: https://img.shields.io/badge/docs-stable-blue.svg
[doc-di-stable-url]: https://control-toolbox.org/CTDirect.jl/stable/

[version-fl-img]: https://juliahub.com/docs/General/CTFlows/stable/version.svg
[version-fl-url]: https://juliahub.com/ui/Packages/General/CTFlows
[ci-fl-img]: https://github.com/control-toolbox/CTFlows.jl/actions/workflows/CI.yml/badge.svg?branch=main
[ci-fl-url]: https://github.com/control-toolbox/CTFlows.jl/actions/workflows/CI.yml?query=branch%3Amain
[co-fl-img]: https://codecov.io/gh/control-toolbox/CTFlows.jl/branch/main/graph/badge.svg
[co-fl-url]: https://codecov.io/gh/control-toolbox/CTFlows.jl
[doc-fl-dev-img]: https://img.shields.io/badge/docs-dev-8A2BE2.svg
[doc-fl-dev-url]: https://control-toolbox.org/CTFlows.jl/dev/
[doc-fl-stable-img]: https://img.shields.io/badge/docs-stable-blue.svg
[doc-fl-stable-url]: https://control-toolbox.org/CTFlows.jl/stable/

[version-li-img]: https://juliahub.com/docs/General/CTLie/stable/version.svg
[version-li-url]: https://juliahub.com/ui/Packages/General/CTLie
[ci-li-img]: https://github.com/control-toolbox/CTLie.jl/actions/workflows/CI.yml/badge.svg?branch=main
[ci-li-url]: https://github.com/control-toolbox/CTLie.jl/actions/workflows/CI.yml?query=branch%3Amain
[co-li-img]: https://codecov.io/gh/control-toolbox/CTLie.jl/branch/main/graph/badge.svg
[co-li-url]: https://codecov.io/gh/control-toolbox/CTLie.jl
[doc-li-dev-img]: https://img.shields.io/badge/docs-dev-8A2BE2.svg
[doc-li-dev-url]: https://control-toolbox.org/CTLie.jl/dev/
[doc-li-stable-img]: https://img.shields.io/badge/docs-stable-blue.svg
[doc-li-stable-url]: https://control-toolbox.org/CTLie.jl/stable/

[version-mo-img]: https://juliahub.com/docs/General/CTModels/stable/version.svg
[version-mo-url]: https://juliahub.com/ui/Packages/General/CTModels
[ci-mo-img]: https://github.com/control-toolbox/CTModels.jl/actions/workflows/CI.yml/badge.svg?branch=main
[ci-mo-url]: https://github.com/control-toolbox/CTModels.jl/actions/workflows/CI.yml?query=branch%3Amain
[co-mo-img]: https://codecov.io/gh/control-toolbox/CTModels.jl/branch/main/graph/badge.svg
[co-mo-url]: https://codecov.io/gh/control-toolbox/CTModels.jl
[doc-mo-dev-img]: https://img.shields.io/badge/docs-dev-8A2BE2.svg
[doc-mo-dev-url]: https://control-toolbox.org/CTModels.jl/dev/
[doc-mo-stable-img]: https://img.shields.io/badge/docs-stable-blue.svg
[doc-mo-stable-url]: https://control-toolbox.org/CTModels.jl/stable/

[version-pa-img]: https://juliahub.com/docs/General/CTParser/stable/version.svg
[version-pa-url]: https://juliahub.com/ui/Packages/General/CTParser
[ci-pa-img]: https://github.com/control-toolbox/CTParser.jl/actions/workflows/CI.yml/badge.svg?branch=main
[ci-pa-url]: https://github.com/control-toolbox/CTParser.jl/actions/workflows/CI.yml?query=branch%3Amain
[co-pa-img]: https://codecov.io/gh/control-toolbox/CTParser.jl/branch/main/graph/badge.svg
[co-pa-url]: https://codecov.io/gh/control-toolbox/CTParser.jl
[doc-pa-dev-img]: https://img.shields.io/badge/docs-dev-8A2BE2.svg
[doc-pa-dev-url]: https://control-toolbox.org/CTParser.jl/dev/
[doc-pa-stable-img]: https://img.shields.io/badge/docs-stable-blue.svg
[doc-pa-stable-url]: https://control-toolbox.org/CTParser.jl/stable/

[version-so-img]: https://juliahub.com/docs/General/CTSolvers/stable/version.svg
[version-so-url]: https://juliahub.com/ui/Packages/General/CTSolvers
[ci-so-img]: https://github.com/control-toolbox/CTSolvers.jl/actions/workflows/CI.yml/badge.svg?branch=main
[ci-so-url]: https://github.com/control-toolbox/CTSolvers.jl/actions/workflows/CI.yml?query=branch%3Amain
[co-so-img]: https://codecov.io/gh/control-toolbox/CTSolvers.jl/branch/main/graph/badge.svg
[co-so-url]: https://codecov.io/gh/control-toolbox/CTSolvers.jl
[doc-so-dev-img]: https://img.shields.io/badge/docs-dev-8A2BE2.svg
[doc-so-dev-url]: https://control-toolbox.org/CTSolvers.jl/dev/
[doc-so-stable-img]: https://img.shields.io/badge/docs-stable-blue.svg
[doc-so-stable-url]: https://control-toolbox.org/CTSolvers.jl/stable/
