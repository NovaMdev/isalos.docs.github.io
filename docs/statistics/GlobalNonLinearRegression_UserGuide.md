## Global Non-Linear Regression
Global Non-Linear Regression refers to a modelling technique used to fit a single nonlinear mathematical model across several datasets or experimental conditions at the same time. It estimates selected parameters jointly across datasets, rather than fitting separate local models to individual subsets of data. The method estimates a common set of model parameters that best describes the overall relationship between the independent and dependent variables (observed data). By considering all available observations simultaneously, Global Regression aims to capture the underlying global behaviour of the system. Unlike local regression, which fits separate models to each dataset, Global Regression fits multiple datasets simultaneously, sharing certain parameters across all of them (*global parameters*) while keeping others specific to each dataset (*local parameters*). 

The method uses nonlinear optimisation to determine the parameter values that minimise the difference between the observed values and the model predictions. It is useful for analysing complex nonlinear relationships, identifying overall trends, estimating model parameters, and generating predictions. The resulting model provides a unified mathematical representation of the dataset, or datasets, and can be used to understand the overall behaviour of the system. 

For observation $i$ in dataset $k$, the model is

$$
y_{ki} = f(x_{ki}; \boldsymbol{\theta}_k) + \varepsilon_{ki},
\qquad
\boldsymbol{\theta}_k = (\mathbf{s}, \boldsymbol{\ell}_k),
$$
where $x_{ki}$ and $y_{ki}$ are the observed independent and dependent variable values respectively, $f$ is the selected model, $\mathbf{s}$ contains parameters shared across datasets, $\boldsymbol{\ell}_k$ contains parameters specific to dataset $k$, and $\varepsilon_{ki}$ is the difference between the observed value and the model prediction.

A shared parameter has one fitted value used for every dataset. A dataset specific parameter has a separate fitted value for each dataset. For example, when fitting dose-response curves, you might share the Hill slope across experiments while allowing each experiment to have its own maximum response. The appropriate sharing scheme depends on the scientific question and experimental design.

If there are $S$ shared parameters, $L$ dataset specific parameters per dataset, and $K$ datasets, the total number of fitted parameters is
$$
P = S + K\cdot L.
$$

Sharing more parameters constrains the fitted curves to have more in common and reduces the number of values estimated. Sharing fewer parameters gives each dataset more flexibility but requires estimating more values. If no parameters are shared, the fit reduces to separate fits for each dataset ($K$ independent fits). If all parameters are shared, every dataset uses the same parameter values.

The complete set of fitted parameters is the global parameter vector:
$$\mathbf{p} = \big(\underbrace{s_1,\dots,s_S}_{\text{shared}},\ \underbrace{\ell_{1,1},\dots,\ell_{1,L}}_{\text{dataset 1}},\ \dots,\ \underbrace{\ell_{K,1},\dots,\ell_{K,L}}_{\text{dataset }K}\big)^{\!\top},$$
where $S$ is the number of shared parameters and $L$ the number of local parameters per dataset. 

The fitting procedure selects parameter values that make the model predictions as close as possible to the observed data. For least squares fitting, this means minimizing the sum of squared residuals across all datasets simultaneously:
$$
S(\mathbf{p}) =
\sum_{k=1}^{K}\sum_{i=1}^{n_k}
\left[
y_{ki} - f(x_{ki}; \boldsymbol{\theta}_k)
\right]^2,
$$
where $n_k$ is the number of observations in dataset $k$. Each dataset contributes its residuals to this single objective function.

Because the model is nonlinear in its parameters, the best fit is found iteratively. Isalos uses the Levenberg–Marquardt (LM) algorithm for this nonlinear least squares problem. At each iteration, LM uses the Jacobian (the sensitivities of the model predictions to changes in the parameters) to estimate how parameter updates would affect the residuals. In the global fit, the Jacobian accounts for the parameter mapping: observations from each dataset depend on that dataset’s local parameters and on any parameters shared across datasets.

LM adjusts a damping term to control each proposed update. Near a well-behaved minimum, its steps behave more like the fast Gauss–Newton method. When a step is unsuitable or the problem is poorly conditioned, increased damping produces more cautious updates. The algorithm repeats this process until its stopping criteria are met or the fit fails to converge. Starting values are generated for the model and datasets; for shared parameters, the first finite dataset specific starting value is used.

