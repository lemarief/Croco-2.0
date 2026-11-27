# CROCO Coding Rules

**Fortran 2008, GPU-Ready, C-Interoperable**

## Purpose and scope

This document defines the coding rules for the rewrite of the croco ocean model. Its goals are, in order of priority:

1.  **Correctness and readability**: any team member must be able to read and review any part of the code.

2.  **Modularity**: each package serves a well-defined purpose expressed by an API, and possibly provides one or several implementations. External functionality is accessible through the API of other packages, independently from a specific implementation.

3.  **Performance and portability** across compilers and architectures. Computational kernels must be offloadable to GPUs without structural refactoring.

4.  **Interoperability**: the low-level model routines must be drivable from other languages (C, C++, Python, …) by enforcing C-interoperability.

5.  **Genericity**: to the extent allowed by Fortran, a given feature works with a variety of variants (e.g. input types).

6.  **Keep It Simple, Stupid (KISS) principle**: prefer simple, explicit, and easily understandable Fortran code over unnecessarily complex or clever implementations. The code should be easy to read, debug, maintain, and verify.

## Normative vocabulary

The words <span class="smallcaps">must</span>, <span class="smallcaps">must not</span>, <span class="smallcaps">should</span>, <span class="smallcaps">should not</span> and <span class="smallcaps">may</span> are used as in RFC 2119. Every rule has an identifier (e.g. `[K1]`) so that code reviews and issue trackers can refer to it. Deviations from a <span class="smallcaps">must</span> rule require written approval from the maintainers and a comment in the code citing the rule identifier and the justification.

## Language standard

**[L1] MUST** Code must conform to the **Fortran 2008** standard. Fortran 2018 features, compiler extensions and vendor-specific intrinsics must not be used, unless explicitly listed in this document.

**[L2] MUST** Every source file must compile without warnings with the strict-standard flags listed in Appendix <a href="#app:flags" data-reference-type="ref" data-reference="app:flags">16</a> on at least two different compilers.

**[L3] MUST** The following legacy features are forbidden: `common`, `equivalence`, `entry`, `goto` (except for documented error-exit patterns, which should use `exit`/`return` instead), arithmetic `if`, computed `goto`, statement functions, `data` statements for non-trivial initialisation, fixed-source form, `include` of Fortran code (use modules), `real*8`-style declarations, `double precision`, implicit `save` through initialisation in declarations of local variables, and `pause`.

**[L4] MUST NOT** Coarrays must not be used; distributed parallelism is done with MPI (Section <a href="#sec:parallel" data-reference-type="ref" data-reference="sec:parallel">10</a>).

## Source form and naming

**[S1] MUST** Free-form source, extension `.f90` (`.F90` only for files containing preprocessor directives, see `CPP4`). One module per file; the file name equals the module name (`ocn_tra_adv` in `ocn_tra_adv.f90`, located in `src/ocn/tra/`). A program unit that is not a module must be the only unit of its file.

**[S2] MUST** Lowercase for all Fortran keywords, intrinsics and identifiers. Indentation of 2 spaces, no tabs. Lines are at most 100 characters (the standard limit is 132).

**[S3] MUST** Naming: all public entities of a module carry the family prefix of Table <a href="#tab:families" data-reference-type="ref" data-reference="tab:families">1</a> (`ocn_`, `bgc_`, `sed_`, `abl_`, `cor_`, `cpl_`); module names are defined in Section <a href="#sec:org" data-reference-type="ref" data-reference="sec:org">2</a>. Names are in English, in `snake_case`. Type names end in `_t` (e.g. `grid_t`); module names do not. The kind parameters of `cor_kinds` (`wp`, `sp`, `ip`, `lp`, `bp`) are exempt from the prefix. Local variables, loop indices and dummy arguments follow the DOCTOR convention of Section <a href="#sec:doctor" data-reference-type="ref" data-reference="sec:doctor">1.4</a> instead.

**[S4] SHOULD** After the DOCTOR prefix (S5), mathematical variables from the literature may keep their short conventional name (`pu`, `pv`, `pssh`, `zrho`), provided their meaning, unit and shape are documented at the declaration (see Section <a href="#sec:doc" data-reference-type="ref" data-reference="sec:doc">13</a>).

## Variable naming: DOCTOR convention

Local names follow the type-prefix convention of the ECMWF DOCTOR norm, as used in NEMO: the first letter(s) of a name tell the reader the *type* and the *status* (local, dummy argument, parameter) of the variable without looking at its declaration. This is especially useful in kernels, where a reader must tell at a glance which arrays are inputs received from the caller and which are private temporaries.

**[S5] MUST** Names of local variables, loop indices, dummy arguments and local named constants (`parameter`) begin with the prefix given in Table <a href="#tab:doctor" data-reference-type="ref" data-reference="tab:doctor">[tab:doctor]</a>, followed by a descriptive English name: `zflux_x`, `pdensity`, `kkts`, `istat`. The base type determines the prefix, not the kind (a `real(sp)` and a `real(wp)` local both start with `z`).

| Status | integer | real | logical | character | complex |
|---|---:|---:|---:|---:|---:|
| Local variable | `i` | `z` | `ll` | `cl` | `yl` |
| Loop index | `j` | – | – | – | – |
| Dummy argument | `k` | `p` | `ld` | `cd` | `yd` |
| Local parameter | `jp` | `pp` | `lp` | `cp` | `yp` |

**[S6] MUST** The three space loops use the indices `ji` (first horizontal), `jj` (second horizontal) and `jk` (vertical), in this nesting order from innermost to outermost (`A1`). Other loop indices also begin with `j` (`jt`, `jtrc`, …).

**[S7] MUST** Derived-type objects are prefixed `td` (dummy argument) or `tl` (local variable), e.g. `tdgrid`, `tdstate`, `tlwork`. This is a project extension: the NEMO guide has no rule for structures. Components of derived types carry no prefix (`tdgrid%mask`).

**[S8] MUST** A name that happens to begin with a reserved prefix letter is still prefixed: the real dummy argument holding a diffusivity `kappa` is called `pkappa`, the local `real` `pressure` is called `zpressure`.

**[S9] MUST** The convention applies to all procedures (including kernels, tests and tools) and **does not** apply to: (i) public entities of modules (S3); (ii) components of derived types; (iii) the kind parameters of `cor_kinds`; (iv) dummy arguments of `bind(C)` procedures in the `<comp>_capi` modules, whose names follow the C header of the component so that both can be read side by side (their local variables do follow S5).

