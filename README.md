# Savy-Texter

A FastAPI project initialized by SavyOps AI.

## Setup Instructions

1. **Clone the repository**:
   ```bash
   git clone https://github.com/devgenix/Savy-Texter.git
   cd Savy-Texter
   ```

2. **Create a virtual environment**:
   ```bash
   python -m venv venv
   source venv/bin/activate  # On Windows: venv\\Scripts\\activate
   ```

3. **Install dependencies**:
   ```bash
   pip install fastapi uvicorn
   ```

## Running the API

Start the development server:
```bash
uvicorn main:app --reload
```

The API will be available at `http://127.0.0.1:8000`.
Check the docs at `http://127.0.0.1:8000/docs`.
