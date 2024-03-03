This page collects inventory files for projects that do not (yet) provide an inventory.

You should download the inventory file, unzip it (!), and add it to your `docs/src/inventories` folder.

[Use these](http://juliadocs.org/DocumenterInterLinks.jl/stable/#Usage), e.g., with 

```julia
links = InterLinks(
    "Julia" => (
        "https://docs.julialang.org/en/v1/",
        joinpath(@__DIR__, "src", "inventories", "Julia.toml")
    ),
)
```

See the [`DocumenterInterLinks.jl` documentation](https://juliadocs.org/DocumenterInterLinks.jl/) for details.

If you cannot edit this wiki but wish to contribute an inventory file, [open an issue](https://github.com/JuliaDocs/DocumenterInterLinks.jl/issues/new) with the project information and an attached inventory file.

---

| Project | Version | Root URL | Inventory File |
|----------|----------|----------|----------|
| [DifferentialEquations.jl](https://github.com/SciML/DifferentialEquations.jl) | v7.8.0 | https://docs.sciml.ai/DiffEqDocs/stable/ | [DifferentialEquations.toml.zip](https://github.com/JuliaDocs/DocumenterInterLinks.jl/files/14387547/DifferentialEquations.toml.zip) |
| [Documenter.jl](https://github.com/JuliaDocs/Documenter.jl) | v1.2.1 | https://documenter.juliadocs.org/v1.2/ | [Documenter.toml.zip](https://github.com/JuliaDocs/DocumenterInterLinks.jl/files/14388467/Documenter.toml.zip) |
| [Julia](https://github.com/JuliaLang/julia) | v1.10.2| https://docs.julialang.org/en/v1/ | [Julia.toml.zip](https://github.com/JuliaDocs/DocumenterInterLinks.jl/files/14473944/Julia.toml.zip) |
| [Julia](https://github.com/JuliaLang/julia) | v1.10.0| (N/A: superseded by v1.10.2) | [Julia.toml.zip](https://github.com/JuliaDocs/DocumenterInterLinks.jl/files/14388557/Julia.toml.zip) |
| [TimerOutputs.jl](https://github.com/KristofferC/TimerOutputs.jl) | v0.5.23 | https://github.com/KristofferC/TimerOutputs.jl | [TimerOutputs.toml.zip](https://github.com/JuliaDocs/DocumenterInterLinks.jl/files/14388558/TimerOutputs.toml.zip) |