**[S10] SHOULD** When a bound or index argument is part of a family (Section <a href="#sec:arrays" data-reference-type="ref" data-reference="sec:arrays">7</a>, `A2`), the family keeps its letters after the prefix: memory bounds `kims, kime, kjms, kjme, kkms, kkme`, run bounds `kits, kite, kjts, kjte, kkts, kkte`.

## Code organisation

The code base is organised in **components**, each identified by a three-letter family prefix that is used consistently for module names, public entity names and directory names. This follows the “three letters per section” habit of NEMO, adapted to the components of this project.

## Families and prefixes

<div id="tab:families">

| **Prefix** | **Family**                 | **Content**                                                                                                                                                                                                                     |
|:-----------|:---------------------------|:--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `ocn`      | Ocean                      | Dynamics (barotropic and baroclinic modes), tracers, equation of state, vertical and lateral mixing, boundary conditions, surface and bottom forcing, tides, time stepping.                                                     |
| `bgc`      | Biogeochemistry            | Biogeochemical models (sources and sinks of tracers), air–sea gas exchange, optical properties.                                                                                                                                 |
| `sed`      | Sediments                  | Sediment transport (suspended load, bed load), bed layers and morphodynamics, bottom stress modifications.                                                                                                                      |
| `abl`      | Atmospheric boundary layer | Reduced (e.g. 1D) atmospheric boundary layer providing surface forcing to the ocean.                                                                                                                                            |
| `cor`      | Core *(proposed)*          | Infrastructure shared by all families: kinds, constants, errors, logging, time, namelists, horizontal grid and domain decomposition, halo exchange, MPI, device data management, NetCDF I/O, timers, generic numerical kernels. |
| `cpl`      | Coupling *(proposed)*      | Exchange of fields between components, coupled time loop, interface to an external coupler, C API for coupled runs.                                                                                                             |

Module families. The prefixes `cor` and `cpl` are proposals added to the four component prefixes.

</div>

**[ORG1] MUST** Every module belongs to exactly one family. Its name starts with the family prefix, and its file lives in the directory of that family (`src/<fam>/`). A new family or prefix requires approval of the maintainers and an update of Table <a href="#tab:families" data-reference-type="ref" data-reference="tab:families">1</a>.

## Module naming within a family

**[ORG2] MUST** Module names have the form `<fam>_<proc>_<topic>`, where `<proc>` is a three-letter process code identifying the sub-directory (Table <a href="#tab:proc" data-reference-type="ref" data-reference="tab:proc">2</a>) and `<topic>` is a short descriptive name: `ocn_dyn_pgf` (pressure gradient force), `ocn_tra_eos` (equation of state), `ocn_zdf_gls` (GLS vertical mixing). Modules located at the root of a family or in a type or kernel directory use `<fam>_<topic>` or `<fam>_kernels_<topic>` (`ocn_params`, `ocn_kernels_adv`).

<div id="tab:proc">

| **Code** | **Ocean processes (`src/ocn/`)**                                                                                                                       |
|:---------|:-------------------------------------------------------------------------------------------------------------------------------------------------------|
| `dom`    | Vertical coordinate (terrain-following), metrics, masks, depth computation                                                                             |
| `dyn`    | Momentum: barotropic (split-explicit) mode, baroclinic mode, pressure gradient, Coriolis, continuity and vertical velocity, non-hydrostatic correction |
| `tra`    | Tracers: advection, diffusion, equation of state                                                                                                       |
| `zdf`    | Vertical mixing: turbulence closures, bottom boundary layer                                                                                            |
| `ldf`    | Lateral viscosity and diffusion                                                                                                                        |
| `bdy`    | Open boundaries, sponge layers                                                                                                                         |
| `sbc`    | Surface and bottom forcing: bulk formulae, wind stress, river inputs                                                                                   |
| `tid`    | Tides                                                                                                                                                  |
| `stp`    | Time stepping: orchestration of modes and predictor/corrector stages                                                                                   |
| `ini`    | Initialisation and restart                                                                                                                             |
| `dia`    | Diagnostics and output selection                                                                                                                       |

Process codes for the ocean family (indicative). Other families define their own codes in a table of their `README` (e.g. `sed`: `trn` transport, `bed` bed model; `abl`: `dyn`, `tra`, `sfc`).

</div>

**[ORG3] MUST** A module file is located in the directory that matches its family and process code (`ocn_dyn_pgf.f90` in `src/ocn/dyn/`). The main programs are the only exception: they live in `app/` (S1).

## Directory layout

*Proposed layout of the repository.*

```text
repo/
+-- CMakeLists.txt
+-- cmake/              compiler flag files (gfortran, ifx, nvfortran), build options
+-- include/            C headers of the public APIs (ocn.h, bgc.h, ...)
+-- app/                main programs (ocean standalone, coupled run)
+-- src/
|   +-- core/           cor_*   shared infrastructure
|   |   +-- base/       cor_kinds, cor_constants, cor_errors, cor_log, cor_timer
|   |   +-- grid/       cor_grid (horizontal grid, masks, decomposition, tiles)
|   |   +-- parallel/   cor_comm (MPI, halos), cor_device (GPU data management)
|   |   +-- io/         cor_io (NetCDF), cor_namelist, cor_restart
|   |   +-- numerics/   generic kernels (tridiagonal solver, interpolation, ...)
|   +-- ocn/            ocn_*   ocean
|   |   +-- types/      ocn_state, ocn_params, ocn_workspace
|   |   +-- kernels/    ocn_kernels_*  (plain arrays, offload directives)
|   |   +-- dom/ dyn/ tra/ zdf/ ldf/ bdy/ sbc/ tid/ stp/ ini/ dia/
|   |   +-- api/        ocn_capi
|   +-- bgc/            bgc_*   same internal layout; one sub-directory per model
|   +-- sed/            sed_*
|   +-- abl/            abl_*
|   +-- cpl/            cpl_*   exchanges, coupled time loop, external coupler, cpl_capi
+-- tests/
|   +-- unit/           mirrors src/
|   +-- regression/     idealised configurations, restart and decomposition tests
|   +-- perf/           benchmarks
+-- configs/            idealised and realistic configurations (namelists, scripts)
+-- tools/              pre/post-processing, formatting and CI scripts
+-- docs/               this document, user guide, FORD configuration
+-- external/           third-party code (not subject to these rules)

```

