FROM python:3.11-slim 
RUN pip install --no-cache-dir mlflow==2.13.0 google-cloud-storage==2.16.0 
EXPOSE 8080 
CMD mlflow server --backend-store-uri sqlite:///mlflow.db --default-artifact-root gs://churn-b2-artifacts/mlflow-artifacts --host 0.0.0.0 --port 8080 
