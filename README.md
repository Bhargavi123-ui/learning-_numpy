# learning-_numpy
Learning and practicing basic NumPy functions with simple examples.
import numpy as np
import matplotlib.pyplot as plt

years = [2023, 2024, 2025, 2026]

CSE = [100, 75, 82, 35]
ECE = [70, 30, 58, 35]
EEE = [30, 95, 30, 30]

x = np.arange(len(years))
width = 0.25

plt.bar(x - width, CSE, width, color="red", label="CSE")
plt.bar(x, ECE, width, color="green", label="ECE")
plt.bar(x + width, EEE, width, color="yellow", label="EEE")

plt.title("Campus Placements")
plt.xlabel("Years")
plt.ylabel("Placements")
plt.xticks(x, years)
plt.legend()
plt.show()