LM is an iterative optimization method, so it does not guarantee that the best possible solution will be found. The result can depend on the starting values, the data, and how parameters are shared. After fitting, review the curves, parameter estimates, confidence intervals, and goodness-of-fit results to judge whether the model and sharing choices are appropriate for your experiment.

Use global non-linear regression when your datasets are expected to follow the same model form and you want to estimate some parameters jointly. Choose the shared parameters based on your experimental settings; sharing a parameter implies that it has the same value across the datasets. For the full list of available models, refer to the documentation in the list of **Available Models** for the definition, allowed range/options, and recommended settings for each model.

To fit your data, open the `Global Non Linear Regression` function by browsing in the top ribbon:

> `Statistics` $\rightarrow$ `Curve Fitting` $\rightarrow$ `Global Non Linear Regression`

### Case 1: One dependent variable
#### Input
{: .no_toc }
Numerical values should be specified in the input datasheet. The design Global Non Linear Regression with One dependent variable - Case 1 requires at least two columns in the input sheet for wide format data: one column representing the independent variable, and another column for the numerical response variable (dependent variable). The independent-variable column must not contain empty cells. Missing values are allowed only in the dependent-variable columns; rows with missing Y values are excluded from the fit for that specific dependent variable. Each row corresponds to a single observation.

#### Configuration
{: .no_toc }

| Group | Option | Description |
|---|---|---|
|  | **Input Data Format** | Select the format of input data. |
|  | **Category** | Select the model family that best matches your analysis. |
|  | **Model** | Select the specific equation to fit within the chosen category. |
|  | **Parameter Sharing** | Check the parameters to be shared across datasets. The unchecked parameters get one value per dataset. |
|  | **Independent Variable** | Select the column that corresponds to values of the independent variable. |
|  | **Extra Parameters** | Enter values for any additional model-specific parameters required for the selected equation. Refer to the documentation for the chosen model (in the list of available models) for the definition, allowed range/options, and recommended settings for each extra parameter. |
| Wide Format Data | **Create Datasets Dependent Variable** | To create the groups or datasets, select from the `Excluded Columns` the ones that represent each dataset of the dependent variable, enter the `Group name` in the corresponding field, and add it to the `Included Columns`. |
| Wide Format Data | **Group name** | Enter the name of the selected groups or datasets. Response columns with the same group name are treated as replicates. |
| Wide Format Data | **⇉/⟶ & ⟵/⇇** | Use these buttons to `Add all/Add` and `Remove/Remove all` the selected groups or datasets. |
| Long Format Data | **Dependent Variable** | Select the column that corresponds to values of the dependent variable. |
|  | **Dataset/group** | Select the column that corresponds to values indicating the dataset. |
|  | **Confidence Level (%)** | Specify the confidence level of the analysis. Values should range from 0 to 100 and correspond to percentages. |
|  | **Confidence Interval Type** | Choose how confidence intervals are computed: `Symmetrical (Approximate)` and `Asymmetrical(Likelihood)`. |
|  | **Logarithmize Independent Variable Data** | Use this option to logarithmize (base 10) the data in the specified independent variable column. |

#### Output
{: .no_toc }
The output spreadsheet contains two tables:
1. Parameter Estimates: Reports the fitted value for each estimated parameter along with the lower and upper confidence limits at the selected confidence level. For parameters expressed on a log scale (e.g., LogEC50), the output also includes the corresponding back-transformed values (e.g., EC50) and their confidence limits.
1. Goodness of Fit: Summarizes overall fit statistics for the global model, including the number of data points used, degrees of freedom, residual sum of squares (SS), and the standard error of the regression.

In addition, a pop-up window displays a plot of the fitted curve/curves overlaid with the experimental data points.

#### Example
{: .no_toc }

##### Input
{: .no_toc }
In the input datasheet, the requirement is to specify at least two numerical columns for the wide format data and insert the appropriate data, as shown below. In this example, we have five columns, where one is the independent variable and the rest represent the response variables with two replicates for each of the two datasets. 
<div style="text-align: center;">
<img src="images/Global Regression/case_1_input.png" alt="GlobalRegressionCase1Example-input" width="600" class="img-responsive">
</div>

