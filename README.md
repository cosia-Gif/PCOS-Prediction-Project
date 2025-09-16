# PCOS Prediction and Awareness Project

## Why This Matters

Polycystic Ovary Syndrome (PCOS) is one of the most common hormonal disorders affecting women of reproductive age, yet it remains dramatically underdiagnosed and misunderstood. With an estimated 6-13% of reproductive-aged women affected worldwide—that's over 65 million women globally—PCOS represents a silent health crisis that demands urgent attention.

The statistics are sobering: up to 70% of women with PCOS remain undiagnosed, leaving millions without proper care or understanding of their condition. This lack of awareness has devastating consequences. PCOS is the leading cause of female infertility, but its impact extends far beyond reproductive health. Women with PCOS face significantly higher risks of developing type 2 diabetes, cardiovascular disease, endometrial cancer, sleep apnea, and mental health challenges including depression and anxiety.

The economic burden is equally staggering. PCOS-related healthcare costs amount to billions of dollars annually, while the personal cost to women—measured in missed opportunities, reduced quality of life, and untreated health complications—is immeasurable. Perhaps most tragically, many of these outcomes could be prevented or mitigated with early detection and proper management.

This disparity in awareness and diagnosis is particularly pronounced among different populations. Research shows that Black women are disproportionately underdiagnosed despite being at higher risk for severe complications. Young women and adolescents often go years without understanding why they experience irregular periods, unexplained weight gain, or excessive hair growth—symptoms that could indicate PCOS.

## Project Overview

This project leverages machine learning to address the PCOS awareness and diagnosis gap. Using predictive modeling on clinical and lifestyle data, we aim to create tools that could help identify women who may be at risk for PCOS, potentially enabling earlier intervention and better health outcomes.

Our work focuses on building accurate prediction models that could serve as screening tools, helping healthcare providers identify potential PCOS cases more efficiently and prompting further clinical evaluation. By making these tools accessible and understandable, we hope to contribute to increased awareness and earlier detection of this critical health condition.

## Technical Implementation

The project implements several machine learning approaches to predict PCOS risk based on various clinical parameters and lifestyle factors. Our models are trained on carefully preprocessed datasets to ensure robust and reliable predictions.

### Project Structure

- **Data/**: Contains the PCOS prediction dataset sourced from Kaggle, along with processed training data
- **Notebooks/**: Jupyter notebooks for data exploration, model development, and analysis
  - `pcos-dataset-exploration.ipynb`: Initial data analysis and visualization
  - `pcos_prediction.ipynb`: Core prediction model development
  - `PCOS_country_extension.ipynb`: Extended analysis and geographic considerations
- **Graphs/**: Visualization outputs from data analysis
- **Images/**: Supporting visual materials
- **Scalers/**: Saved preprocessing objects for consistent data transformation
- **best_pcos_model.keras**: Trained neural network model for PCOS prediction

### Dataset

The primary dataset used in this project was obtained from Kaggle and contains clinical and lifestyle features relevant to PCOS diagnosis. The data includes various hormonal markers, physical measurements, and lifestyle factors that have been identified as potential indicators of PCOS.

### Methodology

Our approach combines traditional machine learning techniques with deep learning models to create robust prediction systems. We employ comprehensive data preprocessing, feature engineering, and model validation to ensure our predictions are both accurate and clinically meaningful.

## Academic Context

This project was completed as part of the Programming for Data Science course at CentraleSupélec, demonstrating the application of advanced data science techniques to address real-world healthcare challenges. The work showcases the potential for interdisciplinary collaboration between computer science and medical research in tackling complex health issues.

## Impact and Future Directions

While this project represents an academic exercise, it highlights the tremendous potential for data science to contribute to women's health awareness and early disease detection. Future developments could include:

- Integration with healthcare information systems for real-time screening
- Development of patient-facing tools for self-assessment and awareness
- Expansion to include diverse populations and geographic regions
- Collaboration with medical professionals for clinical validation

## Contributing to PCOS Awareness

Beyond the technical implementation, this project serves as a platform for raising awareness about PCOS and its impact on women's lives. We encourage users and contributors to share information about PCOS with their communities and advocate for better healthcare education and access.

Early detection and proper management of PCOS can dramatically improve quality of life and long-term health outcomes for millions of women. Through the combination of technology, education, and advocacy, we can work toward a future where no woman suffers in silence from undiagnosed PCOS.

---

*This project was developed for academic purposes as part of the Programming for Data Science curriculum at CentraleSupélec. The dataset was obtained from Kaggle and is used for educational and research purposes.*