## About control-toolbox

The **control-toolbox** ecosystem brings together <a href="https://julialang.org" style="display:inline-flex; align-items:center;">
  <img src="https://raw.githubusercontent.com/JuliaLang/julia-logo-graphics/master/images/julia.ico" width="16em" style="margin-right:0.3em;">
  Julia
</a> packages for mathematical control and its applications.  

Three packages cover optimal control together: a modeller, a solver and a collection of problems. They complement each other, and each of them can also be used on its own.

- [OptimalControlModels.jl](https://github.com/control-toolbox/OptimalControlModels.jl) is a modeller: it describes optimal control problems, quantum control included, with a functional API or an abstract syntax close to the mathematics, for any solver or tool.

<p align="right">
  <a href="https://control-toolbox.org/OptimalControlModels.jl">
    <img src="https://img.shields.io/badge/Documentation-OptimalControlModels.jl-blue" alt="Documentation OptimalControlModels.jl">
  </a>
</p>

- [OptimalControl.jl](https://github.com/control-toolbox/OptimalControl.jl) is a solver: it solves optimal control problems defined by ordinary differential equations, by direct and indirect methods, on CPU and GPU.

<p align="right">
  <a href="https://control-toolbox.org/OptimalControl.jl">
    <img src="https://img.shields.io/badge/Documentation-OptimalControl.jl-blue" alt="Documentation OptimalControl.jl">
  </a>
</p>

- [OptimalControlProblems.jl](https://github.com/control-toolbox/OptimalControlProblems.jl) is a collection of optimal control problems, for testing and benchmarking. Each problem is available in one or more modelings (**OptimalControl**, **JuMP**, **ModelingToolkit**), ready to be solved with the solver of your choice.

<p align="right">
  <a href="https://control-toolbox.org/OptimalControlProblems.jl">
    <img src="https://img.shields.io/badge/Documentation-OptimalControlProblems.jl-blue" alt="Documentation OptimalControlProblems.jl">
  </a>
</p>
