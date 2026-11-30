# YSMAI HVAC Monitoring

A Python research prototype for simulated HVAC/engine-condition monitoring. It combines generated sensor readings, threshold-based state logic, optional machine-learning inference, maintenance-task scheduling, and a local Flask API. It does not ingest measurements from physical HVAC equipment.

## Overview

The enhanced path models temperature warm-up, drift, and injected faults; derives synthetic RPM, oil-pressure, vibration, and voltage values; and evaluates them with a six-state, debounced finite state machine. Optional model code provides fault classification, vibration anomaly scoring, and pressure prediction. Outputs are intended for experimentation and frontend integration, not operational control.

## System Architecture

| File | Responsibility |
| --- | --- |
| `server.py` | Flask and Flask-CORS API entrypoint; constructs the enhanced controller and binds to `localhost:8000`. |
| `controller_enhanced.py` | Orchestrates the simulator, enhanced agent, dynamic scheduler, decision tracker, and optional ML insights. It generates correlated sensor values in code. |
| `simulator.py` | Generates temperature warm-up, drift, and optional fault-injection behavior. |
| `agent_enhanced.py` | Implements the six states `IDLE`, `WARMUP`, `NORMAL`, `WARNING`, `CRITICAL`, and `SHUTDOWN`, with debounce timing, diagnostic codes, drift tracking, and an estimated RUL. |
| `scheduler_dynamic.py` | Scores and orders simulated maintenance tasks, including tasks triggered by diagnostic codes. |
| `decision_tracker.py` | Keeps decision events and summary statistics in memory. |
| `ml_training_kaggle.py` | Defines Random Forest, Isolation Forest, and Linear Regression training/inference. Dataset loading can fall back to synthetic data. |
| `firebase_integration.py`, `session_manager.py` | Separate Firestore and session/checkpoint helper modules; credentials and service configuration are not included. |

There is also a legacy demonstration path: `main.py` uses `controller.py`, `agent.py`, and `scheduler.py`, which implement the earlier three-state temperature FSM. It is separate from the enhanced API path.

## Setup & Run

The dependency manifest is `requirements_polished.txt` (there is no root `requirements.txt`). The Flask server imports Flask and Flask-CORS, which are not listed in that manifest, so install them explicitly as well:

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements_polished.txt Flask Flask-Cors
```

Start the enhanced API server on `localhost:8000`:

```bash
python3 server.py
```

Run the older, console-based simulation demonstration instead:

```bash
python3 main.py
```

Optional model training is defined by `train_models_kaggle.py`. It may require Kaggle credentials and access to the referenced datasets; its code has a synthetic-data fallback, so generated metrics should not be presented as results on real-world HVAC measurements without verifying the data source.

The existing `test_unit.py` and `test_integration.py` exercise the legacy simulator, three-state agent, and scheduler. They do not provide full validation of the enhanced API or its ML pipeline.

## Scope & Limitations

- Sensor values are simulated in `controller_enhanced.py`; no hardware adapter or real sensor ingestion is implemented.
- The code uses engine-oriented signals and diagnostic-code logic within an HVAC-labelled project. Thresholds, diagnostic codes, and synthetic relationships need domain review before any real equipment use.
- The ML trainer may use synthetic fallback data. The tracked `models/` directory currently contains a training report but no trained model files; performance claims require a documented dataset, reproducible evaluation, and independent validation.
- This is a research/educational prototype, not production-ready or safety-certified software. The checked-in historical backend validation report records one failed assertion; treat it as a development artifact, not proof of a passing production test suite.

## Related Publication

This HVAC monitoring project is separate from the published heavy-diesel predictive-maintenance paper by Simran et al., SOMET 2026, IOS Press: [https://doi.org/10.3233/FAIA260763](https://doi.org/10.3233/FAIA260763).

## License

See [LICENSE](LICENSE).
