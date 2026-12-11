#Premier projet: Séquence CDS de l'insuline humaine

from Bio.Seq import Seq
import matplotlib.pyplot as plt

insuline = "atggccctgtggatgcgcctcctgcccctgctggcgctgctggccctctggggacctgacccagccgcagcctttgtgaaccaacacctgtgcggctcacacctggtggaagctctctacctagtgtgcggggaacgaggcttcttctacacacccaagacccgccgggaggcagaggacctgcaggtggggcaggtggagctgggcgggggccctggtgcaggcagcctgcagcccttggccctggaggggtccctgcagaagcgtggcattgtggaacaatgctgtaccagcatctgctccctctaccagctggagaactactgcaactag"

cds = insuline.replace(" ", "").upper()
print(len(cds), cds[:3], cds[-3:])

gc = (cds.count("G") + cds.count("C")) / len(cds) * 100
print(round(gc, 1))

proteine = str(Seq(cds).translate(to_stop = True))
print(len(proteine), proteine)

bases = ["A", "T", "G", "C"]
nombres = [cds.count(b) for b in bases]
plt.bar(bases, nombres)
plt.title("Composition du gène de l'insuline (CDS)")
plt.ylabel("Nombre de bases")
plt.savefig("graphique.png")
plt.show()
