Welcome to the art-comp-2024 wiki!


How to load

```python 
import numpy as np
import pandas as pd


# Load: .npz .npy

data = np.load("file.npz")
emb = data["emb"]

paper_table = pd.read_csv("paper_table.csv")

citaton_net = sparse.load_npz("citation_net.npz")

```