##### Configuration
{: .no_toc }
1. Select `Statistics` → `Curve Fitting` → `Global Non Linear Regression`.
1. Select the wide `Input Data Format` [1] for the input data.
1. Specify the `Category` [2] of the model you wish to use.
1. Select the specific `Model` [3] to fit. 
1. Select the parameters that will be shared across the datasets at the `Parameter Sharing` [4] checkbox. 
1. Select the column that corresponds to the `Independent Variable`[5]. 
1. Specify the value of any extra parameters for the specified model [6].
1. Create the datasets that correspond to the `Dependent Variable`[7]. 
1. Specify the `Confidence Level (%)`[8] for tests.
1. Select the `Confidence Interval Type` [9].
1. Select/enable if you wish to `Logarithmize Independent Variable Data` before fitting [10].
1. Click on the `Execute` button [11] to perform the Global Non Linear Regression method.
<div style="text-align: center;">
<img src="images/Global Regression/case_1_config.svg" alt="GlobalRegressionCase1Example-config" width="500" class="img-responsive">
</div>

##### Output
{: .no_toc }
The parameter estimates and goodness of fit tables are shown in the output spreadsheet and the line chart showcasing the fitted curves and the experimental points is shown in a separate window.
<div style="display:flex; justify-content:center; gap:16px; flex-wrap:wrap;">
  <img src="images/Global Regression/case_1_output.png" alt="GlobalRegressionCase1Example-output" width="500" class="img-responsive">
  <img src="images/Global Regression/case_1_output_plot.png" alt="GlobalRegressionCase1Example-output-plot" width="500" class="img-responsive">
</div>

##### Configuration - Create Datasets
{: .no_toc }
1. Select from the `Excluded Columns` the ones that correspond to the first dataset [1]. 
1. Write the group name of the first dataset in the `Group name` [2] field. Response columns with the same group name are treated as replicates. In this example, there are two replicates for each dataset.
1. Press add button `⟶` [3].
1. The selected columns should appear in the `Included Columns` [4]. 
1. Select the columns that correspond to the second dataset and repeat steps 1-4 [5].
<div style="text-align: center;">
<img src="images/Global Regression/case_1_config_data1.svg" alt="GlobalRegressionCase1Example-config1" width="400" class="img-responsive">
<img src="images/Global Regression/case_1_config_data2.svg" alt="GlobalRegressionCase1Example-config2" width="400" class="img-responsive">
<img src="images/Global Regression/case_1_config_data3.svg" alt="GlobalRegressionCase1Example-config3" width="400" class="img-responsive">
</div>

##### Configuration - Long Format Data
{: .no_toc }
The same workflow can work for long format data, providing the same results. In the input datasheet, the requirement is to specify at least three numerical columns for the long format data (one indicating the dataset, one for the independent variable, and one for the dependent variable), and insert the appropriate data, as shown below. Optionally, a fourth column can exist indicating the replicate experiment for a specific dataset, otherwise the model treats the response values of the same dataset measured in the same $x$ as replicates.
<div style="text-align: center;">
<img src="images/Global Regression/case_1_input_long.png" alt="GlobalRegressionCase1Example-input-long" width="300" class="img-responsive">
</div>

In the configuration window:
1. Select `Statistics` → `Curve Fitting` → `Global Non Linear Regression`.
1. Select the long `Input Data Format` [1].
1. Specify the `Category` [2] of the model you wish to use.
1. Select the specific `Model` [3] to fit. 
1. Select the parameters that will be shared across the datasets at the `Parameter Sharing` [4] checkbox. 
1. Select the column that corresponds to the `Independent Variable`[5]. 
1. Specify the value of any extra parameters for the specified model [6].
1. Select the column that corresponds to the `Dependent Variable`[7]. 
1. Select the column that corresponds to the `Dataset/group`[8]. 
1. Specify the `Confidence Level (%)`[9] for tests.
1. Select the `Confidence Interval Type` [10].
1. Select/enable if you wish to `Logarithmize Independent Variable Data` before fitting [11].
1. Click on the `Execute` button [12] to perform the Global Non Linear Regression method.
<div style="text-align: center;">
<img src="images/Global Regression/case_1_config_long.svg" alt="GlobalRegressionCase1Example-input-long" width="500" class="img-responsive">
</div>

