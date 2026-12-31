# StatisticalRethinkingJulia

Julia versions of the models and code in [Statistical Rethinking](https://xcelab.net/rm/statistical-rethinking/) (2nd edition) by Richard McElreath, as [Pluto](https://plutojl.org) notebooks that follow the book chapter by chapter.

## Notebook projects

There is one project for each sampler:

| Project | Sampler | Choose it to |
|:--|:--|:--|
| [StatisticalRethinkingCmdStanPluto.jl](https://github.com/StatisticalRethinkingJulia/StatisticalRethinkingCmdStanPluto.jl) | [CmdStan.jl](https://github.com/StanJulia/CmdStan.jl) | follow the book with Stan models (needs a CmdStan installation) |
| [StatisticalRethinkingDHMCPluto.jl](https://github.com/StatisticalRethinkingJulia/StatisticalRethinkingDHMCPluto.jl) | [DynamicHMC.jl](https://github.com/tpapp/DynamicHMC.jl) | see the models written out in Julia, without a modelling language |
| [StatisticalRethinkingTuringPluto.jl](https://github.com/StatisticalRethinkingJulia/StatisticalRethinkingTuringPluto.jl) | [Turing.jl](https://github.com/TuringLang/Turing.jl) | use a probabilistic programming language in Julia |

To get started, pick a project and follow the installation steps in its README.

## Packages

* [StatisticalRethinking.jl](https://github.com/StatisticalRethinkingJulia/StatisticalRethinking.jl) has the datasets and the functions that the three projects share. Its [documentation](https://statisticalrethinkingjulia.github.io/StatisticalRethinking.jl/dev/) covers using each sampler and the results per chapter.
* [StatBookSuiteTools.jl](https://github.com/StatisticalRethinkingJulia/StatBookSuiteTools.jl) has the code shared with the notebook suites for other books. You don't need to install it yourself.

## Related organizations

* [RegressionAndOtherStoriesJulia](https://github.com/RegressionAndOtherStoriesJulia): *Regression and Other Stories*
* [ARMModelingJulia](https://github.com/ARMModelingJulia): *Data Analysis Using Regression and Multilevel/Hierarchical Models*
* [BayesianWorkflowCmdStanJulia](https://github.com/BayesianWorkflowCmdStanJulia): *Bayesian Workflow*

## Questions

Questions and suggestions are welcome. Please open an [issue](https://github.com/StatisticalRethinkingJulia/StatisticalRethinking.jl/issues).

This work would not have been possible without Richard McElreath's book. The author has supported it and gave permission to use the datasets.
