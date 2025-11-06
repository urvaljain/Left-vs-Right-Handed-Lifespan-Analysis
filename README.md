# 🧠 Left vs Right-Handed Lifespan Analysis  
### Investigating if handedness truly impacts how long we live.  

---

## 📖 Overview
For decades, people have claimed that **left-handed individuals die younger** than right-handers.  
This project uses **Python, probability theory, and data analysis** to test whether that’s true —  
or just a statistical illusion caused by social reporting bias.  

We explore historical handedness data and death-age distributions  
to uncover whether being left-handed really affects lifespan.  

---

## 🎯 Objectives
- Analyze trends in left-handedness across generations  
- Model conditional probabilities like:  
  - **P(LH | A)** – Probability of being left-handed given age  
  - **P(A | LH)** – Probability of dying at a given age if left-handed  
- Compare mean death ages for left-handers vs right-handers  
- Observe how the myth changes between **1986** and **2018**

---

## 🧩 Methodology
1. Load handedness data (1986 survey) and U.S. death distribution data  
2. Create new derived columns: `Birth_year`, `Mean_lh`  
3. Calculate conditional probabilities:
   - `P(LH | A)`, `P(LH)`, `P(A | LH)`, `P(A | RH)`  
4. Visualize death-age distributions for both groups  
5. Compute and compare mean lifespan values  

---

## 🧠 Technologies Used
- **Python 3**
- **Pandas** – data handling  
- **NumPy** – numerical computation  
- **Matplotlib / Seaborn** – visualization  
- **Jupyter Notebook** – analysis & reporting  

---

## 📊 Key Insights
✅ Left-handedness rose sharply after the 1940s (social acceptance effect)  
✅ In 1986, left-handers appeared to die younger — an artifact of reporting bias  
✅ By 2018, lifespan difference nearly vanished  
✅ **Conclusion:** Handedness has no real biological impact on lifespan  

---

## 💡 Conclusion
The myth that *left-handed people die younger* is **statistically false**.  
It arose from older generations reporting fewer left-handers due to cultural bias.  
Once acceptance increased, both groups showed almost identical lifespan patterns.  

---

## 🚀 How to Run the Project
1. Clone this repository  
   ```bash
   git clone https://github.com/your-username/Left-vs-Right-Handed-Lifespan-Analysis.git
   cd Left-vs-Right-Handed-Lifespan-Analysis
   ```
2. Install dependencies  
   ```bash
   pip install pandas numpy matplotlib seaborn
   ```
3. Open the notebook  
   ```bash
   jupyter notebook Left_vs_Right_Handed_Lifespan_Analysis.ipynb
   ```
4. Run all cells in order  

---

## 📚 References
- National Geographic Handedness Survey (1986)  
- U.S. Mortality Statistics Dataset (public data used for simulation)  
- Psychology Today & Scientific American – studies on handedness and lifespan  

---
⭐ **If you liked this project, consider giving it a star on GitHub!**
