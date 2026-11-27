# ⚡ Azure Electricity Consumption Forecasting

An end-to-end Data Engineering and Machine Learning project to forecast electricity consumption using historical PJME data and Microsoft Azure services.

## 🎯 Project Objective

Build a cloud-based data pipeline that collects, stores, prepares, and processes electricity consumption data, then trains a Machine Learning model to generate predictions.

## 🏗️ Architecture

The project follows this workflow:

1. **Data Ingestion:** Azure Data Factory collects and transfers the electricity dataset.
2. **Data Storage:** Azure Data Lake Storage Gen2 stores raw and processed data.
3. **Data Preparation:** Azure Machine Learning handles missing values, duplicates, and feature engineering.
4. **Model Training:** A Linear Regression model is trained and evaluated.
5. **Model Management:** The trained model is registered in Azure Machine Learning.
6. **Inference:** A real-time inference pipeline is prepared to generate predictions from new data.

## 🛠️ Technologies Used

- Microsoft Azure
- Azure Data Factory
- Azure Data Lake Storage Gen2
- Azure Machine Learning
- Azure Compute
- Python
- Pandas
- Machine Learning
- Linear Regression

## 📊 Dataset

The project uses historical hourly electricity consumption data from the **PJM East (PJME)** region.

Main columns:
- `Datetime`: Date and time of the measurement.
- `PJME_MW`: Electricity consumption in megawatts.


## 🚀 Learning Outcomes

- Building cloud-based data pipelines.
- Working with Azure Data Factory and Data Lake Storage.
- Preparing datasets for Machine Learning.
- Training and registering a Machine Learning model.
- Understanding the end-to-end data lifecycle on Azure.

---

