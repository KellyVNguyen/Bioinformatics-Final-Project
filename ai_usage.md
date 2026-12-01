AI Usage
The project team used ChatGPT to plan the Scanpy workflow, draft and troubleshoot Python code, and organize the draft report. ChatGPT also helped update the repository documentation and draft the Conda environment specification using the notebook's recorded package versions.
Verification
- Workflow and methods: The team checked AI-assisted explanations against lecture materials and Scanpy documentation, including how the dataset is loaded and how its normalized qRT-PCR dCt measurements are handled.
- Code and outputs: The team ran the analysis notebook and inspected its outputs. The saved notebook shows 3,934 cells and 42 genes, zero missing values before and after numeric conversion, and a check for nonfinite measurements before analysis.
- Interpretation: The notebook reports silhouette scores, agreement between Leiden clusters and experimental groups, and a comparison between two pseudotime root choices. These results support exploratory interpretation of the experimental groups and illustrate the sensitivity of inferred ordering to root choice.
- Repository documentation: The notebook path, saved outputs, and reported package versions were cross-checked against the public repository when drafting these files. A fresh Conda environment run remains to be verified.
