# Feature Fusion for Advanced Malicious PowerShell Detection

## 📄 Overview
This repository contains the dataset used in our research on detecting malicious PowerShell scripts through advanced feature fusion techniques.  

The dataset comprises a diverse collection of PowerShell scripts, including both **malicious** and **benign** examples. To ensure robustness, we included scripts with a variety of **obfuscation techniques**, enabling models to identify malicious patterns across multiple representations.  

---

## 📊 Dataset Summary
- **Total Scripts:** 24,702  
  - **Malicious:** 15,011  
  - **Benign:** 9,691  
- **Sources:**  
  - Previous research datasets  
  - [PowerShell Gallery](https://www.powershellgallery.com/)  
  - Public GitHub repositories  

---

## 📁 Dataset Structure
The dataset is provided in **PKL** format and contains **two columns**:  

| Column  | Description |
|---------|-------------|
| `script` | The raw PowerShell script text |
| `label`  | Classification label — **1** for malicious, **0** for benign |

**Example:**
| script                                   | label |
|------------------------------------------|-------|
| `Write-Host "Hello World"`               | 0     |
| `powershell -EncodedCommand SQBtA...`    | 1     |

---

## 📥 How to Download & Load the Dataset
The dataset is too large for direct storage in the repository and is instead provided in the **[Releases](../../releases)** section.

### 1️⃣ Download the Dataset
```bash
# Download the zip file from the latest release
wget https://github.com/AlahmadiAmal/Feature-Fusion-for-Advanced-Malicious-PowerShell-Detection/releases/tag/v1.0/dataset-scripts-labels-only.pkl.zip

# Unzip the file into the 'dataset' folder
unzip dataset-scripts-labels-only.pkl.zip -d dataset/

# (Optional) Remove the zip file
rm dataset-scripts-labels-only.pkl.zip
```

```python
import pandas as pd

# Load dataset from PKL file
dataset = pd.read_pickle('dataset/dataset-scripts-labels-only.pkl')

# Preview the first few rows
print(dataset.head())
```

---

## ⚠️ Disclaimer
This dataset contains malicious scripts intended for research and educational purposes **only**.  
**Do not execute** any scripts without proper sandboxing and safety measures.  

---