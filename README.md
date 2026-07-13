# Pediatric orthopaedic gait QC companion

Synthetic-data workflow for pediatric orthopaedic dry-lab support: gait metrics, EMG summaries, intervention events, clinical scores, and radiographic measurements.

This is not clinical advice and not a reproduction of any hospital workflow. It demonstrates how exported clinical-research tables can be validated, integrated, and reported reproducibly without uploading confidential data.

## Local Windows CMD test

```cmd
python -m pip install -r requirements.txt
python -m pip install -e .
python run.py demo --data-dir data --config configs\demo.yaml --output-dir results\demo
python -m pytest -q
```

## Analyze exported tables

```cmd
python run.py analyze --visits data\patient_visits.csv --gait data\gait_metrics.csv --emg data\emg_summary.csv --interventions data\interventions.csv --clinical data\clinical_scores.csv --radiographs data\radiographic_measurements.csv --config configs\demo.yaml --output-dir results\analysis
```

## Docker

```cmd
docker build -t pediatric-orthogait-qc .
docker run --rm -v "%cd%\results:/app/results" pediatric-orthogait-qc
```
