# The Maximum of the Torsion Function on Polygons of Prescribed Area

Lean 4 code accompanying the paper.

## Project files

Download and extract `polygon-torsion-maximum-lean.zip`. The Lean project is in the `PolygonTorsion` directory inside the archive. Its README describes the project, the correspondence with the paper, and verification instructions. The source files are currently stored in the archive and are not individually browsable on GitHub.

## Building

The supplied project specifies Lean 4.19.0 and Mathlib v4.19.0. With elan and Git installed, follow the project README from the extracted `PolygonTorsion` directory:

```sh
lake update
lake exe cache get
lake build PolygonTorsion
lake env lean Statements.lean
lake env lean Audit.lean
lake env lean Replay.lean
```

See the README in the archive for detailed instructions and the scope of the verification.


## Authors

- **Chen Su** — School of Mathematics, Hunan University, Changsha, Hunan, China. Email: suchen051108@gmail.com
- **Hang Yang** — School of Mathematics, Hunan University, Changsha, Hunan, China. Email: hangyang0925@gmail.com