## Dependency rules

**[ORG4] MUST** Dependencies between families form a directed acyclic graph: every family may use `cor`; `ocn`, `bgc`, `sed` and `abl` **never use each other**; only `cpl` (and the programs in `app/`) may use several components. Exchanges between components are made by `cpl`, which extracts plain arrays from the state of one component and passes them as arguments to another (consistent with `P6`). For example, biogeochemical tracers are transported by calling the ocean tracer kernels with `bgc` arrays.

**[ORG5] MUST** Inside a family, layers are respected (`M5`): `types/` $\rightarrow$ `kernels/` $\rightarrow$ process directories $\rightarrow$ `api/`. Kernels never use process modules; process modules never use the API module; no process directory uses another process directory except through the types layer or an explicit interface documented in the `README` of the directory.

**[ORG6] SHOULD** Every directory contains a short `README.md` listing its modules, their role, and their public entry points.

**[ORG7] MUST** Third-party code is isolated in `external/` and is not subject to this document. It is accessed only through wrapper modules of `cor` (e.g. NetCDF in `cor_io`, MPI in `cor_comm`).

**[ORG8] MUST** The `tests/unit/` tree mirrors `src/`: the test of `src/ocn/dyn/ocn_dyn_pgf.f90` is `tests/unit/ocn/dyn/test_ocn_dyn_pgf.f90`.

**[ORG9] SHOULD** The build system (CMake) discovers sources by directory; enabling or disabling a component (`bgc`, `sed`, `abl`) is a build option and not a source change. Because model options are selected at run time (`CPP1`), the build options are limited to the presence of whole components and of external libraries.

## Types, kinds and constants

**[K1] MUST** All kinds are defined in one single module (`cor_kinds`) from `iso_c_binding`. No other file may define a kind or use a numeric kind literal such as `real(8)`.

*The only place where kinds are defined.*

```fortran
module cor_kinds
  use, intrinsic :: iso_c_binding, only: c_double, c_float, c_int, c_long, c_bool
  implicit none
  private

  integer, parameter, public :: wp = c_double   ! working precision
  integer, parameter, public :: sp = c_float    ! single precision (I/O, mixed precision)
  integer, parameter, public :: ip = c_int      ! default integer
  integer, parameter, public :: lp = c_long     ! long integer (large counters, offsets)
  integer, parameter, public :: bp = c_bool     ! interoperable logical
end module cor_kinds

```

**[K2] MUST** Every real and integer literal in an expression carries its kind: `0.5_wp`, `2_ip`. Exponent form uses the kind suffix after the exponent: `1.0e-6_wp`.

**[K3] MUST** Physical and mathematical constants are named `parameter`s defined in `cor_constants`, with their unit in a comment. Magic numbers in computational code are forbidden.

**[K4] MUST** Floating-point equality (`==`, `/=`) on reals is forbidden. Use a tolerance based on `epsilon(1.0_wp)`.

**[K5] SHOULD** Type conversions are always explicit (`real(i, wp)`, `int(x, ip)`). Implicit mixed-mode arithmetic must be avoided.

**[K6] MUST** Internal logicals use default `logical`; logicals crossing a `bind(C)` interface use `logical(bp)` (i.e. `c_bool`).

## Modules and visibility

**[M1] MUST** `implicit none` must appear in every module and program unit (at module level, it covers contained procedures).

**[M2] MUST** Modules are `private` by default (`private` statement at the top). Public entities are listed explicitly.

**[M3] MUST** Every `use` statement has an `only:` list. Whole-module imports are forbidden. Renaming is allowed to avoid clashes (`only: a => b`) but should be rare.

**[M4] MUST** Modules must not contain mutable module-level variables. Allowed module-level entities are: `parameter`s, derived-type definitions, interfaces and procedures. Persistent state lives in derived-type objects owned by the caller and passed by argument.

**[M5] SHOULD** Module dependencies form a directed acyclic graph with explicit layers: *kinds/constants $\rightarrow$ types/grid $\rightarrow$ kernels $\rightarrow$ physics/dynamics $\rightarrow$ driver/API*. A lower layer never imports from a higher one. Dependencies between components are governed by `ORG4`.

**[M6] MAY** `submodule`s may be used to separate interface from implementation in large modules and to reduce recompilation cascades, provided both target compilers support them correctly.

**[M7] MUST NOT** The `save` attribute and implicit `save` (initialisation in a declaration of a local variable) must not be used in procedures. It makes the result of a procedure depend on its call history, which breaks threading, tiling and offload. Persistent data lives in objects passed by the caller (`M4`).

*Compliant module header.*

```fortran
module ocn_tra_adv
  use cor_kinds,       only: wp, ip
  use cor_grid,        only: grid_t
  use ocn_kernels_adv, only: ocn_adv_upwind_kernel
  implicit none
  private

  public :: ocn_tra_advect
contains
  ...
end module ocn_tra_adv

```

## Preprocessor

NEMO and WRF both rely on the C preprocessor (cpp) for conditional compilation. Code under an inactive key is never compiled, hence never checked: the number of configurations to test grows exponentially with the number of keys. The rules below restrict cpp to a minimum.

**[CPP1] MUST** cpp is allowed only for (i) selecting optional external dependencies at build time (e.g. MPI-less build, NetCDF variant), (ii) compiler or platform workarounds, (iii) version/build stamping. **Model options** (physical schemes, numerical choices) are selected at run time through namelists and logical variables, not through cpp keys.

**[CPP2] MUST** Each cpp key is documented in a single file (`CPP_KEYS.md`) and appears in at most one module, which provides both the real and the stub implementation (selected by `#if defined(key)`); computational code never contains `#if`. The long form `#if defined(key)` is used rather than `#ifdef`.

**[CPP3] MUST NOT** Macros must not hide loops, array indexing or offload directives (no `DO_2D`-like loop macros, no function-like macros replacing array accesses). Sub-domain selection is done through the run bounds of `A2`. Reason: macros defeat debuggers, static analysers, formatters and directive placement.

**[CPP4] MUST** Files containing preprocessor directives use the extension `.F90`, others `.f90`. `#include` is limited to configuration headers containing macros; Fortran code is never shared by inclusion (`L3`).

