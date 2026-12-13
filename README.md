<div align="center">

<img src="assets/header.svg" width="100%" alt="Python Codes — Programs, Practice Problems & Mini Projects" />

<br/>

![Python](https://img.shields.io/badge/Python-D1171B?style=for-the-badge&logo=python&logoColor=white&labelColor=000000)
![Practice](https://img.shields.io/badge/Practice-Problems-FFD700?style=for-the-badge&labelColor=000000)
![Topics](https://img.shields.io/badge/Topics-9-EC1C24?style=for-the-badge&labelColor=000000)
![Status](https://img.shields.io/badge/Status-Active-FFD700?style=for-the-badge&labelColor=000000)
![License](https://img.shields.io/badge/License-MIT-D1171B?style=for-the-badge&labelColor=000000)

<br/>

> *A collection of Python programs, practice problems, algorithms, and mini projects*
> *for learning and improving Python programming skills.*

</div>

<br/>

<div align="center">
<img width="100%" src="https://capsule-render.vercel.app/api?type=rect&color=0:000000,25:EC1C24,50:FFD700,75:EC1C24,100:000000&height=4" />
</div>

<br/>

## 🧭 &nbsp;Quick Navigation

<div align="center">

[📁 Structure](#-repository-structure) &nbsp;·&nbsp;
[🧠 Topics](#-topics-covered) &nbsp;·&nbsp;
[⏱️ Complexity](#%EF%B8%8F-complexity-cheat-sheet) &nbsp;·&nbsp;
[🚀 Run](#-getting-started) &nbsp;·&nbsp;
[👤 Author](#-author)

</div>

<br/>

<div align="center">
<img width="100%" src="https://capsule-render.vercel.app/api?type=rect&color=0:000000,25:EC1C24,50:FFD700,75:EC1C24,100:000000&height=4" />
</div>

<br/>

## 📁 &nbsp;Repository Structure

```
📦 python-codes
│
├── 📂 Bubble sort        →  Sorting by repeated adjacent swaps
├── 📂 Dictionaries       →  Key-value data and common operations
├── 📂 File Handeling     →  Reading, writing & managing files
├── 📂 Fun Code           →  Creative and experimental programs
├── 📂 Functions          →  Reusable blocks of code
├── 📂 Insertion Sort     →  Sorting by inserting into place
├── 📂 Lists              →  Ordered, mutable sequences
├── 📂 Practice           →  Extra practice problems
├── 📂 Tuples and Sets    →  Immutable sequences & unique collections
│
├── 📂 assets             →  README header & footer graphics
├── 📄 .gitignore
├── 📄 LICENSE
└── 📄 README.md
```

<br/>

<div align="center">
<img width="100%" src="https://capsule-render.vercel.app/api?type=rect&color=0:000000,25:EC1C24,50:FFD700,75:EC1C24,100:000000&height=4" />
</div>

<br/>

## 🧠 &nbsp;Topics Covered

<div align="center">

| # | Topic | Core Idea | Type |
|:-:|:------|:----------|:----:|
| `01` | 📋 **Lists** | Ordered, changeable collections | Data Structure |
| `02` | 🔒 **Tuples and Sets** | Immutable sequences & unique elements | Data Structure |
| `03` | 🗝️ **Dictionaries** | Key-value pairs with fast lookup | Data Structure |
| `04` | 🧩 **Functions** | Reusable, organised blocks of logic | Concept |
| `05` | 📂 **File Handling** | Reading from and writing to files | Concept |
| `06` | 🫧 **Bubble Sort** | Swap adjacent elements until sorted | Algorithm |
| `07` | 📥 **Insertion Sort** | Build a sorted list one item at a time | Algorithm |
| `08` | 🎮 **Fun Code** | Creative mini programs | Projects |
| `09` | 💪 **Practice** | Extra problems to sharpen skills | Exercises |

</div>

<br/>

<div align="center">
<img width="100%" src="https://capsule-render.vercel.app/api?type=rect&color=0:000000,25:EC1C24,50:FFD700,75:EC1C24,100:000000&height=4" />
</div>

<br/>

## 🗺️ &nbsp;Suggested Learning Path

<div align="center">

```
  ┌─────────┐   ┌───────────────┐   ┌──────────────┐   ┌───────────┐
  │  Lists  │ ─▶│ Tuples & Sets │ ─▶│ Dictionaries │ ─▶│ Functions │
  └─────────┘   └───────────────┘   └──────────────┘   └───────────┘
                                                              │
                                                              ▼
  ┌──────────┐   ┌────────────────┐   ┌─────────────┐   ┌───────────────┐
  │ Practice │ ◀─│ Insertion Sort │ ◀─│ Bubble Sort │ ◀─│ File Handling │
  └──────────┘   └────────────────┘   └─────────────┘   └───────────────┘
        │
        ▼
  ┌──────────┐
  │ Fun Code │
  └──────────┘
```

</div>

<br/>

<div align="center">
<img width="100%" src="https://capsule-render.vercel.app/api?type=rect&color=0:000000,25:EC1C24,50:FFD700,75:EC1C24,100:000000&height=4" />
</div>

<br/>

## ⏱️ &nbsp;Complexity Cheat Sheet

<details open>
<summary><b>&nbsp;📦 &nbsp;Python Built-in Collections</b></summary>

<br/>

<div align="center">

| Type | Index / Lookup | Search (`in`) | Insert | Delete |
|:-----|:--------------:|:-------------:|:------:|:------:|
| **list** | `O(1)` | `O(n)` | `O(n)`† | `O(n)` |
| **tuple** | `O(1)` | `O(n)` | — immutable | — immutable |
| **set** | — | `O(1)` avg | `O(1)` avg | `O(1)` avg |
| **dict** | `O(1)` avg | `O(1)` avg | `O(1)` avg | `O(1)` avg |

<sub>† `append()` at the end is `O(1)` amortized; inserting elsewhere is `O(n)`</sub>

</div>

</details>

<details>
<summary><b>&nbsp;🔢 &nbsp;Sorting Algorithms</b></summary>

<br/>

<div align="center">

| Algorithm | Best | Average | Worst | Space |
|:----------|:----:|:-------:|:-----:|:-----:|
| **Bubble Sort** | `O(n)` | `O(n²)` | `O(n²)` | `O(1)` |
| **Insertion Sort** | `O(n)` | `O(n²)` | `O(n²)` | `O(1)` |
| **`sorted()` / `list.sort()`** | `O(n)` | `O(n log n)` | `O(n log n)` | `O(n)` |

<sub>`Bubble Sort` is `O(n)` in the best case only with an early-exit check</sub>

</div>

</details>

<br/>

<div align="center">
<img width="100%" src="https://capsule-render.vercel.app/api?type=rect&color=0:000000,25:EC1C24,50:FFD700,75:EC1C24,100:000000&height=4" />
</div>

<br/>

## 🚀 &nbsp;Getting Started

**`Step 1`** &nbsp; Clone the repository

```bash
git clone https://github.com/hell-codes/python-codes.git
cd python-codes
```

**`Step 2`** &nbsp; Run any program

```bash
python3 "Lists/<file_name>.py"
```

> On Windows, use `python` instead of `python3`.

> **Prerequisites:** Python 3.8+ &nbsp;·&nbsp; any editor (VS Code, PyCharm, IDLE)

<br/>

<div align="center">
<img width="100%" src="https://capsule-render.vercel.app/api?type=rect&color=0:000000,25:EC1C24,50:FFD700,75:EC1C24,100:000000&height=4" />
</div>

<br/>

## 🌟 &nbsp;Why This Repo

<div align="center">

| 🧩 Organised | 🔁 Hands-on | 📈 Progressive |
|:---:|:---:|:---:|
| One folder per concept | Programs and practice problems | Basics first, algorithms and projects after |

</div>

<br/>

<div align="center">
<img width="100%" src="https://capsule-render.vercel.app/api?type=rect&color=0:000000,25:EC1C24,50:FFD700,75:EC1C24,100:000000&height=4" />
</div>

<br/>

## 👤 &nbsp;Author

<div align="center">

### Prabin Yadav

*B.Tech Computer Science &nbsp;·&nbsp; Amrita Vishwa Vidyapeetham, Chennai*

<br/>

<a href="https://prabinyadav.dev">
  <img src="https://img.shields.io/badge/Portfolio-prabinyadav.dev-EC1C24?style=for-the-badge&labelColor=000000" />
</a>
&nbsp;
<a href="https://github.com/hell-codes">
  <img src="https://img.shields.io/badge/GitHub-hell--codes-FFD700?style=for-the-badge&logo=github&logoColor=white&labelColor=000000" />
</a>

</div>

<br/>

<div align="center">
<img width="100%" src="https://capsule-render.vercel.app/api?type=rect&color=0:000000,25:EC1C24,50:FFD700,75:EC1C24,100:000000&height=4" />
</div>

<br/>

## 📄 &nbsp;License

This repository is licensed under the **MIT License** — see the [LICENSE](./LICENSE) file for details.

<br/>

<div align="center">

<img src="assets/footer.svg" width="100%" alt="Code. Debug. Repeat." />

<br/>

⭐ &nbsp;**Found this helpful? Leave a star — it keeps the motivation going!** &nbsp;⭐

</div>
