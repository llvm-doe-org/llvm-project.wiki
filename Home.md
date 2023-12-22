**NOTICE**: _In April, 2022, nightly CI results for ExCL migrated to a new server.  ExCL CI links below have been updated._


The LLVM DOE Fork is a fork of [upstream
LLVM](https://github.com/llvm/llvm-project/) that hosts multiple
DOE-funded projects to facilitate collaboration, integration, and nightly CI testing.
Within this fork, each project has a distinct namespace reserved for
any associated branches, tags, and issue labels.  Basic information
about each project is presented in the list below, which is organized
by namespace:

- `bolt`
  - Summary: BOLT is based on LLVM's OpenMP runtime but utilizes a
    lightweight threading model.
  - Contact: Shinatro Iwasaki
  - Internal links: [Branches](https://github.com/llvm-doe-org/llvm-project/branches/all?query=bolt)
  - External links: [Website](https://www.bolt-omp.org/),
    [Repo](https://github.com/pmodels/bolt)
- `clacc`
  - Summary: Clacc is developing OpenACC support for C and C++ by
    extending Clang and LLVM.
  - Contact: [Joel E. Denny](mailto:jdenny.ornl@gmail.com)
  - Internal links:
    [Branches](https://github.com/llvm-doe-org/llvm-project/branches/all?query=clacc),
    [Project
    Board](https://github.com/llvm-doe-org/llvm-project/projects/1),
    [Issues](https://github.com/llvm-doe-org/llvm-project/labels/clacc),
    [ExCL CI](https://code.ornl.gov/llvm-doe/llvm-project/-/pipelines?page=1&scope=all&ref=clacc%2Fmain),
    [Frontier CI on Crusher](https://code.olcf.ornl.gov/ci/ums025/dev/llvm-project/-/pipelines?page=1&scope=all&ref=clacc%2Fmain)
  - External links: [Website](https://csmd.ornl.gov/project/clacc)
- `flacc`
  - Summary: Flacc is developing OpenACC support for Fortran by
    extending Flang and LLVM.
  - Contact: Valentin Clement
  - Internal links:
    [Issues](https://github.com/llvm-doe-org/llvm-project/labels/flacc)
- `kitsune`
  - Summary: Kitsune is developing a parallel representation for LLVM.
  - Contact: George Stelle
  - Internal links:
    [Branches](https://github.com/llvm-doe-org/llvm-project/branches/all?query=kitsune)
  - External links: [Repo](https://github.com/lanl/kitsune)
- `sollve`
  - Summary: These branches contain multiple efforts within the ECP
    SOLLVE project.
  - Contact: Michael Kruse
  - Internal links:
    [Branches](https://github.com/llvm-doe-org/llvm-project/branches/all?query=sollve),
    [ExCL CI](https://code.ornl.gov/llvm-doe/llvm-project/-/pipelines?page=1&scope=all&ref=sollve%2Fpragma-clang-loop)
- `doe`
  - Summary: This is a common integration point for DOE projects, but
    currently it just tracks upstream [LLVM's `main`
    branch](https://github.com/llvm/llvm-project/).
  - Contact: [Joel E. Denny](mailto:jdenny.ornl@gmail.com)
  - Internal links:
    [Branches](https://github.com/llvm-doe-org/llvm-project/branches/all?query=doe)
- `llvm.org`
  - Summary: This is a faithful copy of upstream LLVM branches and
    tags so that CI results can be compared with DOE projects.
  - Internal links:
    [Branches](https://github.com/llvm-doe-org/llvm-project/branches/all?query=llvm.org),
    [ExCL CI](https://code.ornl.gov/llvm-doe/llvm-project/-/pipelines?page=1&scope=all&ref=llvm.org%2Fmain),
    [Frontier CI on Crusher](https://code.olcf.ornl.gov/ci/ums025/dev/llvm-project/-/pipelines?page=1&scope=all&ref=llvm.org%2Fmain)
  - External links: [Website](https://llvm.org/),
    [Repo](https://github.com/llvm/llvm-project/)

If you are a contact for a project, feel free to adjust its information above.  You
might also wish to create an associated issue label, a project board,
or a separate page within this wiki.  Please add any new links above.  Contact [Joel E. Denny](mailto:jdenny.ornl@gmail.com) to set up access or nightly CI testing.