**[CPP5] MUST NOT** Kinds and physical constants are never defined through macros (`K1`, `K3`).

**[CPP6] SHOULD** CI builds and tests every supported combination of cpp keys (kept small by `CPP1`).

## Procedures and data flow

**[P1] MUST** All data used by a procedure is received through its argument list. A procedure must not read or write data through host association from a module variable (consequence of `M4`).

**[P2] MUST** Every dummy argument has an explicit `intent`. Procedures live in modules (explicit interfaces); external procedures are forbidden.

**[P3] MUST** Functions are side-effect free and are declared `pure` (or `elemental`) whenever possible. Subroutines with side effects on their arguments are fine, but must not have hidden side effects (I/O, global state).

**[P4] SHOULD** Argument order: inputs (`intent(in)`), then in/out, then outputs, then optional arguments. Size/bound arguments come first, before the arrays they describe.

**[P5] SHOULD** Procedures should have at most $\sim$<!-- -->10 arguments (index-bound arguments of `A2` are not counted). Beyond that, related data must be bundled into a derived type (`grid_t`, `state_t`, `params_t`, …).

**[P6] MUST** **Two-level design**. High-level procedures (drivers, physics modules, I/O) may take derived types. Performance-critical *kernels* (Section <a href="#sec:gpu" data-reference-type="ref" data-reference="sec:gpu">8</a>) take **plain arrays and scalars only**, extracted from the derived types by the caller.

*High-level routine passes arrays to the kernel.*

```fortran
subroutine ocn_tra_advect(tdgrid, tdstate, pdt)
  type(grid_t),  intent(in)    :: tdgrid
  type(state_t), intent(inout) :: tdstate
  real(wp),      intent(in)    :: pdt

  call ocn_adv_upwind_kernel(tdgrid%ims, tdgrid%ime, tdgrid%jms, tdgrid%jme,   &
                            tdgrid%kms, tdgrid%kme,                           &
                            tdgrid%its, tdgrid%ite, tdgrid%jts, tdgrid%jte,   &
                            tdgrid%kts, tdgrid%kte,                           &
                            tdstate%u, tdstate%v, tdgrid%dx, tdgrid%dy,       &
                            tdgrid%mask, tdstate%tracer, tdstate%tend)
  call ocn_stp_update(tdgrid, tdstate%tracer, tdstate%tend, pdt)
end subroutine

```

**[P7] MUST NOT** Procedures must not be recursive in computational code. `recursive` is allowed only in setup code (e.g. parsing).

**[P8] SHOULD** `optional` arguments are allowed in high-level code but are forbidden in kernels and in `bind(C)` procedures. Use explicit flags or separate procedures instead.

**[P9] MUST** No `stop` statement in library code. Errors are reported by return codes (Section <a href="#sec:errors" data-reference-type="ref" data-reference="sec:errors">12</a>). `error stop` is permitted only in the main program and in test drivers.

## Arrays and memory management

**[A1] MUST** Index convention: 3D fields are `(i,j,k)` with `i` (first horizontal index) contiguous in memory and `k` the vertical index. The vertical axis is **increasing upward**, as in CROCO/ROMS: `k=1` is the layer at the bottom and `k=N` the layer at the surface. Fields defined at layer centres use `k=1..N`; fields defined at layer interfaces (e.g. vertical velocity, vertical fluxes) use `k=0..N`, with `k=0` the sea floor and `k=N` the sea surface, i.e. they are declared on `kkms-1:kkme` in dummy argument lists. The physical vertical coordinate `z` also increases upward (`z=0` at the resting sea surface, negative below). This convention is global and must not be changed locally; transposed layouts are only allowed inside a kernel with justification.

**[A2] MUST** Arrays are declared on their **memory bounds**, which include halos: `ims:ime, jms:jme, kms:kme`. Kernels loop over **run bounds** `its:ite, jts:jte, kts:kte`, which delimit the block to compute (inner domain, inner domain plus part of the halo, a tile, a GPU block…). Both sets are passed as arguments (memory bounds first; named `kims`, `kime`, … in dummy argument lists, see `S10`), so that every kernel can be called on any sub-block without modification. Bounds are never inferred from `size()`, `lbound()` or `ubound()`, and loops never run from `1` to a global size. Each kernel documents its stencil width, and the caller guarantees that run bounds $\pm$ stencil stay within memory bounds. The halo width is a run-time parameter held by the grid type, not a compile-time constant.

**[A3] MUST** `allocatable` is preferred to `pointer`. `pointer` is only allowed for (i) aliasing a sub-block with the `target` attribute (ii) interoperability with C (`c_f_pointer`), and must be documented. Allocatable components in derived types are allowed in high-level code.

**[A4] MUST** All allocations happen at initialisation and all deallocations at finalisation. **No `allocate`/`deallocate` inside the time-stepping loop, and no automatic arrays whose size depends on the grid** (stack overflow on CPU threads, limited stack on GPU). Automatic arrays are allowed only for small, bounded sizes (e.g. a vertical column of size `nz` in a column-physics routine, if device-compatible). Work arrays are members of a `workspace_t` type allocated once.

**[A5] MUST** Allocations are checked with `stat=` and `errmsg=`; a failure is propagated as an error code.

**[A6] MUST** Memory is initialised explicitly (to zero or to a sentinel such as `ieee_signaling_nan`) after allocation; the code must not rely on the content of uninitialised memory.

**[A7] SHOULD** Avoid array temporaries: no array expressions as actual arguments, no non-contiguous sections passed to explicit-shape dummies. Compile with the temporary-warning flags of Appendix <a href="#app:flags" data-reference-type="ref" data-reference="app:flags">16</a> and treat any such warning as a bug in computational code.

**[A8] SHOULD** In computational code, prefer explicit `do` loops (or `do concurrent`, see `G5`) over whole-array syntax for expressions involving more than two operands, because they fuse naturally and map directly to GPU directives. Whole-array syntax remains encouraged for initialisation and simple copies.

**[A9] MUST** Land/sea masks are `real(wp)` *or* `integer(ip)` arrays following one project-wide convention, and are applied by multiplication or explicit tests inside kernels. Array sections or `where`/`pack` constructs that change the shape of data are forbidden in kernels.

## GPU-ready code

## Programming model

