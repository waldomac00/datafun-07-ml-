# datafun-07-ml
This repository demonstrates a standard workflow for setting up and managing a Python machine learning project with GitHub and Visual Studio Code.  
Repo link: [waldomac00/datafun-07-ml](https://github.com/waldomac00/datafun-07-ml)
## 1. GitHub Account and Repository
1. **Create a GitHub Account:** Sign up at [github.com](https://github.com).
2. **Create a New Repository:**  
   - Click **New** on your GitHub homepage.  
   - Name the repository **`datafun-07-ml`**.  
   - Add a description (optional) and choose **Public** or **Private**.  
   - Check **"Add a README file"** to initialize with a README.
## 2. Local Setup and Cloning
1. **Create a Project Folder:**  
   - On your computer, make a folder for repositories, e.g., `C:\Repos`.  
2. **Clone the Repository:**  
   Open Visual Studio Code and run in the terminal:
   (bash)
   cd C:\Repos
   git clone https://github.com/waldomac00/datafun-07-ml.git
   A new folder named `datafun-07-ml` will appear in `C:\Repos`.
## 3. Adding and Syncing Files
1. **Add Project Files:**  
   - `.gitignore` → tell Git which files/folders to ignore (e.g., `.venv/`).  
   - `requirements.txt` → list Python packages your project depends on.  
2. **Sync Changes with GitHub:**  
   (bash)
   git add .
   git commit -m "Add .gitignore and requirements.txt"
   git push -u origin main
## 4. Virtual Environment Setup
Create a local virtual environment for isolated dependencies:
(bash)
py -m venv .venv
- This creates a folder named `.venv` containing a local Python environment.
- Activate the environment before installing packages:
  (bash)
  .venv\Scripts\activate   # Windows
  source .venv/bin/activate  # Mac/Linux
Install dependencies from `requirements.txt`:
(bash)
pip install -r requirements.txt
## 5. Project Structure (Suggested)
A recommended structure for organizing your ML project:
(datafun-07-ml/)
│
├── data/               # Datasets (ignored in .gitignore if large)
├── notebooks/          # Jupyter notebooks for exploration
├── src/                # Source code (modules, scripts)
├── tests/              # Unit tests
├── .gitignore          # Git ignore file
├── requirements.txt    # Project dependencies
├── README.md           # Project documentation
└── .venv/              # Virtual environment (ignored by Git)
## 6. Next Steps
- Add Python scripts or notebooks for your machine learning tasks.
- Update `requirements.txt` when installing new packages:
  (bash)
  pip freeze > requirements.txt
- Commit and push regularly to sync with GitHub.
✅ With this setup, you’ll have a clean, professional Python project repository ready for machine learning exploration.
