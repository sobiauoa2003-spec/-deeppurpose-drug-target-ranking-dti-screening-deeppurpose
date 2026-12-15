 Drug Screening with DeepPurpose (MPNN_CNN_DAVIS)

Virtual drug screening: rank many compounds against **one fixed protein target** using [DeepPurpose](https://github.com/kexinhuang12345/DeepPurpose), a PyTorch deep-learning toolkit for drug–target interaction (DTI) prediction. The input is a list of drug SMILES strings and one target amino-acid sequence. The output is a CSV of the compounds ranked by predicted binding affinity. No 3D structure is needed.

 Setup

| Item | Value |
|---|---|
| Task | Drug screening: many drugs, 1 fixed target |
| Pretrained model | `MPNN_CNN_DAVIS` |
| Compound encoder | MPNN (message-passing neural network on the molecular graph) |
| Protein encoder | CNN on the amino-acid sequence |
| Training data | DAVIS (kinase–inhibitor binding affinities) |
| Input | Drug SMILES list + one target sequence |
| Output | `deeppurpose_dti_ranking.csv` |

Because DAVIS is kinase-focused, predictions are most reliable for kinase targets.

 Input

Target sequence (279 amino acids)

```
MPSRAEDYEVLYTIGTGSYGRCQKIRRKSDGKILVWKELDYGSMTEAEKQMLVSEVNLLRELKHPNIVRYYDRIIDRTNTTLYIVMEYCEGGDLASVITKGTKERQYLDEEFVLRVMTQLTLALKECHRRSDGGHTVLHRDLKPANVFLDGKQNVKLGDFGLARILNHDTSFAKAFVGTPYYMSPEQMNRMSYNEKSDIWSLGCLLYELCALMPPFTAFSQKELAGKIREGKFRRIPYRYSDELNEIITRMLNLKDYHRPSVEEILENPLILEHHHHHH
```

The sequence ends in a His-tag (`HHHHHH`).

 Drug SMILES list (11 compounds)

```
C/C(=C\CC(C)/C=C1\CN2CCCC2C(C)(O)C1)C(C)O
C/C=C/c1cc(=O)c2ccccc2n1C
C/C=C1/CN2CC[C@H]1C[C@@H]2[C@@H](O)c1ccnc2ccccc12
C=C(C)C1CN(CC(=O)C(C)C)C(=O)N1OC
CC(C)=CCC/C(C)=C/C[C@@]12CCN(C)[C@@H]1Nc1cccc(O)c12
C=CC(C)(C)C12CCN(C)C1=Nc1cc(Br)ccc12
CC1Oc2c(c(=O)c3ccccc3n2C)C1(C)C
CC=CCCCCC1(O)C(C)C(=O)N2CCCC21CO
CC1=CCC(C(C)(C)n2cccc2)CC1
CC/C=C/c1c(C)c2c(c3[nH]ccc13)[C@H](C)C[C@@H]2C
NC(C(C=C1)=C(OCC2=CC=CC(F)=C2)C=C1C3=CN=C4N3C=CC(C5=CN(CCN(C)C)N=C5)=C4)=O
```

 Output

The results are saved as [`deeppurpose_dti_ranking.csv`](deeppurpose_dti_ranking.csv), sorted from strongest to weakest predicted binder.

| Column | Description |
|---|---|
| `rank` | Position after sorting by predicted affinity (1 = best) |
| `smiles` | Compound SMILES |
| `target_sequence` | Protein amino-acid sequence |
| `structure` | Compound structure string (same as `smiles`) |
| `score` / `score_nm` | Predicted binding affinity in nM. Lower means stronger binding |

Results

| Rank | SMILES | Predicted affinity (nM) |
|---|---|---|
| 1 | `CC=CCCCCC1(O)C(C)C(=O)N2CCCC21CO` | 0.0000 |
| 2 | `CC/C=C/c1c(C)c2c(c3[nH]ccc13)[C@H](C)C[C@@H]2C` | 308.13 |
| 3 | `C=CC(C)(C)C12CCN(C)C1=Nc1cc(Br)ccc12` | 885.43 |
| 4 | `C/C(=C\CC(C)/C=C1\CN2CCCC2C(C)(O)C1)C(C)O` | 938.88 |
| 5 | `CC1=CCC(C(C)(C)n2cccc2)CC1` | 6,536.01 |
| 6 | `CN(C)CCn1cc(-c2ccn3c(-c4ccc(C(N)=O)c(OCc5cccc(F)c5)c4)cnc3c2)cn1` | 7,681.61 |
| 7 | `C=C(C)C1CN(CC(=O)C(C)C)C(=O)N1OC` | 134,689.87 |
| 8 | `CC1Oc2c(c(=O)c3ccccc3n2C)C1(C)C` | 154,030.87 |
| 9 | `C/C=C1/CN2CC[C@H]1C[C@@H]2[C@@H](O)c1ccnc2ccccc12` | 379,401.62 |
| 10 | `CC(C)=CCC/C(C)=C/C[C@@]12CCN(C)[C@@H]1Nc1cccc(O)c12` | 563,933.45 |
| 11 | `C/C=C/c1cc(=O)c2ccccc2n1C` | 570,191.87 |

The rank 6 compound is the last SMILES in the input list, written in a different but equivalent form. The output uses a canonical SMILES.

 Usage

python
from DeepPurpose import DTI as models

 Load the pretrained model
net = models.model_pretrained(model='MPNN_CNN_DAVIS')

drugs = [...]    # the 11 SMILES above
target = "..."   # the target sequence above

models.virtual_screening(drugs, target, net, convert_y=True)
```

`convert_y=True` converts the model's log-scale output back to nM. Adjust the call to match how you ran it.

## Notes and limitations

- The rank 1 score of exactly 0.0000 nM is not physically meaningful. It likely means the model's output was clipped or failed for that compound, so check it before trusting that ranking.
- Predictions come from a trained model, not from experiment. Use them to prioritise compounds for follow-up, not as measured affinities.
- Sequence-based prediction does not give a binding pose. For 3D poses, use a docking tool such as [DiffDock](https://github.com/gcorso/DiffDock).


## License

Add your license here (for example, MIT).
