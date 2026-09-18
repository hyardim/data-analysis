# 🚀 Quant & Data Blog Simulations

Welcome to the companion code repository for my blog at [hakanyardim.com](https://hakanyardim.com). 

This repository houses the Jupyter Notebooks, Python scripts, and mathematical simulations that back up the articles I write about game theory, probability, data analysis, and quantitative finance. While math on a page is great, I believe in proving concepts with code. 

## 📂 Notebook Directory

Here are the current simulations available in this repository:

### 1. The Winner's Curse (Game Theory & Adverse Selection)
* **File:** [`winnersCurse.ipynb`](winnersCurse.ipynb)
* **Article:** [Read the full blog post on hakanyardim.com](https://hakanyardim.com/blog/winners-curse)
* **Description:** A Python simulation proving the "Winner's Curse." It demonstrates why bidding on an item with a uniformly distributed unknown value guarantees a negative expected profit, even if a buyer is willing to pay you 1.5x its true worth. 

### 2. The Pólya Urn (Probability, Martingales & Path Dependence)
* **File:** [`polyaUrn.ipynb`](polyaUrn.ipynb)
* **Article:** [Read the full blog post on hakanyardim.com](https://hakanyardim.com/blog/polya-urn)
* **Description:** A reinforced urn where every draw makes that colour more likely next time. The simulation shows the paradox: the marginal probability stays pinned at exactly 1/2 forever — identical to a fair coin — yet the long-run fraction converges to Uniform(0, 1), so finishing 95% red is as likely as finishing 50/50. Also computes the 3-draw probabilities exactly to demonstrate exchangeability, and compares reinforcement strengths against a fair coin.

*(More topics on Linearity of Expectation and Markov Chains coming soon!)*

## 🛠️ How to Use This Repo

If you want to play with the parameters (like changing the museum's payout multiplier or adjusting your bid) to see how it affects the expected value, feel free to run the notebooks yourself!

1. Clone the repository:
   ```bash
   git clone [https://github.com/hyardim/website-blog-posts.git](https://github.com/hyardim/website-blog-posts.git)
   
