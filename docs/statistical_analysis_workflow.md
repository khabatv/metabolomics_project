# Statistical Analysis Workflow for Untargeted Metabolomics Data

This document outlines a recommended workflow for the statistical analysis of the preprocessed untargeted metabolomics data in this repository. The goal is to identify statistically significant features that differentiate the experimental groups ('Null' vs. 'Wounding') and to interpret these findings in a biological context.

### **Input Data**
- **Processed Feature Table:** `data/processed/feature_table_neg_processed_for_stats_filtered.csv`
- **Sample Metadata:** `data/processed/sample_sheet_neg_filtered.csv`

---

### **Step 1: Final Quality Control and Exploratory Data Analysis**

Before formal statistical testing, it's crucial to perform a final quality check and explore the data to ensure the preprocessing was effective.

- **Objective:** Confirm that the data is of high quality and that there are no remaining technical artifacts.
- **Method:** Principal Component Analysis (PCA).
- **Procedure:**
    1. Run PCA on the final, processed feature table.
    2. Visualize the results with a scores plot, coloring the samples by their experimental group ('Null' or 'Wounding').
    3. **Expected Outcome:** The PCA plot should show tight clustering of biological replicates and clear separation between the experimental groups. This confirms that the biological signal is the dominant source of variation in the data.

---

### **Step 2: Univariate Analysis**

This step aims to identify individual features (metabolites) that show a statistically significant difference in abundance between the two groups.

- **Objective:** Generate a list of significant features and quantify the magnitude of their change.
- **Methods:**
    - **Statistical Test:** For each feature, perform a Student's t-test (if data is normally distributed) or a Wilcoxon rank-sum test (if non-parametric).
    - **Multiple Testing Correction:** Adjust the p-values from the tests using the Benjamini-Hochberg method to control the False Discovery Rate (FDR).
- **Procedure:**
    1. For each feature, compare the 'Null' and 'Wounding' groups.
    2. Calculate the p-value, adjusted p-value (q-value), and the log2 fold change.
    3. **Visualization:** Create a **volcano plot** with the log2 fold change on the x-axis and the -log10(adjusted p-value) on the y-axis. This will provide a clear visual of features that are both statistically significant and have a large change in abundance.
    4. **Output:** A list of features with an adjusted p-value < 0.05.

---

### **Step 3: Supervised Multivariate Analysis**

While univariate analysis looks at one feature at a time, multivariate analysis builds a model to distinguish the groups using all features simultaneously.

- **Objective:** Create a predictive model that separates the experimental groups and identify the features most important for this separation.
- **Method:** Partial Least Squares Discriminant Analysis (PLS-DA).
- **Procedure:**
    1. Build a PLS-DA model with the experimental group as the response variable.
    2. **Crucially, validate the model** to ensure it is not overfitting. This should be done using:
        - **Permutation Testing:** Randomly shuffle the group labels and rebuild the model many times (e.g., 1000 times) to see if the original model's performance is statistically significant.
        - **Cross-Validation:** Use k-fold cross-validation to assess the model's predictive ability (Q2 score).
    3. **Feature Importance:** Extract the **Variable Importance in Projection (VIP)** scores from the validated PLS-DA model. Features with a VIP score > 1.0 are generally considered important for the model.
    4. **Output:** A list of features with high VIP scores from a validated PLS-DA model.

---

### **Step 4: Biological Interpretation**

The final step is to translate the lists of significant features into biological meaning.

- **Objective:** To understand the biological processes that are altered between the 'Null' and 'Wounding' groups.
- **Procedure:**
    1. **Feature Annotation:**
        - Combine the lists of significant features from both the univariate (adjusted p-value < 0.05) and multivariate (VIP > 1.0) analyses. The strongest candidates are those that appear in both lists.
        - Using the `feature_definitions.csv` file, match the significant feature IDs to their corresponding m/z and retention times.
        - Use online databases (e.g., METLIN, HMDB, KEGG) to putatively annotate these features as specific metabolites.
    2. **Pathway Analysis:**
        - Take the list of annotated metabolites and use a tool like MetaboAnalyst or Mummichog to identify metabolic pathways that are enriched with these significant metabolites.
        - This will reveal which biological systems (e.g., amino acid metabolism, lipid synthesis) are most affected by the experimental conditions.
    3. **Final Report:** Summarize the findings, including the validated statistical models, the list of key differentiating metabolites, and the affected biological pathways.