**[G1] MUST** The project uses **directive-based offload** as the portability layer. The team selects **one** model (OpenACC *or* OpenMP target) before porting starts: **[DECISION PENDING]**. Mixing both models in the same code base is forbidden. All directives are written in a form that is a comment for non-supporting compilers, so the code remains a valid standard Fortran program.

**[G2] MUST** Offload directives are placed only in kernel modules (`<comp>_kernels_*`) and in a single data-management module (`cor_device`). Physics and dynamics modules never contain directives.

## Kernel definition

A **kernel** is a procedure that performs the computationally intensive work on arrays and is a candidate for offload.

**[G3] MUST** A kernel:

- receives only scalars and arrays (no derived types, no polymorphic objects, no type-bound procedures, no procedure pointers);

- receives memory and run bounds as integer arguments (`A2`) and declares its dummies as **explicit-shape** arrays on the memory bounds (or assumed-shape with `contiguous`, if the target compilers handle descriptors efficiently on the device);

- has `intent` on every argument and no `optional` arguments;

- uses no module variables, no `save`d variables, no `allocate`, no pointers, no I/O, no string handling, no `stop`/`error stop`;

- calls only other kernels or `pure` procedures/intrinsics, and no recursion.

**[G4] MUST** Kernels are free of loop-carried dependencies on the parallel dimensions. In the model, **horizontal indices `i,j` are the parallel dimensions**; the vertical dimension `k` is a sequential inner loop when a dependency exists (e.g. tridiagonal solves, cumulative sums, hydrostatic pressure). Dependencies must be documented in a comment above the loop.

**[G5] MAY** `do concurrent` (Fortran 2008) may be used for loops that are provably independent. Because locality specifiers (`local`, `shared`, …) belong to Fortran 2018, temporaries must be declared in a `block` or kept as scalars inside the loop body, and the code must compile on every target compiler with the same results. Directives remain the reference approach for performance-critical kernels.

**[G6] MUST** No scalar temporary may be shared between loop iterations. All temporaries used within an iteration are scalars (or small fixed-size arrays) local to that iteration and are declared `private` in the directive where required.

**[G7] MUST** Reductions (sums, min/max) are expressed through the directive’s reduction clause or through a dedicated, tested reduction routine. Global sums used for diagnostics or conservation checks must have a documented reproducibility strategy (Section <a href="#sec:numerics" data-reference-type="ref" data-reference="sec:numerics">11</a>).

**[G8] SHOULD** Kernels are kept “fat”: prefer a few larger kernels with a collapsed `(i,j)` or `(i,j,k)` iteration space over many tiny ones, to amortise launch overhead. Collapse levels are chosen explicitly in the directive.

*Kernel in OpenACC form (the OpenMP-target form is equivalent).*

```fortran
subroutine ocn_adv_upwind_kernel(kims, kime, kjms, kjme, kkms, kkme,   &
                                kits, kite, kjts, kjte, kkts, kkte,   &
                                pu, pv, pdx, pdy, pmask, ptracer, ptend)
  ! Stencil width: 1 point in i and j (requires kits-1 >= kims, kjts-1 >= kjms)
  use cor_kinds, only: wp, ip
  implicit none
  integer(ip), intent(in)  :: kims, kime, kjms, kjme, kkms, kkme   ! memory bounds
  integer(ip), intent(in)  :: kits, kite, kjts, kjte, kkts, kkte   ! run bounds
  real(wp),    intent(in)  :: pu(kims:kime, kjms:kjme, kkms:kkme)     ! [m s-1]
  real(wp),    intent(in)  :: pv(kims:kime, kjms:kjme, kkms:kkme)     ! [m s-1]
  real(wp),    intent(in)  :: pdx(kims:kime, kjms:kjme)               ! [m]
  real(wp),    intent(in)  :: pdy(kims:kime, kjms:kjme)               ! [m]
  real(wp),    intent(in)  :: pmask(kims:kime, kjms:kjme, kkms:kkme)  ! [1]
  real(wp),    intent(in)  :: ptracer(kims:kime, kjms:kjme, kkms:kkme)
  real(wp),    intent(out) :: ptend(kims:kime, kjms:kjme, kkms:kkme)  ! [tracer s-1]
  integer(ip) :: ji, jj, jk
  real(wp)    :: zfx, zfy

  !$acc parallel loop collapse(3) default(present) private(zfx, zfy)
  do jk = kkts, kkte
    do jj = kjts, kjte
      do ji = kits, kite
        zfx = pu(ji,jj,jk) * (ptracer(ji,jj,jk) - ptracer(ji-1,jj,jk)) / pdx(ji,jj)
        zfy = pv(ji,jj,jk) * (ptracer(ji,jj,jk) - ptracer(ji,jj-1,jk)) / pdy(ji,jj)
        ptend(ji,jj,jk) = -pmask(ji,jj,jk) * (zfx + zfy)
      end do
    end do
  end do
  !$acc end parallel loop
end subroutine

```

*Non-compliant: derived type, module state, allocation and I/O inside a kernel.*

```fortran
subroutine bad_kernel(tdstate)
  use ocn_globals                       ! forbidden: whole-module use (M3), global state (M4)
  type(state_t), intent(inout) :: tdstate ! forbidden in kernel (G3)
  real(wp), allocatable :: ztmp(:,:,:)
  allocate(ztmp(nx, ny, nz))             ! forbidden: allocation (A4, G3)
  print *, 'step', istep                ! forbidden: I/O (G3)
  tdstate%t = tdstate%t + ztmp              ! forbidden: array temporaries on a derived type
end subroutine

```

## Data management

**[G10] MUST** Data are moved to the device **once**, at initialisation, with unstructured data directives (`enter data`) in `cor_device`, and stay resident for the whole run. Host–device transfers inside the time-stepping loop are forbidden, except for (i) output and diagnostics, (ii) halo exchange when GPU-aware MPI is not available. Every such transfer must be explicit and commented.

**[G11] MUST** Kernels assume data are present on the device (e.g. `default(present)` in OpenACC, no implicit `map` in OpenMP) so that missing transfers are detected at run time instead of silently triggering copies.

**[G12] MUST** Derived types with allocatable components are **not** offloaded as a whole. The high-level code keeps the types on the host; `cor_device` registers the individual component arrays on the device, and kernels receive them as plain arguments (`P6`).

**[G13] SHOULD** Unified/managed memory may be used for early porting and prototyping, but the final design must not rely on it for performance-critical paths. Code relying on managed memory must be flagged with a `TODO(G13)` comment.

