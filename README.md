# CS 185C: ocean modeling with MITgcm

Coursework and a final project from CS 185C at San José State (spring 2025), a class on numerical ocean modeling. The main piece is a regional [MITgcm](https://mitgcm.org) model of the Southern California coast, built and run on a Slurm HPC cluster.

## Final project: does wind cool the Southern California Current?

The question: how much of the cold surface water off Southern California comes from wind-driven upwelling? To test it, I built a regional model of the coast and ran it for one year (2013, a strong upwelling year) twice, once with normal wind forcing and once with the wind turned off, then compared surface temperature between the runs.

What's in the model:

- **Domain:** 135°W to 115°W and 20°N to 42.5°N, on a 240 × 360 grid (1/12° by 1/16°, roughly 7 km), with 50 vertical levels.
- **Inputs:** initial, boundary and atmospheric forcing conditions taken from the ECCO Version 5 ocean state estimate, starting January 15, 2013.
- **Packages:** open boundaries (`obcs`), external forcing (`exf`), KPP vertical mixing (`kpp`), calendar and diagnostics.
- **Run:** 105,120 five-minute steps (one model year), split across 8 MPI processes and submitted with Slurm (`project/run/cs185c16.slm`).

Result: the no-wind run ends up much warmer at the surface across the domain. At a point near the coast, the two runs pull apart within a few months, which shows how much of the coastal cooling comes from wind-driven upwelling. Away from the edges the differences are large; at the open boundaries they're near zero because those values are prescribed. The `project/figures` folder has sea surface temperature movies of both runs.

Building on the course's example configuration, I set up the domain, grid tiling and forcing and ran both experiments. The full step-by-step guide to rebuilding the input files, compiling and running is in [`project/README.md`](project/README.md).

### Layout

```
project/
  code/        compile-time options (SIZE.h, packages.conf, *_OPTIONS.h)
  namelist/    run-time settings (data, data.exf, data.obcs, data.kpp, ...)
  notebooks/   build the grid, bathymetry, initial, boundary and forcing files; analyze results
  run/         Slurm job script
  figures/     SST movies with and without wind
  input/       where the generated binary input files go (not committed)
homework/      weekly assignments (boundary currents, sea level rise, discretization, advection and diffusion, an MITgcm tutorial run)
```

### Running it yourself

You need an MITgcm checkout, a Fortran compiler with MPI, and Python with NumPy, Matplotlib and Cartopy for the notebooks. The ECCO input fields aren't in the repo because of their size, so the input files have to be regenerated with the notebooks before the model can run.

## License

BSD 3-Clause.
