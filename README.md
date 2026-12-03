# AlgoVision Lab 🔎

**An interactive algorithm visualization lab for exploring how sorting algorithms transform data, one operation at a time.**

The original notebook visualizes Bubble Sort and Selection Sort. **AlgoVision Lab 2.0** adds Insertion Sort, Merge Sort, Quick Sort, operation counters, replayable animations, and a Binary Search trace.

## ✨ Features

- **Animated sorting:** Observe sorting operations through dynamic bar-chart visualizations.
- **Custom datasets:** Experiment with user-defined arrays.
- **Algorithm comparison:** Compare Bubble Sort and Selection Sort on the same input.
- **Adjustable animation speed:** Control how quickly sorting steps are displayed.
- **Runtime measurement:** Observe execution times and explore differences in algorithm behavior.
- **Step-by-step learning:** Connect algorithm logic with the changes made to the data.

## 🧮 Algorithms

| Algorithm | Best case | Average case | Worst case | Extra space |
|---|---:|---:|---:|---:|
| Bubble Sort* | O(n) | O(n²) | O(n²) | O(1) |
| Selection Sort | O(n²) | O(n²) | O(n²) | O(1) |
| Insertion Sort | O(n) | O(n²) | O(n²) | O(1) |
| Merge Sort | O(n log n) | O(n log n) | O(n log n) | O(n) |
| Quick Sort | O(n log n) | O(n log n) | O(n²) | O(log n) average recursion |
| Binary Search | O(1) | O(log n) | O(log n) | O(1) iterative |

\*Bubble Sort achieves O(n) best-case time when implemented with an early-exit check for an already sorted array.

## 🛠️ Tech Stack

- **Python:** Algorithm implementation and execution
- **Matplotlib:** Animated visualizations
- **IPython:** Interactive notebook display
- **Jupyter Notebook:** Experimentation and execution

## 🚀 Getting Started

### Prerequisites

- Python 3
- Jupyter Notebook or Google Colab

### Run locally

1. Clone the repository:

   ```bash
   git clone https://github.com/MithravindaU/algovision-lab.git
   cd algovision-lab
   ```

2. Install the required dependencies:

   ```bash
   pip install matplotlib ipython notebook
   ```

   Install any additional packages imported by the notebooks if required.

3. Launch Jupyter:

   ```bash
   jupyter notebook
   ```

4. Open a notebook and run its cells in order.

   Start with `AlgoVision_Lab_2.0.ipynb` for the expanded visualizer, or explore the original notebooks `Bubble_Sort_Visualizer_v1.ipynb` and `Bubble_Sort_Visualizer_v2 final.ipynb`.

Alternatively, upload a notebook to Google Colab and execute it there.

## AlgoVision Lab 2.0

The expanded notebook is available here:

- [Open AlgoVision Lab 2.0 notebook](AlgoVision_Lab_2.0.ipynb)
- [Open in Google Colab](https://colab.research.google.com/github/MithravindaU/algovision-lab/blob/main/AlgoVision_Lab_2.0.ipynb)

It includes five sorting algorithms, operation counts, a replayable Matplotlib animation, and a Binary Search trace. The Quick Sort implementation uses a simple last-element pivot, so worst-case O(n²) behavior is possible. The notebook is designed for small educational examples rather than large-scale performance benchmarking.

## 🧪 Example

Input:

```python
[8, 5, 2, 9, 1]
```

Expected sorted output:

```python
[1, 2, 5, 8, 9]
```

During execution, the visualization illustrates how values move toward their sorted positions.

## 🎯 Learning Objectives

- Understand sorting algorithms beyond pseudocode.
- Observe comparisons and data movement.
- Explore differences between algorithmic complexity and measured runtime.
- Practice Python programming and computational thinking.

## 🗺️ Roadmap

- [x] Add Merge Sort and Quick Sort visualizations.
- [x] Add Binary Search trace.
- [x] Display comparison and movement counters.
- [x] Add replayable animation controls through notebook settings.
- [ ] Add automated unit tests and additional benchmarking datasets.
- [ ] Add a complexity comparison dashboard.
- [ ] Explore a standalone interactive web interface.

## 👩‍💻 Author

**Mithravinda U**

GitHub: [@MithravindaU](https://github.com/MithravindaU)

## 📄 License

No license is specified here. Add an appropriate open-source license to the repository if you intend to permit reuse and redistribution.

---

*Built as a learning project exploring algorithm visualization, Python, and performance analysis.*
