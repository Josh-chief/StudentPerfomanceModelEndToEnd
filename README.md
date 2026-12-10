## StudentPerformanceModelEndtoEndProject 

How to Run the Project (Step-by-Step Guide)

Use Python 3.12 for this project. The saved model artifacts were created with scikit-learn 1.3.2; newer versions may fail when loading the preprocessor.

1.Clone the Repository
Begin by cloning the project to your local machine:
git clone <your-repository-url>

2.Create an Environment and Install Dependencies
Open PowerShell in the project root directory. First verify that Python 3.12 is available:
py -3.12 --version

It must print Python 3.12.x. If it prints another version, install Python 3.12 before continuing.

Create and activate a virtual environment, then install the packages:
```
py -3.12 -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
```

To run the notebooks with this same environment, register it as a Jupyter kernel:
```
python -m pip install ipykernel
python -m ipykernel install --user --name student-performance-py312 --display-name "Python 3.12 (Student Performance)"
```

Then open the notebook and select **Python 3.12 (Student Performance)** as the kernel. If CatBoost is missing in an already-open notebook, stop and restart the kernel after installing the dependencies, or run:
```
python -m pip install catboost
```

3.Run the Application
Launch the app:
```
python app.py
```

4.Access the Web Application
Once the server is running, navigate to the following link in your browser:
http://127.0.0.1:5000

5.Access the Prediction Interface
To use the model prediction interface, append /predictdata to the URL:
http://127.0.0.1:5000/predictdata