**[G14] SHOULD** Allocation of device data uses the same sizes and bounds as the host arrays, so that the same index expressions are valid on both sides.

## GPU-specific numerical caveats

**[G15] SHOULD** Mixed-precision (`sp`/`wp`) is allowed in a kernel only when its impact has been validated against the reference (Section <a href="#sec:testing" data-reference-type="ref" data-reference="sec:testing">14</a>). Precision is controlled by changing the kind constants in `cor_kinds`, not by editing individual kernels.

**[G16] SHOULD** Division by values that can be zero over land points must be guarded by masks, not by branches that diverge across threads; prefer branch-free formulations (`merge`, multiplication by masks) in inner loops.

## Interoperability with other languages

Interoperability is provided by a **thin C API layer**, not by making every routine `bind(C)`. This avoids the heavy restrictions that `bind(C)` imposes on Fortran 2008 code (no assumed-shape arrays, no `allocatable`/`pointer`/`optional` dummies, no non-interoperable derived types).

**[I1] MUST** Kinds are always defined from `iso_c_binding` (`K1`), so that all numeric data are layout-compatible with C (`double`, `int`, …) *everywhere* in the code.

**[I2] MUST** Every function intended to be called from another language is declared `bind(C, name=<̈comp>_...)̈`, lives in the API module of its component (`ocn_capi`, `bgc_capi`, …, in `src/<comp>/api/`) or in `cpl_capi` for coupled runs, and these modules are the **only** places where `bind(C)` is used. The C name carries the component prefix, is lowercase, and is stable across versions.

**[I3] MUST** Arguments of `bind(C)` procedures are limited to: interoperable scalars passed with the `value` attribute (or by reference with `intent`), `type(c_ptr)`, `type(c_funptr)`, explicit-shape/assumed-size arrays, and `character(kind=c_char)` arrays. Dimensions are passed explicitly as `integer(c_int)` (or `c_long`).

**[I4] MUST** Model objects are exposed as **opaque handles** (`type(c_ptr)`) created by a `<comp>_create` function and destroyed by a `<comp>_destroy` function. The C API layer converts handles to Fortran derived types using `c_f_pointer`. Memory ownership is documented per function.

**[I5] MUST** Every API function returns an `integer(c_int)` status code (0 = success, non-zero = error). No Fortran runtime error, `stop` or `error stop` may escape through the API. Output values are returned through pointer arguments.

**[I6] MUST** Strings crossing the API are null-terminated C strings, received as `character(kind=c_char), dimension(*)` and converted to Fortran strings in a dedicated helper.

**[I7] MUST** Arrays are in Fortran (column-major) order and respect the index convention `A1`. Each API function documents the expected shape and the units of every array.

**[I8] SHOULD** A matching C header per component (`ocn.h`, `bgc.h`, …) is maintained in `include/` and is part of the review checklist: any change in the Fortran interface must update the header.

**[I9] MUST NOT** Callbacks from the model to the host language are limited to `c_funptr` with interoperable signatures, and must not be invoked from within device kernels.

*Minimal C API layer. Dummy arguments follow ocn.h*

```fortran
module ocn_capi
  use, intrinsic :: iso_c_binding
  use cor_kinds, only: wp
  use ocn_model, only: model_t, ocn_model_init, ocn_model_step
  implicit none
  private
contains

  integer(c_int) function ocn_create(nx, ny, nz, handle) bind(C, name="ocn_create")
    integer(c_int), value        :: nx, ny, nz
    type(c_ptr),    intent(out)  :: handle
    type(model_t), pointer :: tlmodel
    integer :: istat

    allocate(tlmodel, stat=istat)
    if (istat /= 0) then
      handle = c_null_ptr; ocn_create = 1_c_int; return
    end if
    call ocn_model_init(tlmodel, int(nx), int(ny), int(nz), istat)
    handle = c_loc(tlmodel)
    ocn_create = int(istat, c_int)
  end function ocn_create

  integer(c_int) function ocn_step(handle, dt) bind(C, name="ocn_step")
    type(c_ptr),    value :: handle
    real(c_double), value :: dt
    type(model_t), pointer :: tlmodel
    integer :: istat

    call c_f_pointer(handle, tlmodel)
    call ocn_model_step(tlmodel, real(dt, wp), istat)
    ocn_step = int(istat, c_int)
  end function ocn_step

  integer(c_int) function ocn_get_tracer(handle, nx, ny, nz, buf) &
                          bind(C, name="ocn_get_tracer")
    type(c_ptr),    value :: handle
    integer(c_int), value :: nx, ny, nz
    real(c_double), intent(out) :: buf(nx, ny, nz)   ! explicit-shape: C-compatible
    type(model_t), pointer :: tlmodel

    call c_f_pointer(handle, tlmodel)
    buf = tlmodel%state%tracer(1:nx, 1:ny, 1:nz)
    ocn_get_tracer = 0_c_int
  end function ocn_get_tracer

end module ocn_capi

```

## Parallelism

**[PAR1] MUST** Distributed-memory parallelism uses MPI via `use mpi` (not `mpif.h`). The use of `mpi_f08` is allowed only if all supported compilers provide it. All MPI calls are confined to a communication module (`cor_comm`); no other module calls MPI directly.

**[PAR2] MUST** Halo exchanges are implemented once, in `cor_comm`, with an interface taking plain arrays. The implementation may be switched between host-staged and GPU-aware (device pointers via `host_data use_device` or equivalent) without changing callers.

**[PAR3] MUST** Each MPI call checks its error code, or a communicator-level error handler converts failures into the project’s error codes.

**[PAR4] SHOULD** CPU threading (OpenMP) in kernels is allowed as a fallback target, provided the directive model of `G1` is respected and every parallel region uses `default(none)` with explicit data-sharing clauses.

**[PAR5] MUST** Results must not depend on the number of MPI ranks or threads beyond round-off differences defined in Section <a href="#sec:testing" data-reference-type="ref" data-reference="sec:testing">14</a>. Decomposition-dependent logic (e.g. global indices) is hidden in the grid type.

## Numerical practice

**[N1] MUST** All dimensional quantities are in SI units inside the code. Conversion happens only at input/output boundaries and at interfaces with components using other conventions (e.g. temperature in $^\circ$C in NEMO). The unit of each variable is documented at its declaration.

