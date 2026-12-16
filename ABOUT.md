## About control-toolbox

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
