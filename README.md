# IoT Portfolio, Group 18: what your phone knows

Can the sensors in a phone tell what you are doing? We trained machine learning and deep learning models to recognise everyday activities, then tested them on our own Apple Fitness data.

**View everything in the browser (no download needed):**
- **Notebook with all code and results:** [Kaggle notebook](https://www.kaggle.com/code/abdullahmubashir/iot-portfolio-group-18)
- **Datasets as tables:** [Kaggle dataset](https://www.kaggle.com/datasets/abdullahmubashir/iot-portfolio-group-18-data)

## Folders

- **notebooks**: three notebooks, already run, so the results and charts are visible
  1. Activity recognition on the public UCI HAR dataset
  2. Cleaning our own Apple Fitness data
  3. GPS models tested on our own data
- **data**: the public dataset (UCI HAR) and our private dataset (all runs together, plus one file per group member)
- **results**: saved numbers and all charts

## Results

| Data | Models | Accuracy |
|---|---|---|
| UCI HAR, 9 people the models never saw | Random Forest, 1D CNN, 1D CNN (accelerometer only) | 92.6%, 91.6%, 90.9% |
| Our Apple Fitness data | Random Forest, 1D CNN, LSTM | 97.3%, 97.8%, 97.3% |

## Datasets

- **Public:** UCI HAR, Reyes-Ortiz et al. (2013), doi:10.24432/C54S4K. GPS models were trained on Endomondo, Ni, Muhlstein and McAuley (2019).
- **Private:** our anonymised Apple Fitness runs. No names, real coordinates or clock times are stored.
