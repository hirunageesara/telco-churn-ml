import os
import numpy as np
import pandas as pd
import matplotlib.pyplot as plt
import seaborn as sns
from scipy import stats

sns.set_theme(style="whitegrid", palette="Set2")
plt.rcParams["figure.dpi"] = 110
os.makedirs("../figures", exist_ok=True)

DATA_PATH = "../data/WA_Fn-UseC_-Telco-Customer-Churn.csv"
df = pd.read_csv(DATA_PATH)

def save(name):
    plt.tight_layout()
    plt.savefig(f"../figures/{name}.png", bbox_inches="tight")
    plt.show()
    plt.close("all")