### Case 2: Two dependent variables
#### Input
{: .no_toc }
Numerical values should be specified in the input datasheet. The design Global Non Linear Regression with Two dependent variables - Case 2 requires at least three columns in the input sheet for wide format data: one column representing the independent variable, and two columns for the numerical response variables (dependent variables). The independent-variable column must not contain empty cells. Missing values are allowed only in the dependent-variable columns; rows with missing Y values are excluded from the fit for that specific dependent variable. Each row corresponds to a single observation.

#### Configuration
{: .no_toc }

| Group | Option | Description |
|---|---|---|
|  | **Input Data Format** | Select the format of input data. |
|  | **Category** | Select the model family that best matches your analysis. |
|  | **Model** | Select the specific equation to fit within the chosen category. |
|  | **Parameter Sharing** | Check the parameters to be shared across datasets. The unchecked parameters get one value per dataset. |
|  | **Independent Variable** | Select the column that corresponds to values of the independent variable. |
| Wide Format Data | **Create Datasets Dependent Variable 1** | To create the groups or datasets, select from the `Excluded Columns` the ones that represent each dataset of the dependent variable 1, enter the `Group name` in the corresponding field, and add it to the `Included Columns`. |
| Wide Format Data | **Create Datasets Dependent Variable 2** | To create the groups or datasets, select from the `Excluded Columns` the ones that represent each dataset of the dependent variable 2, enter the `Group name` in the corresponding field and add it to the `Included Columns`. |
| Wide Format Data | **Group name** | Enter the name of the selected groups or datasets. Response columns with the same group name are treated as replicates. |
| Wide Format Data | **⇉/⟶ & ⟵/⇇** | Use these buttons to `Add all/Add` and `Remove/Remove all` the selected groups or datasets. |
| Long Format Data | **Dependent Variable 1** | Select the column that corresponds to values of the dependent variable 1. |
|  | **Dependent Variable 2** | Select the column that corresponds to values of the dependent variable 2. |
|  | **Dataset/group** | Select the column that corresponds to values indicating the dataset. |
|  | **Confidence Level (%)** | Specify the confidence level of the analysis. Values should range from 0 to 100 and correspond to percentages. |
|  | **Confidence Interval Type** | Choose how confidence intervals are computed: `Symmetrical (Approximate)` and `Asymmetrical(Likelihood)`. |
|  | **Logarithmize Independent Variable Data** | Use this option to logarithmize (base 10) the data in the specified independent variable column. |

#### Output
{: .no_toc }
The output spreadsheet contains two tables:
1. Parameter Estimates: Reports the fitted value for each estimated parameter along with the lower and upper confidence limits at the selected confidence level. For parameters expressed on a log scale (e.g., LogEC50), the output also includes the corresponding back-transformed values (e.g., EC50) and their confidence limits.
1. Goodness of Fit: Summarizes overall fit statistics for the global model, including the number of data points used, degrees of freedom, residual sum of squares (SS), and the standard error of the regression.

In addition, a pop-up window displays a plot of the fitted curve overlaid with the experimental data points for each dependent variable.

#### Example
{: .no_toc }

##### Input
{: .no_toc }
In the input datasheet, the requirement is to specify at least three numerical columns for the wide format data  and insert the appropriate data, as shown below. In this example, we have seven columns, where one is the independent variable and the rest represent the response variables for three datasets.
<div style="text-align: center;">
<img src="images/Global Regression/case_2_input.png" alt="GlobalRegressionCase2Example-input" width="700" class="img-responsive">
</div>

##### Configuration
{: .no_toc }
1. Select `Statistics` → `Curve Fitting` → `Global Non Linear Regression`.
1. Select the wide `Input Data Format` [1] for the input data.
1. Specify the `Category` [2] of the model you wish to use.
1. Select the specific `Model` [3] to fit. 
1. Select the parameters that will be shared across the datasets at the `Parameter Sharing` [4] checkbox. 
1. Select the column that corresponds to the `Independent Variable` [5]. 
1. Create the datasets that correspond to the `Dependent Variable 1` [6]. 
1. Create the datasets that correspond to the `Dependent Variable 2` [7]. 
1. Specify the `Confidence Level (%)`[8] for tests.
1. Select the `Confidence Interval Type` [9].
1. Select/enable if you wish to `Logarithmize Independent Variable Data` [10] before fitting.
1. Click on the `Execute` button [11] to perform the Global Non Linear Regression method.
<div style="text-align: center;">
<img src="images/Global Regression/case_2_config.svg" alt="GlobalRegressionCase2Example-config" width="500" class="img-responsive">
</div>