**[N2] SHOULD** Global sums used for conservation diagnostics or restart reproducibility must use a documented algorithm (e.g. fixed-order tree reduction, compensated summation) that is independent of the number of ranks and of the device.

**[N3] MUST** Bit-for-bit reproducibility between CPU and GPU is **not** required, but reproducibility with the same executable, same decomposition and same hardware is. Compiler flags that change floating-point semantics (`-ffast-math`, `-Ofast`, `-fp-model fast`, `-Mfprelaxed`) are forbidden for the reference configuration; fused multiply-add is allowed but must be the same for all kernels.

**[N4] MUST** Floating-point exceptions (invalid, divide-by-zero, overflow) must be trapped in debug builds. Any unexpected NaN must be detected as early as possible (e.g. check at the end of each time step in debug mode).

**[N5] SHOULD** Intrinsic functions are preferred to hand-written equivalents (`hypot`, `norm2`, `sum`, `maxval`). `**` with small integer exponents is acceptable; `**0.5_wp` must be replaced by `sqrt`.

**[N6] SHOULD** Explicit ordering of floating-point operations that affects conservation (e.g. flux differences) must be documented. Expressions must not be rewritten by hand for “speed” without a benchmark and a regression test.

## Error handling and I/O

**[E1] MUST** Library procedures report errors via an `integer` status argument (`intent(out)`) defined in `cor_errors` (named constants such as `COR_ERR_ALLOC`, `COR_ERR_IO`) and a message retrievable by `cor_error_message`. Error handling is never silent.

**[E2] MUST** File units are obtained with `open(newunit=...)`; hard-coded unit numbers are forbidden. Every `open`, `read`, `write` and `close` uses `iostat=` and `iomsg=`.

**[E3] MUST** All NetCDF calls are confined to an I/O module (`cor_io`), and the return code of every NetCDF call is checked through a single wrapper.

**[E4] MUST** Logging uses a single `cor_log` module with levels (debug, info, warning, error). Direct `print *` / `write(*,*)` is forbidden except in test drivers.

**[E5] SHOULD** Parallel I/O is isolated behind an interface so that the underlying library can change without touching physics code.

## Documentation

**[D1] MUST** Every module starts with a header comment: purpose, author, main equations or references, and public interface summary. Documentation uses **FORD**-compatible comments (`!>` for documented entities) so that API documentation is generated automatically.

**[D2] MUST** Every dummy argument and every public variable has a comment giving: meaning, unit, shape, and (for arrays) the index convention if it deviates from `A1`.

**[D3] MUST** Each non-trivial algorithm cites its reference (paper, equation number) in the header of the routine implementing it.

**[D4] SHOULD** Comments explain *why*, not *what*. Commented-out code is not committed.

*FORD-style documentation.*

```fortran
!> Computes the horizontal pressure gradient force on a z-coordinate grid.
!>
!> Reference: Griffies (2004), Eq. 10.45.
subroutine ocn_pgf_kernel(kims, kime, kjms, kjme, kkms, kkme, &
                                    kits, kite, kjts, kjte, kkts, kkte, &
                                    prho, pdz, ppgf_u, ppgf_v)
  integer(ip), intent(in) :: kims, kime, kjms, kjme, kkms, kkme !< memory bounds
  integer(ip), intent(in) :: kits, kite, kjts, kjte, kkts, kkte !< run bounds
  real(wp), intent(in) :: prho(kims:kime, kjms:kjme, kkms:kkme) !< density [kg m-3]
  ...

```

## Testing and validation

**[T1] MUST** Every new kernel comes with (i) a unit test checking it against an analytical or reference solution, and (ii) a CPU-vs-GPU comparison test with tolerances documented in the test.

**[T2] MUST** A regression suite runs on every merge request in CI with at least: a short idealised configuration, a restart test (run $N+M$ steps $=$ run $N$, restart, run $M$), a decomposition test (1 rank vs. several ranks), and a conservation test (mass, heat, salt) with explicit thresholds.

**[T3] MUST** Debug builds (Appendix <a href="#app:flags" data-reference-type="ref" data-reference="app:flags">16</a>) with all run-time checks enabled are run by CI for the idealised configurations. Sanitiser-like checks for out-of-bounds, uninitialised memory and FPE traps must be clean.

**[T4] SHOULD** Unit tests use a Fortran test framework (e.g. pFUnit) and live in a `tests/unit/` directory mirroring `src/` (`ORG8`).

**[T5] MUST** Performance-critical changes are accompanied by a benchmark comparison (before/after) on the reference machine(s), in the merge request description.

## Version control and review

**[V1] MUST** No code is merged without peer review. Review checks compliance with this document using the checklist in Appendix <a href="#app:checklist" data-reference-type="ref" data-reference="app:checklist">19</a>.

**[V2] MUST** Commits are small and focused; the message describes the *why*. Formatting-only commits are separate from functional ones.

**[V3] SHOULD** Code is auto-formatted with a project-wide formatter configuration (e.g. `fprettify`) enforced in CI.

**[V4] MUST** Any exception to a <span class="smallcaps">must</span> rule is recorded in the code with the comment `! RULE-EXCEPTION(<ID>): <justification>` and listed in `EXCEPTIONS.md`.

## Indicative compiler flags

The table below gives starting points; the exact flags are maintained in the build system and should be updated with compiler versions.

<div class="center">

| **Compiler**     | **Debug / strict**                                                                                                          | **Production**                                                        |
|:-----------------|:----------------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------|
| gfortran         | `-std=f2008 -Wall -Wextra -Wconversion -Warray-temporaries -fcheck=all -ffpe-trap=invalid,zero,overflow -fbacktrace -g -O0` | `-std=f2008 -O2 -march=native`                                        |
| Intel ifx        | `-stand f08 -warn all -check all -fpe0 -traceback -g -O0`                                                                   | `-O2 -fp-model precise`                                               |
| NVIDIA nvfortran | `-Mstandard -Minform=inform -C -Mbounds -traceback -g`                                                                      | `-O2 -acc=gpu -gpu=cc80 -Minfo=accel` (OpenACC) or `-mp=gpu` (OpenMP) |

</div>

## Forbidden / restricted constructs

<div class="center">

