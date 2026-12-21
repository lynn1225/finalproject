# Analysis of NCHS Natality Data, with a focus on maternal gestational diabetes

## Overview:

The two questions I aim to answer in the following analysis include:

1.  Descriptive Epidemiology: How do the maternal characteristics differ
    between mothers in the US diagnosed with maternal gestational
    diabetes vs not?

2.  Association with adverse neonatal outcomes: Adjusting for age,
    race/ethnicity, socioeconomic factors, parity, pre-gestational BMI
    and infant sex, how is maternal gestational diabetes associated with
    adverse neonatal outcomes, including macrosomnia, preterm delivery
    and NICU admission?

## Descriptive epidemiology

3,619,990 birth certificates for live births in the US in 2025 were
analyzed from the National Center for Health Statistics (NCHS) Natality
database. Birth certificates to individuals who did not have singleton
births or were not US residents were excluded from the analysis.

Of the 3,502,402 individuals with singleton births in the primary
sample, 304,617 (8.7%) had gestational diabetes (GDM). Compared with
individuals without GDM, those with GDM were older on average (mean
\[SD\] age, 31.8 \[5.5\] vs. 29.6 \[5.8\] years). They had a higher
average pre-pregnancy BMI (median \[IQR\] BMI, 30.0 \[25.5–35.5\]
vs. 26.4 \[22.7–31.2\]), with nearly half classified as having obesity
(49.7% vs. 30.0% across Classes I–III).

Racial and ethnic distributions differed markedly by GDM status.
Non-Hispanic Asian (11.9% vs. 5.7%), Hispanic (29.3% vs. 26.9%),
non-Hispanic American Indian/Alaska Native (1.0% vs. 0.6%), and
non-Hispanic Native Hawaiian/Other Pacific Islander (0.4% vs. 0.3%)
individuals made up larger shares of the GDM group, whereas non-Hispanic
White (43.8% vs. 50.1%) and non-Hispanic Black (10.4% vs. 12.7%)
individuals represented smaller shares.

Educational attainment and insurance coverage were broadly similar
across groups. High school completion rates were comparable (35.8% with
GDM vs. 37.7% without GDM), and private insurance was the most common
coverage type in both groups (54.5% vs. 52.6%), followed by Medicaid
(38.8% in both).

Obstetric history and care patterns also reflected a higher baseline
risk profile in the GDM cohort. Individuals with GDM were more likely to
be parous (63.2% vs. 58.7%), to have initiated prenatal care in the
first trimester (77.6% vs. 74.7%), and to report prior adverse or
assisted-reproduction histories—including previous cesarean delivery
(20.0% vs. 15.0%), prior pregnancy terminations (33.7% vs. 27.9%),
previous preterm birth (5.6% vs. 3.9%), and infertility treatment (3.7%
vs. 2.3%).

[TABLE]

Trends in age-specific rates of GDM in individuals based on 5-year
stratified age groups were calculated. Overall rates of GDM rose
steadily with maternal age across 5-year age strata. Prevalence was
lowest among individuals younger than 20 years (2.6%) and increased
progressively across each successive age group: 4.9% at ages 20–24
years, 7.7% at 25–29 years, 9.8% at 30–34 years, 12.4% at 35–39 years,
15.8% at 40–44 years, and 18.1% among those aged 45 years and older.

This positive age gradient was observed within every racial and ethnic
group\*, though baseline prevalence and the steepness of the slope
varied substantially. Across nearly all age strata, non-Hispanic Asian
and non-Hispanic American Indian/Alaska Native individuals exhibited the
highest GDM prevalence, followed by non-Hispanic Native Hawaiian/Other
Pacific Islander and Hispanic individuals, whereas non-Hispanic White
and non-Hispanic Black individuals had the lowest prevalence at nearly
every age.

\*Note: Prevalence among non-Hispanic Native Hawaiian/Other Pacific
Islander individuals appeared to decline in the oldest age group (≥45
years). However, estimates for American Indian/Alaska Native, Native
Hawaiian/Other Pacific Islander, and multiracial individuals were less
precise at the extremes of maternal age due to smaller sample sizes.

![](Project1_NCHS_Natality_files/figure-html/gdm_age-1.png)

![](Project1_NCHS_Natality_files/figure-html/gdm_age_race-1.png)

In multivariable logistic regression adjusting for race and ethnicity,
prepregnancy BMI, educational attainment, and parity, each additional
year of maternal age was associated with 7.3% higher odds of GDM (aOR,
1.073; 95% CI, 1.072–1.074; P \< .001), corresponding to 42% higher odds
per 5-year increase in age (aOR, 1.42; 95% CI, 1.42–1.43). Prepregnancy
BMI was similarly associated with GDM, with each 1-unit (kg/m²) increase
conferring 7.0% higher odds (aOR, 1.070; 95% CI, 1.070–1.071; P \<
.001), or 41% higher odds per 5-kg/m² increase (aOR, 1.41; 95% CI,
1.40–1.41). Compared with individuals with less than a high school
education, odds of GDM decreased monotonically across higher educational
levels: high school graduates (aOR, 0.97; 95% CI, 0.96–0.99; P \< .001),
those with some college (aOR, 0.96; 95% CI, 0.94–0.97; P \< .001), and
college graduates or above (aOR, 0.76; 95% CI, 0.75–0.78; P \< .001).
Parous individuals also had lower adjusted odds of GDM than nulliparous
individuals (aOR, 0.90; 95% CI, 0.89–0.91; P \< .001).

