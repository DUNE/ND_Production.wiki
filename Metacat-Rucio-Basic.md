Disclaimer (from Alex Booth): not official advice, this is mostly my own personal notes put in a public place.

The general recipe is to use a combination of the [DUNE data catalogue](https://dune-tech.rice.edu/dunecatalog/) and metacat/rucio.

* Search for candidate metacat definitions in the DUNE data catalogue. After logging in select "Near Detector Prototypes" and ND-lar-tms-sand from the dropdown list next to the search bar.
* Then in the search bar, try some candidate strings. So you want edep spill level files which is the output of the spill building step in MiniProdN5p1 so something like *NP5p1*spill [will do the trick](https://dune-tech.rice.edu/dunecatalog/?tab=Near+Detector+Prototypes&q=*N5p1*spill&category=ND-lar-tms-sand).
* From the list of definitions you get, you can then narrow it down, so in your case you're looking for sanddrift and FHC so the definition is MiniProdN5p1_NDComplex_FHC_spill_full_sanddrift.
* Then move to the GPVMs:
```
. /cvmfs/dune.opensciencegrid.org/spack/setup-env.sh
spack env activate dune-prototype
htgettoken -i dune -a htvaultprod.fnal.gov
```
With the definition you can get the list of files and their locations on pnfs with the following command:
```
rucio replica list file --pfns 'neardet-lar-tms-sand:my_chosen_definition'
```
If you want one specific file, just grep that output for the number (0000042  in your case).