##### Output
{: .no_toc }
The parameter estimates and goodness of fit tables are shown in the output spreadsheet and the line chart showcasing the fitted curves and the experimental points for each dependent variable is shown in a separate window.
<div style="display:flex; justify-content:center; gap:16px; flex-wrap:wrap;">
  <img src="images/Global Regression/case_2_output.png" alt="GlobalRegressionCase2Example-output" width="500" class="img-responsive">
  <img src="images/Global Regression/case_2_output_plot.png" alt="GlobalRegressionCase2Example-output-plot" width="500" class="img-responsive">
</div>

##### Configuration - Create Datasets
{: .no_toc }
For Dependent Variable 1: Total
1. Select from the `Excluded Columns` the ones that correspond to the first dataset [1]. 
1. Write the group name of the first dataset in the `Group name` [2] field. Response columns with the same group name are treated as replicates. In this example, there are no replicates for the datasets, so for every dataset there is one column for each dependent variable.
1. Press add button `⟶` [3].
1. The selected columns should appear in the `Included Columns` [4]. 
1. Select the columns that correspond to the second and third dataset, and repeat steps 1-4 [5].
<div style="text-align: center;">
<img src="images/Global Regression/case_2_config_data1.svg" alt="GlobalRegressionCase2Example-config1" width="400" class="img-responsive">
<img src="images/Global Regression/case_2_config_data2.svg" alt="GlobalRegressionCase2Example-config2" width="400" class="img-responsive">
<img src="images/Global Regression/case_2_config_data3.svg" alt="GlobalRegressionCase2Example-config3" width="400" class="img-responsive">
</div>

For Dependent Variable 2: Non Specific
1. Select from the `Excluded Columns` the ones that correspond to the first dataset [1]. 
1. Write the group name of the first dataset in the `Group name` [2] field. The dataset's name should be the same that was used in the Dependent Variable 1. Response columns with the same group name are treated as replicates. In this example, there are no replicates for the datasets, so for every dataset there is one column for each dependent variable.
1. Press add button `⟶` [3].
1. The selected columns should appear in the `Included Columns` [4]. 
1. Select the columns that correspond to the second and third dataset, and repeat steps 1-4 [5].
<div style="text-align: center;">
<img src="images/Global Regression/case_2_config_data4.svg" alt="GlobalRegressionCase2Example-config1" width="400" class="img-responsive">
<img src="images/Global Regression/case_2_config_data5.svg" alt="GlobalRegressionCase2Example-config2" width="400" class="img-responsive">
<img src="images/Global Regression/case_2_config_data6.svg" alt="GlobalRegressionCase2Example-config3" width="400" class="img-responsive">
</div>

##### Configuration - Long Format Data
{: .no_toc }
The same workflow can work for long format data, providing the same results. In the input datasheet, the requirement is to specify at least four numerical columns for the long format data (one indicating the dataset, one for the independent variable, and one for each of the dependent variables), and insert the appropriate data, as shown below. Optionally, a fifth column can exist indicating the replicate experiment for a specific dataset, otherwise the model treats the response values of the same dataset measured in the same $x$ as replicates.
<div style="text-align: center;">
<img src="images/Global Regression/case_2_input_long.png" alt="GlobalRegressionCase2Example-input-long" width="400" class="img-responsive">
</div>

In the configuration window:
1. Select `Statistics` → `Curve Fitting` → `Global Non Linear Regression`.
1. Select the long `Input Data Format` [1].
1. Specify the `Category` [2] of the model you wish to use.
1. Select the specific `Model` [3] to fit. 
1. Select the parameters that will be shared across the datasets at the `Parameter Sharing` [4] checkbox. 
1. Select the column that corresponds to the `Independent Variable` [5]. 
1. Select the column that corresponds to the Dependent Variable 1 - `Non Specific` [6]. 
1. Select the column that corresponds to the Dependent Variable 2 - `Total` [7].
1. Select the column that corresponds to the `Dataset/group`[8]. 
1. Specify the `Confidence Level (%)` [9] for tests.
1. Select the `Confidence Interval Type` [10].
1. Select/enable if you wish to `Logarithmize Independent Variable Data` [11] before fitting.
1. Click on the `Execute` button [12] to perform the Global Non Linear Regression method.
<div style="text-align: center;">
<img src="images/Global Regression/case_2_config_long.svg" alt="GlobalRegressionCase2Example-input-long" width="500" class="img-responsive">
</div>