Substantial racial and ethnic disparities persisted after accounting for
age, BMI, education, and parity. Relative to non-Hispanic White
individuals, non-Hispanic Asian individuals had 2.70-fold higher odds of
GDM (aOR, 2.70; 95% CI, 2.66–2.74; P \< .001), followed by non-Hispanic
American Indian/Alaska Native (aOR, 1.71; 95% CI, 1.64–1.78; P \< .001),
non-Hispanic Native Hawaiian/Other Pacific Islander (aOR, 1.21; 95% CI,
1.13–1.29; P \< .001), Hispanic (aOR, 1.19; 95% CI, 1.18–1.21; P \<
.001), and non-Hispanic multiracial individuals (aOR, 1.03; 95% CI,
1.00–1.06; P = .022). Conversely, after adjustment for BMI and
socioeconomic factors, non-Hispanic Black individuals had significantly
lower odds of GDM than non-Hispanic White individuals (aOR, 0.77; 95%
CI, 0.76–0.78; P \< .001).

    # A tibble: 12 × 3
       term                   `aOR (95% CI)`   p_formatted
       <chr>                  <chr>            <chr>
     1 MAGER                  1.07 (1.07–1.07) <0.001
     2 race_ethNH Black       0.77 (0.76–0.78) <0.001
     3 race_ethHispanic       1.19 (1.18–1.21) <0.001
     4 race_ethNH Asian       2.70 (2.66–2.74) <0.001
     5 race_ethNH AIAN        1.71 (1.64–1.78) <0.001
     6 race_ethNH NHOPI       1.21 (1.13–1.29) <0.001
     7 race_ethNH Multiracial 1.03 (1.00–1.06) 0.022
     8 BMI                    1.07 (1.07–1.07) <0.001
     9 educHS                 0.97 (0.96–0.99) <0.001
    10 educSome college       0.95 (0.94–0.97) <0.001
    11 educCollege or above   0.76 (0.75–0.78) <0.001
    12 parityParous           0.90 (0.89–0.91) <0.001     

## How is gestational diabetes related to adverse neonatal outcomes?

### Birthweight and macrosomnia

Mean infant birthweight was modestly higher among deliveries complicated
by GDM (3,284 g \[SD, 564 g\]; n = 304,522) than among deliveries
without GDM (3,276 g \[SD, 556 g\]; n = 3,130,301). Unadjusted
prevalence of macrosomia (\>4,000 g) was 8.3% among pregnancies with GDM
compared with 7.2% among those without GDM.

In multivariable logistic regression adjusting for maternal age, race
and ethnicity, prepregnancy BMI, educational attainment, parity, and
infant sex, GDM was associated with 2.6% higher odds of macrosomia (aOR,
1.026; 95% CI, 1.011–1.041; P \< .001).

    # A tibble: 2 × 5
        gdm       n mean_bw sd_bw pct_macro
      <int>   <int>   <dbl> <dbl>     <dbl>
    1     0 3130301   3276.  556.      7.22
    2     1  304522   3284.  564.      8.29

    # A tibble: 1 × 5
      term    aOR CI_low CI_high  p.value
      <chr> <dbl>  <dbl>   <dbl>    <dbl>
    1 gdm    1.03   1.01    1.04 0.000518

### Pre-term delivery

Deliveries complicated by GDM had a preterm birth (\<37 weeks) rate of
13.2% (40,270 of 304,574 births), compared with 10.2% (319,286 of
3,130,674 births) among deliveries without GDN.

In multivariable logistic regression adjusting for maternal age, race
and ethnicity, prepregnancy BMI, educational attainment, parity, and
infant sex, GDM was associated with 24% higher odds of preterm birth
(\<37 weeks of gestation) (aOR, 1.24; 95% CI, 1.23–1.25; P \< .001).

    # A tibble: 2 × 4
        gdm total_births preterm_cases preterm_pct
      <int>        <int>         <int>       <dbl>
    1     0      3130674        319286        10.2
    2     1       304574         40270        13.2

    # A tibble: 1 × 5
      term    aOR CI_low CI_high   p.value
      <chr> <dbl>  <dbl>   <dbl>     <dbl>
    1 gdm    1.24   1.23    1.25 1.60e-283

### NICU admission

Newborns born to mothers with GDM had a substantially higher unadjusted
rate of neonatal intensive care unit (NICU) admission (12.1%; 36,665 of
304,159 births) than newborns unexposed to GDM (8.5%; 266,592 of
3,128,702 births).

In multivariable logistic regression adjusting for maternal age, race
and ethnicity, prepregnancy BMI, educational attainment, parity, and
infant sex, GDM was associated with 34% higher odds of NICU admission
(aOR, 1.34; 95% CI, 1.32–1.35; P \< .001).

    # A tibble: 2 × 4
        gdm total_births nicu_cases nicu_pct
      <int>        <int>      <int>    <dbl>
    1     0      3128702     266592     8.52
    2     1       304159      36665    12.1 

    # A tibble: 1 × 5
      term    aOR CI_low CI_high p.value
      <chr> <dbl>  <dbl>   <dbl>   <dbl>
    1 gdm    1.34   1.32    1.35       0
