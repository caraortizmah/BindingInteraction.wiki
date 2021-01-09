## Overall

The `MHCBI` pipeline has four stages (last stage is optional) in which each stage has its own algorithm. 
Named here as steps, each one has a main work:

**First step** modifies PDB structure (input) adding waters through [Dowser program](https://github.com/caraortizmah/dowser) and performs some optimization procedures for refining PDB geometry. 
At the end of this step a PDB file and .arc file ([MOPAC](http://openmopac.net/) output) are used as input for the **Second step**.

**Second step** uses **First step** output and listm.log for building new structures according to the written orders in listm.log, those new structures are named here as _mutations_.

Each _mutation_ is performed by [Dunbrack library](http://dunbrack.fccc.edu/) in [chimera](https://www.cgl.ucsf.edu/chimera/) program, it is possible to build mutiple amino acid changes for the same PDB structure. To sum up, **Second step** creates new similar protein geometries from the initial PDB structure in the **First step**.  After creating new geometries, **Second step** performs partial optimizations.

listm.log file has the using instructions for creating new PDB structures. Read completely listm.log file before writing your _mutation_ list. There are two examples of writing mutation list for mono- and multiple-substitutions. The only part that you are going to change is explicitly explained in the listm.log between

`*** Begin`

and (Changes must be here)

`*** End`

In this frame there is an example that you can use or remove according your necessities, in the example there are ten mono-substitutions named as `P01`, `P02`, until `P10`. Amino acid that will be used in this example is Lysine for the ten cases for positions 1 up to 10 in the chain P from PDB structure.

At the end of the **Second step** performance the output is created as tobe_charged folder. Inside that folder there are all new PDB structures partially optimized, the initial PDB structure and the list of 8-angstrom-distance residues from the ligand (main part of protein binding region) that could be protonated or deprotonated.

**Third step** uses tobe_charged folder (**Second step** output) as input for using [propka 3.1](https://github.com/jensengroup/propka) for protonating and deprotonating residues in each PDB structure (geometries set) and performs single points throught MOPAC splitting each PDB structure in Complex, Receptor and Ligand. At the end output is generated as final_pdbs and be_outputs folders. In the first folder there are the PDB files that will be used for creating [FMO](https://en.wikipedia.org/wiki/Fragment_molecular_orbital#:~:text=The%20fragment%20molecular%20orbital%20method,initio%20quantum%2Dchemical%20wave%20functions.) [GAMESS](https://www.msg.chem.iastate.edu/gamess/) input (optional) and in the second folder there are .arc files that contains the energy as:


`HEAT OF FORMATION = (energy value in Kcal/mol)`


Those energies will be used by the user for computing binding energies.

Optional **Fourth step** uses final_pdbs folder as input for creating input for GAMESS computations. This step depends on user supervision due to the [GUI Facio](http://zzzfelis.sakura.ne.jp/) environment. You have to put your GAMESS inputs in the same PDB structures place. After GAMESS execution You can extract the energies from output file (.log file) by looking for (at the end of the file):


`The first energy printed below is the best in FMO/PCM`

`Free unco+D energy in solvent= (energy value in hartree)`


Those energies will be used by the user for computing binding energies.
All hierarchy of each step is explained below (go to hierarchy).
