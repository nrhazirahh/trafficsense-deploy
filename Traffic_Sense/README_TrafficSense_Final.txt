TrafficSense - Final Madrid Dataset / XGBoost 80:20 update

This package preserves the existing TrafficSense app layout and forecast-page design.
The main updates are limited to the Madrid dataset feature mapping and the uploaded
XGBoost 80:20 model pipeline, including the categorical input conversion needed by
its fitted OneHotEncoder.

PROJECT STRUCTURE (place these files in your existing project)

Traffic_Volume_Prediction_FYP/
  dataset/
    features_hourly.csv                 (keep your existing dataset)
  notebooks/
    XGBoost_Results/
      XGBoost_80_20_Model.joblib         (included in this package)
  Traffic_Sense/
    app.py                              (included in this package)
  requirements.txt                      (included in this package)

INSTALL / RUN

1. Extract this ZIP into your existing project root, preserving the folders.
2. Keep your existing dataset at dataset/features_hourly.csv.
3. Open Anaconda Prompt:

   conda activate cnn_lstm
   cd C:\Users\USER\Traffic_Volume_Prediction_FYP
   pip install -r requirements.txt
   streamlit run Traffic_Sense\app.py

MODEL ARTIFACT DETAILS

The uploaded XGBoost_80_20_Model.joblib is a complete scikit-learn Pipeline:
- ColumnTransformer preprocessing step
- XGBRegressor prediction step

No separate preprocessing/encoder file is required for this artifact.

The fitted pipeline expects 20 raw fields in this exact order:
lag_1, lag_2, lag_24, lag_168, hour, dayofweek, month, is_weekend,
hour_sin, hour_cos, is_holiday, temperature, wind, precipitation,
lanes, maxspeed, oneway, length, highway_code, highway.

The fitted categorical encoder expects highway_code and highway as strings.
The dashboard converts these fields to strings before calling the pipeline.

COMPATIBILITY

The model file was serialized with scikit-learn 1.9.1. The provided requirements
pin scikit-learn==1.9.1 to match its saved preprocessing pipeline. A different
scikit-learn version can produce compatibility warnings or behavior differences.

MODEL INTELLIGENCE

The Model Intelligence page displays the recorded test-set results for Random
Forest, XGBoost, LSTM and CNN-LSTM for both 70:30 and 80:20 partitions. Validation/
selection metrics are kept distinct from held-out test metrics.

LIMITATIONS

- The app uses historical/offline traffic data. It is not a live feed.
- The forecast horizon is one hour ahead.
- The dataset contains sensor IDs and road characteristics, not street names or GPS.
- Road volume bands are descriptive, not verified congestion measurements.
