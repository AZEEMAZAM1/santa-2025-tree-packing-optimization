# 🎄 Santa 2025: Tree Packing Optimization

[![Kaggle Competition](https://img.shields.io/badge/Kaggle-Competition-20BEFF?logo=kaggle)](https://www.kaggle.com/competitions/santa-2025)
[![Python](https://img.shields.io/badge/Python-3.8+-3776AB?logo=python&logoColor=white)](https://python.org)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

A geometric optimization solution for [Kaggle's Santa 2025 Christmas Tree Packing Challenge](https://www.kaggle.com/competitions/santa-2025). The goal is to pack 1–200 Christmas trees into the smallest possible square bounding box.

## 📋 Problem Statement

Given Christmas trees of fixed shapes that can be rotated and positioned in 2D space:
- **Objective**: Find optimal tree placements that minimize the bounding box area
- **Constraint**: Trees cannot overlap (intersection allowed only at boundaries)
- **Challenge**: Balance between computational efficiency and packing density

## 🎯 Solution Approach

This implementation uses a **greedy placement algorithm** with several optimization techniques:

### Core Algorithm
1. **Incremental Building**: Constructs n+1 tree configurations from n-tree solutions
2. **Weighted Random Placement**: Uses `abs(sin(2*angle))` distribution to favor diagonal placement
3. **Binary Search Positioning**: Moves trees inward until collision, then backs up incrementally
4. **Collision Detection**: Leverages Shapely's geometric operations with spatial indexing

### Key Features
- **Precision Handling**: Uses Python `Decimal` with 25-digit precision for coordinate accuracy
- **Spatial Indexing**: STRtree for O(log n) nearest-neighbor queries
- **Visualization**: Generates plots showing tree arrangements for analysis

## 🛠️ Tech Stack

- **Python 3.8+**: Core programming language
- **Shapely 2.x**: Computational geometry library
- **NumPy/Pandas**: Numerical computations and data handling
- **Matplotlib**: Visualization of tree packing results

## 📊 Results

- **Score**: ~167 (lower is better)
- **Ranking**: Baseline solution for further optimization
- **Runtime**: ~48 seconds for 200-tree configuration

## 🚀 Usage

```python
# Initialize trees
placed_trees, box_size = initialize_trees(num_trees=200)

# Generate visualization
plot_results(box_size, placed_trees, num_trees=200)
```

## 📁 Repository Structure

```
├── README.md          # Project documentation
├── LICENSE            # MIT License
├── .gitignore         # Python gitignore
└── notebook.ipynb     # Kaggle notebook (link below)
```

## 🔗 Links

- **Kaggle Notebook**: [View on Kaggle](https://www.kaggle.com/code/mohammadazeem1/santa-2025-getting-started)
- **Competition**: [Santa 2025 Challenge](https://www.kaggle.com/competitions/santa-2025)

## 💡 Future Improvements

Potential optimization strategies:
- **Simulated Annealing**: Escape local minima through probabilistic acceptance
- **Genetic Algorithms**: Evolve solutions through crossover and mutation
- **Gradient Descent**: Fine-tune positions using continuous optimization
- **Multi-start Strategy**: Run multiple random initializations and keep best result

## 📈 Learning Outcomes

This project demonstrates:
- ✅ **Algorithm Design**: Greedy heuristics for NP-hard packing problems
- ✅ **Computational Geometry**: Working with complex polygon operations
- ✅ **Performance Optimization**: Spatial data structures for efficiency
- ✅ **Data Visualization**: Clear presentation of geometric results

## 👤 Author

**Muhammad Azeem**
- GitHub: [@AZEEMAZAM1](https://github.com/AZEEMAZAM1)
- Kaggle: [@mohammadazeem1](https://www.kaggle.com/mohammadazeem1)
- LinkedIn: [Connect](https://linkedin.com/in/your-profile)

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

---

⭐ **Star this repo** if you find it helpful for your own Kaggle competitions or portfolio!
