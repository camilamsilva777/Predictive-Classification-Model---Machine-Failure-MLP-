# Industrial Predictive Maintenance: Machine Failure Detection using Neural Networks (MLP)

## 📘 About the Project
This project demonstrates the application of **Machine Learning** in a **Predictive Maintenance** context, using industrial sensor data to **predict equipment failures**.

The goal is to anticipate operational issues based on patterns detected in variables such as temperature, torque, rotation, and tool wear.

---

## ⚙️ Objective
Train and evaluate different architectures of **Multilayer Perceptron (MLP)** neural networks to identify patterns that indicate **specific types of machine failures** in an industrial environment.

---

## 🧠 Network Configurations Tested
Different neural network configurations were used to evaluate accuracy and generate classification reports, as listed below:

* 1 hidden layer: 10 neurons
* 1 hidden layer: 50 neurons
* 1 hidden layer: 100 neurons
* 2 hidden layers: 10 and 10 neurons
* 2 hidden layers: 50 and 50 neurons
* 2 hidden layers: 100 and 100 neurons

*** You can check each configuration by doing the following steps:

1. **Prerequisite:** Make sure you have [Git](https://git-scm.com/) and Python installed.

2. **Clone the repository:**

   ```bash
   git clone https://github.com/your-username/repository-name.git
   ```

3. **Navigate to the folder and install dependencies:**

   ```bash
   cd repository-name
   pip install pandas numpy scikit-learn matplotlib seaborn
   ```

4. **Run the script:**

   ```bash
   python faildetectionmlp.py
   ```

5. **Load the notebook:**

   * **If using Google Colab:**

     1. Upload the file `faildetectionmlp.ipynb`.
     2. Run the cells in order.
   * **If using Jupyter Notebook (locally):**

     ```bash
     jupyter notebook faildetectionmlp.ipynb
     ```

6. **Run the code:** Simply execute all cells in order to reproduce the entire analysis.

---

## 📊 Dataset
The dataset contains records from rotating machinery, with sensors that measure temperature, rotational speed, torque, and tool wear.  
Each row represents the state of the machine at a specific moment.

| Column                      | Description |
|-----------------------------|--------------|
| `UDI` | Unique identifier for the sample |
| `ID Produto` | Product code being manufactured |
| `Tipo` | Product type (H, L, M) |
| `Temperatura Ar [K]` | Ambient air temperature |
| `Temperatura Processo [K]` | Internal process temperature |
| `Velocidade Rotacao [rpm]` | Machine shaft rotation speed |
| `Torque [Nm]` | Rotational force applied |
| `Desgaste Ferramenta [min]` | Tool usage time in minutes |
| `Alvo` | Indicates whether a failure occurred |
| `Tipo da Falha` | Specific failure type (Power Failure, Tool Wear, etc.) |

---

## 🧩 Predictive Modeling Pipeline
The workflow includes the following steps:

1. **Data Preprocessing**
   - Conversion of categorical variables into numeric (`Label Encoding`);
   - *Min-Max* normalization between 0 and 1.

2. **Correlation Analysis**
   - **Pearson Correlation** used to identify relationships between sensor readings.

3. **Dataset Split**
   - 70% for training | 30% for testing (random_state=42).

4. **Model Training**
   - Multiple **MLP Neural Network** architectures tested:
     - 1 hidden layer with 10, 50, and 100 neurons;
     - 2 hidden layers with 10/10, 50/50, and 100/100 neurons.

5. **Model Evaluation**
   - *Confusion Matrix*;
   - *Classification Report* (precision, recall, f1-score).

---

## 📈 Results
- **Overall Accuracy:** ~97.5%  
- The most useful configuration tested was the 2 hidden-layers: 100 neurons.

---

## 🛠️ Technologies

- **Language:** 
    * Python  

- **Libraries:** 
    * Pandas 
    * NumPy 
    * Scikit-learn 
    * Matplotlib 
    * Seaborn   

---

## 👩‍💻 Author

**Camila de Mendonça da Silva**

<p align="center">
  <a href="https://www.linkedin.com/in/camila-mendonça-6b9640353" target="_blank">
    <img src="https://img.shields.io/badge/LinkedIn-%230077B5.svg?&style=for-the-badge&logo=linkedin&logoColor=white" />
  </a>
   <a href="https://mail.google.com/mail/?view=cm&fs=1&to=camilamendonca777@gmail.com" target="_blank">
  <img src="https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white" />
</a>
</p>


---

