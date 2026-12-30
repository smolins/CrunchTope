# CrunchFlow containers

Both recipes build PETSc 3.26.2 (pinned to its release commit) and CrunchFlow in serial mode (no MPI), following
`.github/workflows/crunchtope-ci.yml` and `docs/installation/LinuxUnix_Installation.md`.

| File | Compilers | BLAS/LAPACK | Platforms |
|---|---|---|---|
| `Containerfile-gnu` | GNU (gcc, g++, gfortran), Ubuntu 24.04 | PETSc-downloaded Fortran BLAS/LAPACK | arm64 and amd64 |
| `Containerfile-intel` | Intel oneAPI 2026.2 (icx, icpx, ifx) | PETSc-downloaded Fortran BLAS/LAPACK | amd64 only |

The GNU recipe is the recommended default. Run builds from the repository root:

```bash
docker build -f Containers/Containerfile-gnu -t crunchtope:gnu .
docker build -f Containers/Containerfile-intel -t crunchtope:intel .
```

Build arguments:

- `CRUNCHTOPE_REF` — branch, tag or commit to build (default `master`).
- `CPU_TARGET` — processor-specific optimization, empty by default so the image runs on any machine of its
  architecture. Use `-march=native` (GNU) or `-xHost` (Intel) only for an image built and run on the same machine.
- `BASE_IMAGE` (GNU) / `INTEL_BASE` (Intel) — base image (both pinned by digest; the tag is noted in each file).

Run CrunchFlow on an input in the current directory (the input name is read from `PestControl.ant`):

```bash
docker run --rm -v "$PWD":/work -w /work crunchtope:gnu CrunchTope
```

Podman accepts the same commands.

Intel MKL is an optional alternative BLAS/LAPACK for the Intel build (see section 5A of
`docs/installation/LinuxUnix_Installation.md`); these recipes use PETSc's downloaded Fortran BLAS/LAPACK.
