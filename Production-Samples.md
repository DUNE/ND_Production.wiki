# Summary Table

For the live status of on-going productions, please see [this](https://malleable-august-e41.notion.site/8f9307245c5342aab0563630b4e4332c?v=8e3c9b8c045e484b8ebe6f29fad43813) "living" Notion page. That page is also the place to find information on samples made before 2025 (now mostly deprecated).

**To request an ND production sample** please use the [request form](https://docs.google.com/forms/d/e/1FAIpQLSc-gEOnPJWJWWNcFAkADCR1phdV_LEIRy7rYRvINv6lRXxelA/viewform?usp=header).

**To interact with CAF files in a visual way through Jupyter notebook** there is a NDLAr event display available [here](https://github.com/DUNE/dune-nd-ana/tree/develop/ndlar-caf-display).

Sample Name | Approximate POT (Order of Magnitude) | Horn Current | Neutrino Generation Volume(s) | Spill Structure | Flux | Notes
--- | --- | --- | --- |--- |--- |---
[MiniProdN5](https://github.com/DUNE/ND_Production/wiki/Production-Samples#miniprodn5) | See Sample Details | See Sample Details | See Sample Details | See Sample Details | See Sample Details | Complete up to and including `EDEPSIM_H5` and `TMSRECO`. Where there is a rock and anti-NDLAr fiducial component, the reuse rate is 4.
[MicroProdN4.1](https://github.com/DUNE/ND_Production/wiki/Production-Samples#microprodn41) | 1e16 | FHC | Full ND complex | Full | Nominal | NDLAr Q + L
[MicroProdN3.4](https://github.com/DUNE/ND_Production/wiki/Production-Samples#microprodn34) | 1e18 | FHC | NDLAr only | One neutrino per spill | Nominal | NDLAr charge only
[MicroProdN3.2](https://github.com/DUNE/ND_Production/wiki/Production-Samples#microprodn32) | 1e22 equiv. | FHC | NDLAr only | One neutrino per spill | "NuE" Genie physics list (neutrino-electron elastic scatter and inverse muon decay). | NDLAr charge only, up to `LARCV` only.

# Sample Details
## MiniProdN5

### Important Details
This sample, currently completed up to and including `EDEPSIM_H5` and `TMSRECO`, is comprised of several subsamples which cover a mixture of horn currents, flux modes and choices of SAND geometry. Where there is a rock and anti-NDLAr fiducial component, the reuse rate is 4.

Sub-sample Name | Short Description | File Path String Identifier | Approximate POT (Order of Magnitude) | Horn Current | Neutrino Generation Volume(s) | Spill Structure | Flux
--- | --- | --- | --- | --- | --- | --- | ---
MiniProdN5.1-nominal-sandrift | Full nominal spill with SAND drift design. | `MiniProdN5p1_NDComplex_FHC.*.full.sanddrift` | 6.4e18 | FHC | Full ND complex | Full | Nominal
MiniProdN5.2-nominal-sandrift | Full nominal spill with SAND drift design. | `MiniProdN5p2_NDComplex_RHC.*.full.sanddrift` | 6.4e18 | RHC | Full ND complex | Full | Nominal
MiniProdN5.1-nominal-sanstt | Full nominal spill with SAND STT design. | `MiniProdN5p1_NDComplex_FHC.*.full.sandstt` | 6.4e18 | FHC | Full ND complex | Full | Nominal
MiniProdN5.2-nominal-sandstt | Full nominal spill with SAND STT design. | `MiniProdN5p2_NDComplex_RHC.*.full.sandstt` | 6.4e18 | RHC | Full ND complex | Full | Nominal
MiniProdN5.1-nueelastic-sandrift | Entirely neutrino-on-electron elastic scattering, 1 event / spill in the NDLAr volume. | `MiniProdN5p1_NDComplex_FHC.*.ndlarfid.sanddrift.nueelastic.singles` | 6.4e21-equiv | FHC | NDLAr | Singles | `NuEElastic`
MiniProdN5.2-nueelastic-sandrift | Entirely neutrino-on-electron elastic scattering, 1 event / spill in the NDLAr volume. | `MiniProdN5p2_NDComplex_RHC.*.ndlarfid.sanddrift.nueelastic.singles` | 6.4e21-equiv | RHC | NDLAr | Singles | `NuEElastic`
MiniProdN5.1-nueelastic-overlay-sandrift | Full nominal spill with a single neutrino-on-electron elastic scattering event in NDLAr added to each one. SAND drift design. | `MiniProdN5p1_NDComplex_FHC.*.full.sanddrift.nueelastic.overlay` | N/A (~85k spills) | FHC | Full ND complex | Overlay | "Nominal + `NuEElastic`"
MiniProdN5.2-nueelastic-overlay-sandrift | Full nominal spill with a single neutrino-on-electron elastic scattering event in NDLAr added to each one. SAND drift design. | `MiniProdN5p1_NDComplex_RHC.*.full.sanddrift.nueelastic.overlay` | N/A (~85k spills) | RHC | Full ND complex | Overlay | "Nominal+`NuEElastic`"
MiniProdN5.1-471 | Full spill with 471 m baseline instead of nominal. SAND drift design. | `MiniProdN5p1_NDComplex_FHC.*.full.sanddrift.471` | 7.5e17 | FHC | Full ND complex | Full | Nominal * 1.6
MiniProdN5.1-471-Cosmic | Full spill with 471 m baseline instead of nominal. Cosmic overlay on NDLAr to simulate open shaft above. SAND drift design. | `MiniProdN5p1_NDComplex_FHC.*.full.cosmic.sanddrift.471` | 6e17 | FHC | Full ND complex | Full | Nominal * 1.6

### Output File Locations

NERSC | FNAL 
--- | --- 
`/global/cfs/cdirs/dunepro/people/abooth/nd-production/output/MiniProdN5` | TBC

***471 and 471+Cosmic***

NERSC | FNAL 
--- | --- 
`/global/cfs/cdirs/dunepro/people/jclarkin/MiniProdN5` | TBC

### Versioning
Repository / Package | Tag / Commit 
--- | ---
`ND_Production` | nd-production-v03.05 

## MicroProdN4.1

### Important Details
This was a "develop as you produce" sample and cannot be defined by a single `ND_Production` tag, please refer to the live Notion page (linked in the Versioning section) for details.

### Output File Locations

NERSC | FNAL 
--- | --- 
`/global/cfs/cdirs/dunepro/people/abooth/nd-production/output/MicroProdN4p1` | `/pnfs/dune/persistent/physicsgroups/dunendsim/abooth/nd-production/MicroProdN4p1`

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
`/global/cfs/cdirs/dunepro/people/abooth/nd-production/output/MicroProdN3p2` (for `LARND` up to and including `LARCV`) |

### Versioning
Repository / Package | Tag / Commit
--- | --- 
See [notion](https://malleable-august-e41.notion.site/8f9307245c5342aab0563630b4e4332c?v=8e3c9b8c045e484b8ebe6f29fad43813) | See [notion](https://malleable-august-e41.notion.site/8f9307245c5342aab0563630b4e4332c?v=8e3c9b8c045e484b8ebe6f29fad43813)
