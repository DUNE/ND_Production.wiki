# Summary Table

For the live status of on-going productions, please see [this](https://malleable-august-e41.notion.site/8f9307245c5342aab0563630b4e4332c?v=8e3c9b8c045e484b8ebe6f29fad43813) "living" Notion page. That page is also the place to find information on samples made before 2025 (now mostly deprecated).

**To request an ND production sample** please use the [request form](https://docs.google.com/forms/d/e/1FAIpQLSc-gEOnPJWJWWNcFAkADCR1phdV_LEIRy7rYRvINv6lRXxelA/viewform?usp=header).

Sample Name | Approximate POT (Order of Magnitude) | Horn Current | Neutrino Generation Volume(s) | Spill Structure | Flux | Notes
--- | --- | --- | --- |--- |--- |---
[MicroProdN4.1](https://github.com/DUNE/ND_Production/wiki/Production-Samples#microprodn41) | 1e16 | FHC | Full ND complex | Full | Nominal | NDLAr Q + L
[MicroProdN3.4](https://github.com/DUNE/ND_Production/wiki/Production-Samples#microprodn34) | 1e18 | FHC | NDLAr only | One neutrino per spill | Nominal | NDLAr charge only
[MicroProdN3.2](https://github.com/DUNE/ND_Production/wiki/Production-Samples#microprodn32) | 1e22 equiv. | FHC | NDLAr only | One neutrino per spill | "NuE" Genie physics list (neutrino-electron elastic scatter and inverse muon decay). | NDLAr charge only, up to `LARCV` only.

# Sample Details
## MicroProdN4.1

### Important Details
This was a "develop as you produce" sample and cannot be defined by a single `ND_Production` tag, please refer to the live Notion page (linked in the Versioning section) for details.

### Output File Locations

NERSC | FNAL 
--- | --- 
`/global/cfs/cdirs/dune/users/abooth_dunepro/nd-production/output/MicroProdN4p1` | `/pnfs/dune/persistent/physicsgroups/dunendsim/abooth/nd-production/MicroProdN4p1`

### Versioning
Repository / Package | Tag / Commit 
--- | ---
See [notion](https://malleable-august-e41.notion.site/8f9307245c5342aab0563630b4e4332c?v=8e3c9b8c045e484b8ebe6f29fad43813) | See [notion](https://malleable-august-e41.notion.site/8f9307245c5342aab0563630b4e4332c?v=8e3c9b8c045e484b8ebe6f29fad43813)

## MicroProdN3.4
### Important details
For output data tiers downstream of and including `larnd-sim`, the `geomfix` files should be used.

### Output File Locations

NERSC | FNAL 
--- | --- 
`/global/cfs/cdirs/dune/users/abooth/nd-production/MicroProdN3p4` | `/pnfs/dune/persistent/physicsgroups/dunendsim/abooth/nd-production/MicroProdN3p4`

### Versioning
Repository / Package | Tag / Commit
--- | --- 
See [notion](https://malleable-august-e41.notion.site/8f9307245c5342aab0563630b4e4332c?v=8e3c9b8c045e484b8ebe6f29fad43813) | See [notion](https://malleable-august-e41.notion.site/8f9307245c5342aab0563630b4e4332c?v=8e3c9b8c045e484b8ebe6f29fad43813) 

## MicroProdN3.2
### Important details
First attempt at a "special sample", Genie "NuE" physics list used which is neutrino-electron elastic scattering and inverse muon decay. This sample was only completed up to `EDEPSIM_H5`.

### Output File Locations

NERSC | FNAL 
--- | --- 
`/global/cfs/cdirs/dune/users/abooth/nd-production/MicroProdN3p2` (for up to and including `EDEPSIM_H5`) | `/pnfs/dune/persistent/physicsgroups/dunendsim/abooth/nd-production/MicroProdN3p2` (for up to and including `EDEPSIM_H5`)
--- | --- 
`/global/cfs/cdirs/dune/users/abooth_dunepro/nd-production/output/MicroProdN3p2` (for `LARND` up to and including `LARCV`) |

### Versioning
Repository / Package | Tag / Commit
--- | --- 
See [notion](https://malleable-august-e41.notion.site/8f9307245c5342aab0563630b4e4332c?v=8e3c9b8c045e484b8ebe6f29fad43813) | See [notion](https://malleable-august-e41.notion.site/8f9307245c5342aab0563630b4e4332c?v=8e3c9b8c045e484b8ebe6f29fad43813)
