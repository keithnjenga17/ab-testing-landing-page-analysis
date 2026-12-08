A/B Testing: Evaluating a New Website Landing Page
Project overview
This project evaluates whether a redesigned website landing page increases user conversion compared with the existing landing page.

The business question is straightforward:

Should the business replace its existing landing page with the new design, based on its effect on conversion?

The analysis compares users randomly assigned to a control group (old page) and a treatment group (new page). It examines overall conversion performance, checks the quality and balance of the experiment data, and investigates whether results differ across countries.
Business context
A landing page is often the first point at which a potential customer interacts with a website. Its design and content can influence whether a visitor completes a desired action, such as registering, subscribing, requesting information or making a purchase.

A redesign may improve the user experience, but launching it without testing could reduce conversions. A/B testing provides a structured way to compare the existing experience with a proposed alternative before making a business decision.

For this project:
- Control group: Users assigned to the existing (old) landing page.
- Treatment group: Users assigned to the redesigned (new) landing page.
- Primary outcome: Whether a user converted (converted = 1) or did not convert (converted = 0).
- Primary business metric: Conversion rate, calculated as conversions divided by users.
Project objectives
1. Assess and prepare the experiment data for analysis.
2. Check whether users were distributed consistently between the control and treatment groups.
3. Compare conversion rates for the old and new landing pages.
4. Use statistical tests and confidence intervals to assess the evidence of a difference.
5. Estimate the experiment's approximate minimum detectable effect (MDE).
6. Examine conversion patterns over time.
7. Compare landing-page performance across the countries represented in the data.
Data
The notebook uses two CSV files:
File	Purpose	Main fields
ab_data.csv	Experiment-level user records	user_id, timestamp, group, landing_page, converted
countries.csv	Country lookup for users	user_id, country


The country file is joined to the experiment data using user_id.

The notebook's country analysis covers the United States (US), United Kingdom (UK) and Canada (CA).
The notebook does not document the original data publisher or collection process. Add the dataset source and licence here if you have that information.

Tools and libraries
- Python
- Pandas and NumPy for data preparation and calculations
- Matplotlib and Seaborn for visualisation
- SciPy for the chi-square goodness-of-fit test
- Statsmodels for proportion tests and confidence intervals
- Google Colab and Google Drive for the notebook environment
Analysis workflow
1. Data loading and preparation
The notebook loads the experiment and country CSV files, converts timestamp to a datetime field, and checks data types and missing values.

The initial experiment dataset contains 294,478 rows and has no missing values in the five original experiment columns.
2. Data-quality checks
The analysis checks whether the recorded landing page agrees with the experiment group:
- Control users are expected to have old_page.
- Treatment users are expected to have new_page.
It identifies 3,893 mismatched records (1.32% of the initial rows). The notebook excludes these records and then removes one duplicate user_id, leaving 290,584 unique users.

The final group sizes are:
Group	Users
Control	145,274
Treatment	145,310
Total	290,584


Methodological note: Excluding users based on the page they actually received changes the analysis from a strict intention-to-treat comparison. In a randomized experiment, the primary analysis normally keeps users in their originally assigned groups, even if exposure differs. The mismatches should be investigated, and an intention-to-treat analysis should be considered alongside the filtered analysis before treating the result as definitive.

The notebook also identifies one duplicated user ID and retains the first occurrence. The two records shown for that ID have the same group, landing page and conversion outcome.
3. Sample Ratio Mismatch (SRM) check
The notebook applies a chi-square goodness-of-fit test to check whether the retained users are consistent with the expected 50/50 allocation.
- Control: 145,274 users
- Treatment: 145,310 users
- Treatment share: 50.01%
- Chi-square statistic: 0.00446
- P-value: 0.9468
At the 5% significance level, this test does not provide evidence of a sample-ratio mismatch. The observed group sizes are consistent with a 50/50 allocation.

This check assesses allocation balance; it does not prove that every aspect of the experiment or its tracking is error-free.
4. Experiment duration and daily activity
The recorded experiment timestamps run from 2 January 2017 to 24 January 2017, an elapsed duration of approximately 21 days.

The notebook groups users by date and experiment group, then plots daily user counts. It also calculates cumulative conversion rates over the experiment period to show how the running conversion estimates develop as more users are included.
5. Overall conversion-rate comparison
The notebook calculates conversions, user counts and conversion rates for each group.
Metric	Old page (control)	New page (treatment)
Users	145,274	145,310
Conversions	17,489	17,264
Conversion rate	12.039%	11.881%


