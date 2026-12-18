.venv permet d'isoler les dependances 

python -m pip install -r requirements.txt
pre-commit install --hook-type commit-msg
pytest -v
