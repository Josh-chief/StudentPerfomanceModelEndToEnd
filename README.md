# Student Performance Prediction

A Flask web application that estimates a student's math score from their student context, reading score, and writing score.

- **Live demo:** [studentperfomancemodelendtoend.onrender.com](https://studentperfomancemodelendtoend.onrender.com)
- **Prediction form:** [Open the prediction form](https://studentperfomancemodelendtoend.onrender.com/predictdata)

> The result is a model estimate for reflection, not an official grade or a measure of a student's ability.

## What the app uses

The prediction form accepts:

- Gender
- Dataset race/ethnicity group (A-E)
- Parental education level
- Lunch type
- Test preparation status
- Reading and writing scores (0-100)

The saved preprocessing pipeline transforms these inputs before the trained regression model estimates the math score.

## Run locally

Use Python 3.12. The saved model artifacts were created with scikit-learn 1.3.2, so the dependency versions in `requirements.txt` are intentionally constrained for compatibility.

In PowerShell, from the project root:

```powershell
py -3.12 -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
python app.py
```

Open the app at [http://127.0.0.1:5000](http://127.0.0.1:5000). The prediction form is at [http://127.0.0.1:5000/predictdata](http://127.0.0.1:5000/predictdata).

## Notebooks

The `notebook/` directory contains the exploratory analysis and model-training notebooks:

- `1 . EDA STUDENT PERFORMANCE .ipynb`
- `2. MODEL TRAINING.ipynb`

To use the same environment as the app from Jupyter, install and register a kernel:

```powershell
python -m pip install ipykernel
python -m ipykernel install --user --name student-performance-py312 --display-name "Python 3.12 (Student Performance)"
```

Then select **Python 3.12 (Student Performance)** as the notebook kernel.

## Project layout

```text
app.py                  Flask routes and form handling
src/
  components/           Data ingestion, transformation, and model training
  pipeline/             Prediction and training pipelines
artifacts/
  model.pkl             Trained regression model
  preprocessor.pkl      Fitted feature preprocessor
notebook/               Exploratory analysis and training notebooks
templates/              Flask HTML templates
static/                 CSS and other static assets
Dockerfile              Production container configuration
requirements.txt        Python dependencies
```

## Deployment

The app is deployed on Render from the `main` branch. The `Dockerfile` installs the requirements and starts the Flask WSGI app with Gunicorn, binding to Render's `PORT`.

The current service uses Render's Free plan. Free instances spin down when idle, so the first request after inactivity may take around 50 seconds or longer. New commits pushed to `main` trigger an automatic deployment.

## License

The project's original source code is licensed under the MIT License. See [LICENSE](./LICENSE).

Datasets, model artifacts, and third-party dependencies may have separate terms; check their sources before reusing them.
