The LLVM DOE Fork is a fork of [upstream
LLVM](https://github.com/llvm/llvm-project/) that hosts multiple
DOE-funded projects to facilitate collaboration and integration.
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
    [Issues](https://github.com/llvm-doe-org/llvm-project/labels/clacc)
  - External links: [Website](https://csmd.ornl.gov/project/clacc)
- `flacc`
  - Summary: Flacc is developing OpenACC support for Fortran by
    extending Flang and LLVM.
  - Contact: Valentin Clement
  - Internal links:
    [Issues](https://github.com/llvm-doe-org/llvm-project/labels/flacc)
- `sollve`
  - Summary: These branches contain multiple efforts within the ECP
    SOLLVE project.
  - Contact: Michael Kruse
  - Internal links:
    [Branches](https://github.com/llvm-doe-org/llvm-project/branches/all?query=sollve)
- `doe`
  - Summary: This is a common integration point for DOE projects, but
    currently it just tracks upstream [LLVM's `main`
    branch](https://github.com/llvm/llvm-project/).
  - Contact: Valentin Clement
  - Internal links:
    [Branches](https://github.com/llvm-doe-org/llvm-project/branches/all?query=doe)
- `llvm.org`
  - Summary: This is a faithful copy of upstream LLVM branches and
    tags so that CI results can be compared with DOE projects.
  - Internal links:
    [Branches](https://github.com/llvm-doe-org/llvm-project/branches/all?query=llvm.org)
  - External links: [Website](https://llvm.org/),
    [Repo](https://github.com/llvm/llvm-project/)

Project details and issues are still being populated.  If you are a
contact for a project, feel free to adjust its information above.  You
might also wish to create an associated issue label, a project board,
or a separate page within this wiki.  Please add any new links above.
