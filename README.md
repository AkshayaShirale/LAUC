# Matrix Rank Learning Tool

An educational project for learning matrix rank through **Row Echelon Form** and **Normal Form**. It includes an interactive browser-based visualizer and two Python example scripts.

## Live website

After deploying this repository with Vercel, the website will be available at your Vercel deployment URL.

## Project structure

```text
matrix-rank-project/
├── index.html          # Website homepage (HTML, CSS and JavaScript)
├── normal.py           # Python example for normal-form reduction
├── row_echelon.py      # Python example for row-echelon reduction and rank
├── requirements.txt    # Python dependency list
└── README.md           # Project documentation
```

## Website features

- Choose between Row Echelon Form and Normal Form.
- Enter a matrix with up to 6 rows and 6 columns.
- View the reduction process step by step.
- Play, pause, move forward/backward, or jump through the operation history.
- View the final matrix rank and a short theory section.

## Run the website locally

No Python installation or build step is needed for the website.

1. Download or clone this repository.
2. Open `index.html` in a modern browser.

## Run the Python examples

Install Python, then install the dependency:

```bash
pip install -r requirements.txt
```

Run either example:

```bash
python row_echelon.py
python normal.py
```

The Python scripts use the example matrix written inside each file. They are separate learning examples; they are not connected to the website's interactive matrix input.

## Deploy on GitHub and Vercel

### GitHub

1. Create a new GitHub repository.
2. Upload all files and folders from this project.
3. Make sure `index.html` is in the repository's top-level (root) folder.
4. Commit and push the files.

### Vercel

1. Sign in to Vercel and choose **Add New → Project**.
2. Import this GitHub repository.
3. For a plain HTML/CSS/JavaScript project, choose **Other** as the framework preset if prompted.
4. Leave the Build Command empty.
5. Set the Output Directory to `.` if Vercel asks for one.
6. Deploy.

**Important:** Vercel will host the static website (`index.html`). It will not automatically run the Python scripts as a backend. The Python files remain available in GitHub for users to view or download. A separate backend would be needed if you later want the website to execute Python code.

## Technologies

- HTML
- CSS
- JavaScript
- Python
- NumPy

## Contributors

Add your project team members' names here.