The observed difference is calculated as:

New-page conversion rate − old-page conversion rate = −0.158 percentage points.

The new page therefore had a slightly lower observed conversion rate in this dataset.
6. Statistical significance and confidence interval
A two-proportion z-test compares the conversion rates:
- Z-statistic: −1.311
- P-value: 0.190
- 95% confidence interval for (new page − old page): −0.394 to +0.078 percentage points
At a 5% significance level, the p-value is greater than 0.05 and the confidence interval includes zero. The analysis therefore does not establish a statistically significant difference between the two pages.

The result does not prove that the pages perform equally. It means the data do not provide sufficient evidence of a difference at the chosen significance level.
7. Minimum Detectable Effect (MDE)
The notebook estimates the approximate minimum detectable effect using:
- The control conversion rate as the baseline.
- The smaller group size as the per-group sample size.
- A two-sided 5% significance level (z_alpha = 1.96).
- 80% statistical power (z_power = 0.84).
The estimated MDE is:
- Absolute MDE: 0.338 percentage points
- Relative MDE: 2.8% of the baseline conversion rate
The observed absolute difference (0.158 percentage points) is smaller than this estimated MDE. This indicates that the experiment was not designed to reliably detect an effect as small as the observed difference under the assumptions of this approximation.

The MDE is an approximate design sensitivity measure, not the improvement achieved by the new page.
8. Binomial simulation of conversion-rate differences
The notebook generates 1,000 simulated conversion outcomes for each group using the observed conversion rates and group sizes. It calculates the simulated differences (new minus old), estimates percentile limits, and counts the share of simulations with a positive difference.

The reported simulation results are:
- Simulated 95% interval: −0.402 to +0.087 percentage points
- Simulations with a positive difference: 10%
This is a parametric binomial simulation based on the observed rates. The 10% figure is the share of simulated differences above zero; it should not be interpreted as a 10% probability that the new page is genuinely better.
9. Country-level analysis
The notebook joins country information to the experiment data and compares the old and new landing pages separately for each country.

A Bonferroni correction is applied across the three country-level tests:

Adjusted significance threshold: 0.05 / 3 = 0.0167.
Country	Users	Old page	New page	Difference (new − old)	P-value	Significant after correction?
US	203,619	12.06%	11.85%	−0.216 pp	0.1323	No
CA	14,499	11.88%	11.19%	−0.688 pp	0.1947	No
UK	72,466	12.00%	12.12%	+0.115 pp	0.6349	No


None of the country-level p-values is below the Bonferroni-adjusted threshold. The analysis therefore does not establish a statistically significant landing-page difference in any of the three countries.

The country confidence intervals shown in the notebook are ordinary 95% intervals, not Bonferroni-adjusted simultaneous intervals. The adjusted p-value threshold is used for the Significant? decision.
Key findings
1. The old landing page recorded a conversion rate of 12.039%, compared with 11.881% for the new page.
2. The new page's observed conversion rate was 0.158 percentage points lower.
3. The overall result was not statistically significant (p = 0.190; 95% CI: −0.394 to +0.078 percentage points).
4. The retained sample was close to the expected 50/50 group allocation, with no evidence of SRM (p = 0.9468).
5. The estimated MDE was 0.338 percentage points, larger than the observed absolute difference.
6. No country showed a statistically significant difference after the Bonferroni correction.
Business recommendation
Do not roll out the new landing page on the strength of this experiment. The analysis does not demonstrate that the redesign improves conversion, and the observed conversion rate was slightly lower.

The business should retain the existing page while it investigates why the redesign did not produce a measurable improvement. If the redesign has a strong strategic or user-experience rationale, the team could refine the design and run a new, properly planned experiment with a pre-defined minimum commercially worthwhile effect and adequate sample size.

Before making a final decision, the team should also review the mismatched assignment records and run an intention-to-treat sensitivity analysis. This will help establish whether excluding those records affected the conclusion.
Important interpretation and methodology notes
- A non-significant result is not proof that the two pages are equivalent.
- Statistical significance and commercial significance are different. A statistically detectable effect may still be too small to justify implementation costs.
- The MDE calculation is an approximation based on equal group sizes and a common baseline rate.
- The binomial simulation is parametric: it generates outcomes from the observed conversion rates rather than resampling individual user records.
- The country-level p-values use a Bonferroni-adjusted threshold. The displayed country confidence intervals are unadjusted 95% intervals.
- The primary analysis should respect original random assignment where possible; exposure mismatches should be investigated rather than automatically discarded.