| **Construct**                      | **Status** | **Reason / alternative**             |
|:-----------------------------------|:-----------|:-------------------------------------|
| `use module` (no `only`)           | forbidden  | hides dependencies; use `only:` (M3) |
| mutable module variables           | forbidden  | hidden state, GPU-unfriendly (M4)    |
| `common`, `equivalence`            | forbidden  | legacy (L3)                          |
| `double precision`, `real(8)`      | forbidden  | use `wp` (K1)                        |
| `stop` in library                  | forbidden  | use status codes (P9, E1)            |
| `allocate` in time loop            | forbidden  | preallocate workspace (A4)           |
| `pointer` arrays                   | restricted | only if documented (A3)              |
| `optional` arguments               | restricted | not in kernels / C API (P8)          |
| derived types in kernels           | forbidden  | pass arrays (P6, G3)                 |
| `do concurrent`                    | allowed    | with F2008 limits (G5)               |
| `bind(C)` outside `*_capi` modules | forbidden  | thin API layer only (I2)             |
| coarrays                           | forbidden  | MPI only (L4)                        |
| `save` attribute / implicit `save` | forbidden  | call-history dependence (M7)         |
| loop/indexing macros               | forbidden  | hide loops from tools (CPP3)         |
| cpp keys for model options         | forbidden  | use run-time options (CPP1)          |

</div>

## Comparison with NEMO and WRF conventions

This table compares the present rules with the published conventions of NEMO (“Coding Rules” appendix of the reference manual) and WRF (“WRF Coding Conventions”, model-layer rules). Differences are deliberate where they relate to GPU portability, C interoperability or the two-level data flow design; others are matters of taste. “–” means that the topic is not addressed in the document consulted.

<div class="center">

| **Topic**                         | **NEMO**                                                           | **WRF**                                                      | **This document**                                                                                                                                                            |
|:----------------------------------|:-------------------------------------------------------------------|:-------------------------------------------------------------|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Language standard                 | Fortran 90, specifically the 2003 standard, no vendor extensions   | “Fortran 90”, strict compliance desired                      | Fortran 2008 (L1)                                                                                                                                                            |
| Keyword case                      | Uppercase keywords, lowercase elsewhere                            | No rule                                                      | Lowercase (S2)                                                                                                                                                               |
| Indent / width                    | 3 spaces, 80 columns self-imposed                                  | No rule                                                      | 2 spaces, 100 columns (S2)                                                                                                                                                   |
| Naming                            | DOCTOR-type prefixes (`z`, `p`, `k`, `ji`…), 3-letter module names | `module_<type>_<name>`, `_init`, `_driver`                   | DOCTOR prefixes for locals and dummies (S5–S10); family prefix (`ocn`, `bgc`, `sed`, `abl`, `cor`, `cpl`), `<fam>_<proc>_<topic>`, `snake_case`, `_t` for types (S3, ORG2)   |
| Module state                      | Module arrays, allocatable, allocated in `_alloc`/`_init`          | Only private, non-distributed data written at initialisation | Forbidden (M4)                                                                                                                                                               |
| `use ... only`                    | Recommended                                                        | Not required (template uses plain `use`)                     | Mandatory (M3)                                                                                                                                                               |
| `save`                            | –                                                                  | Forbidden (required rule)                                    | Forbidden (M7)                                                                                                                                                               |
| Array syntax                      | Recommended except for long loops                                  | To be avoided (required rule)                                | Loops for non-trivial expressions (A8)                                                                                                                                       |
| Work arrays                       | Automatic arrays on stack; `allocate` for optional ones            | Tile-sized automatic arrays, no `allocate` in physics        | Preallocated workspace, no grid-sized automatics (A4)                                                                                                                        |
| Derived types in compute routines | Used for fields and interfaces                                     | Not passed to physics (required rule)                        | Not passed to kernels (P6, G3)                                                                                                                                               |
| Bounds                            | `jpi`, `jpj`, `jpk` and halo loop macros                           | Domain, patch, memory and tile (run) dimensions              | Memory and run bounds (A2)                                                                                                                                                   |
| Index order                       | `(ji,jj,jk)`, `i` innermost                                        | `(i,j,k)`; `k=1` near surface, upward                        | `(i,j,k)`; `k=1` at bottom, upward, as CROCO (A1)                                                                                                                            |
| Preprocessor                      | cpp keys for a few options, logicals preferred; loop macros        | Extensive cpp, `#include` of generated code                  | Minimal cpp, no loop macros (CPP1–CPP6)                                                                                                                                      |
| Errors                            | Message on output unit, stop or error flag                         | No `stop`, error handler routine                             | Status codes (E1, P9)                                                                                                                                                        |
| I/O in compute code               | `iostat` for I/O statements                                        | No I/O except diagnostics                                    | No I/O in kernels (G3), `iostat` (E2)                                                                                                                                        |
| Temperature unit                  | $^\circ$C (K in bulk formulae, part of SI$^3$)                     | SI                                                           | SI, conversion at interfaces (N1)                                                                                                                                            |
| GPU / C interface                 | –                                                                  | –                                                            | Sections <a href="#sec:gpu" data-reference-type="ref" data-reference="sec:gpu">8</a> and <a href="#sec:interop" data-reference-type="ref" data-reference="sec:interop">9</a> |

</div>

## Review checklist

- File/module naming, lowercase, 100-column limit (S1–S3).

- Module in the right family and directory, no component-to-component `use` (ORG1–ORG5).

- DOCTOR prefixes on locals, loop indices, dummies and local parameters (S5–S9).

- `implicit none`, `private` by default, `use ..., only:` (M1–M3).

- No mutable module state (M4); all data through arguments with `intent` (P1–P2).

- Kinds from `cor_kinds`, literals with kind suffix, no magic numbers (K1–K3).

- Kernels: plain arrays, explicit bounds, no I/O/alloc/derived types (G3).

- Loop independence documented, reductions handled correctly (G4, G7).

- No host–device transfers in the time loop (G10).

- Memory and run bounds passed explicitly; no `size()`-based loop limits (A2).

- No `save`, no loop macros, no cpp key in computational code (M7, CPP1–CPP3).

- No compiler warnings, no array temporaries (L2, A7).

- Error codes checked and propagated (E1, E2, PAR3).

- Public C API changes reflected in the component header (I8).

- Units and shapes documented (D2); reference cited (D3).

- Unit test, CPU/GPU comparison and regression tests pass (T1–T3).