### Case 3: Multi-dependent variable models
#### Input
{: .no_toc }
Numerical values should be specified in the input datasheet. The design Global Non Linear Regression with Multi-dependent variables - Case 3 requires at least three columns in the input sheet for wide format data: one column representing the independent variable, and at least two columns for the numerical response variables (dependent variables). The independent-variable column must not contain empty cells. Missing values are allowed only in the dependent-variable columns; rows with missing Y values are excluded from the fit for that specific dependent variable. Each row corresponds to a single observation.

#### Configuration
{: .no_toc }

| Group | Option | Description |
|---|---|---|
|  | **Input Data Format** | Select the format of input data. |
|  | **Category** | Select the model family that best matches your analysis. |
|  | **Model** | Select the specific equation to fit within the chosen category. |
|  | **Parameter Sharing** | Check the parameters to be shared across datasets. The unchecked parameters get one value per dataset. |
|  | **Independent Variable** | Select the column that corresponds to values of the independent variable. |
|  | **Extra Parameters** | Enter values for any additional model-specific parameters required for the selected equation. Refer to the documentation for the chosen model (in the list of available models) for the definition, allowed range/options, and recommended settings for each extra parameter. |
| Wide Format Data | **Create Datasets Dependent Variable** | To create the groups or datasets, select from the `Excluded Columns` the ones that represent each dataset of the dependent variable, enter the `Group name` and `Concentration (nM)` in the corresponding fields, and add it to the `Included Columns`. |
| Wide Format Data | **Group name** | Enter the name of the selected groups or datasets. Response columns with the same group name are treated as replicates. |
| Wide Format Data | **Concentration (nM)** | Enter the value of the corresponding ligand concentration for the selected groups or datasets. |
| Wide Format Data | **⇉/⟶ & ⟵/⇇** | Use these buttons to `Add all/Add` and `Remove/Remove all` the selected groups or datasets. |
| Long Format Data | **Dependent Variable** | Select the column that corresponds to values of the dependent variable. |
|  | **Dataset/group** | Select the column that corresponds to values indicating the dataset. |
|  | **Confidence Level (%)** | Specify the confidence level of the analysis. Values should range from 0 to 100 and correspond to percentages. |
|  | **Confidence Interval Type** | Choose how confidence intervals are computed: `Symmetrical (Approximate)` and `Asymmetrical(Likelihood)`. |
|  | **Logarithmize Independent Variable Data** | Use this option to logarithmize (base 10) the data in the specified independent variable column. |

#### Output
{: .no_toc }
The output spreadsheet contains two tables:
1. Parameter Estimates: Reports the fitted value for each estimated parameter along with the lower and upper confidence limits at the selected confidence level. For parameters expressed on a log scale (e.g., LogEC50), the output also includes the corresponding back-transformed values (e.g., EC50) and their confidence limits.
1. Goodness of Fit: Summarizes overall fit statistics for the global model, including the number of data points used, degrees of freedom, residual sum of squares (SS), and the standard error of the regression.

In addition, a pop-up window displays a plot of the fitted curve/curves overlaid with the experimental data points.

#### Example
{: .no_toc }

##### Input
{: .no_toc }
In the input datasheet, the requirement is to specify at least three numerical columns for the wide format data and insert the appropriate data, as shown below. In this example, we have seven columns, where one is the independent variable and the rest represent the response variables with two replicates for each of the three datasets.
<div style="text-align: center;">
<img src="images/Global Regression/case_3_input.png" alt="GlobalRegressionCase3Example-input" width="600" class="img-responsive">
</div>
 
