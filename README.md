# Python-Libraries-Labsheets1 code 1
import numpy as np

a = np.array([1, 2, 3, 4])
b = np.arange(6).reshape(2, 3)
c = np.array([[10, 20], [30, 40], [50, 60]])

np.savez("three_arrays.npz", first=a, second=b, third=c)

data = np.load("three_arrays.npz")

print("Arrays stored in the NPZ file:")
print(data.files)

for name in data.files:
    print(f"{name}:")
    print(data[name])
Code 2:
import numpy as np

arr = np.arange(1, 26).reshape(5, 5)
reversed_rows = arr[::-1]

print("Original:")
print(arr)
print("Rows reversed:")
print(reversed_rows)
Code 3:
import numpy as np

arr = np.array([10, 20, 30, 40, 50], dtype=float)
normalized = (arr - arr.min()) / (arr.max() - arr.min())

print("Original:", arr)
print("Normalized:", normalized)
Code 4:
import numpy as np

arr = np.arange(32).reshape(2, 4, 4)
part1, part2 = np.split(arr, 2, axis=0)

print("Original shape:", arr.shape)
print("Part 1:")
print(part1)
print("Part 2:")
print(part2)
Code 5:
import numpy as np

arr = np.array([10, 12, 11, 13, 12, 14, 100, 9, 11, 10], dtype=float)

mean = np.mean(arr)
std = np.std(arr)

lower = mean - 2 * std
upper = mean + 2 * std

filtered = arr[(arr >= lower) & (arr <= upper)]

print("Original array:", arr)
print("Mean:", mean)
print("Standard deviation:", std)
print("Valid range:", lower, "to", upper)
print("Array without outliers:", filtered)
Code 6:
import numpy as np

arr = np.arange(1, 18)
parts = np.array_split(arr, 4)

print("Original array:", arr)

for i, part in enumerate(parts, start=1):
    print(f"Part {i}: {part}, Size: {part.size}")