##### Configuration
{: .no_toc }
1. Select `Statistics` → `Curve Fitting` → `Global Non Linear Regression`.
1. Select the wide `Input Data Format` [1] for the input data.
1. Specify the `Category` [2] of the model you wish to use.
1. Select the specific `Model` [3] to fit. 
1. Select the parameters that will be shared across the datasets at the `Parameter Sharing` [4] checkbox. 
1. Select the column that corresponds to the `Independent Variable`[5]. 
1. Create the datasets that correspond to the `Dependent Variable`[6] and specify the `Group name` and `Concentration (nM)` [7] of the ligand for each dataset. 
1. Specify the `Confidence Level (%)` [8] for tests.
1. Select the `Confidence Interval Type` [9].
1. Select/enable if you wish to `Logarithmize Independent Variable Data` before fitting [10].
1. Click on the `Execute` button [11] to perform the Global Non Linear Regression method.
<div style="text-align: center;">
<img src="images/Global Regression/case_3_config.svg" alt="GlobalRegressionCase3Example-config" width="500" class="img-responsive">
</div>

##### Output
{: .no_toc }
The parameter estimates and goodness of fit tables are shown in the output spreadsheet and the line chart showcasing the fitted curve and the experimental points for each dependent variable is shown in a separate window.
<div style="display:flex; justify-content:center; gap:16px; flex-wrap:wrap;">
  <img src="images/Global Regression/case_3_output.png" alt="GlobalRegressionCase3Example-output" width="500" class="img-responsive">

  <img src="images/Global Regression/case_3_output_plot.png" alt="GlobalRegressionCase3Example-output-plot" width="800" class="img-responsive">
</div>

##### Configuration - Create Datasets
{: .no_toc }
1. Select from the `Excluded Columns` the ones that correspond to the first dataset [1]. 
1. Write the group name of the first dataset in the `Group name` field [2]. Response columns with the same group name are treated as replicates. In this example, there are two replicates for each dataset.
1. Enter the corresponding ligand concentration for that dataset in the `Concentration (nM)` field [3].
1. Press add button `⟶` [4].
1. The selected columns should appear in the `Included Columns` [5]. 
1. Select the columns that correspond to the second and third dataset, and repeat steps 1-5 [6].
<div style="text-align: center;">
<img src="images/Global Regression/case_3_config_data1.svg" alt="GlobalRegressionCase3Example-config1" width="400" class="img-responsive">
<img src="images/Global Regression/case_3_config_data2.svg" alt="GlobalRegressionCase3Example-config2" width="400" class="img-responsive">
<img src="images/Global Regression/case_3_config_data3.svg" alt="GlobalRegressionCase3Example-config3" width="400" class="img-responsive">
</div>

##### Configuration - Long Format Data
{: .no_toc }
The same workflow can work for long format data, providing the same results. In the input datasheet, the requirement is to specify at least four numerical columns for the long format data (one indicating the dataset, one with the ligand concentrations, one for the independent variable, and one for the dependent variable), and insert the appropriate data, as shown below. Optionally, a fifth column can exist indicating the replicate experiment for a specific dataset, otherwise the model treats the response values of the same dataset measured in the same $x$ as replicates.
<div style="text-align: center;">
<img src="images/Global Regression/case_3_input_long.png" alt="GlobalRegressionCase3Example-input-long" width="300" class="img-responsive">
</div>

In the configuration window:
1. Select `Statistics` → `Curve Fitting` → `Global Non Linear Regression`.
1. Select the long `Input Data Format` [1].
1. Specify the `Category` [2] of the model you wish to use.
1. Select the specific `Model` [3] to fit. 
1. Select the parameters that will be shared across the datasets at the `Parameter Sharing` [4] checkbox. 
1. Select the column that corresponds to the `Independent Variable` [5]. 
1. Select the column that corresponds to the `Dependent Variable` [6]. 
1. Select the column that corresponds to the `Dataset/group` [7]. 
1. Select the column that corresponds to the `Antagonist concentration (nM)` [8] of the ligand for each dataset. 
1. Specify the `Confidence Level (%)` [9] for tests.
1. Select the `Confidence Interval Type` [10].
1. Select/enable if you wish to `Logarithmize Independent Variable Data` [11] before fitting.
1. Click on the `Execute` button [12] to perform the Global Non Linear Regression method.
<div style="text-align: center;">
<img src="images/Global Regression/case_3_config_long.svg" alt="GlobalRegressionCase3Example-input-long" width="500" class="img-responsive">
</div>