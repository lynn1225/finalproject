# Waterborne disease outbreaks

## Overview:

The two questions I aim to answer in the following analysis include:

1.  How does the number and population-adjusted rates of outbreaks,
    illnesses and deaths (crude and population-adjusted) change between
    1971 and 2023 in each state and nation-wide?

2.  How do outbreaks in healthcare or long-term settings differ from
    outbreaks in residential/community/recreational settings in terms of
    case-fatality rates?

## Crude and population-adjusted rates of outbreaks, illnesses and deaths

Here, we study how the number and population-adjusted rates of
outbreaks, illnesses and deaths (crude and population-adjusted) change
between 1971 and 2023 in each state and nation-wide.

Between 1971 and 2023, a total of 66,713 waterborne disease outbreaks,
2,218,318 illnesses, and 58,785 deaths were recorded across the 50 U.S.
states in the surveillance dataset. Counts were standardized against
decennial U.S. Census resident population estimates to generate annual
crude totals and population-adjusted rates per 1,000,000 residents.

The plots of crude counts and population-adjusted rates of outbreaks,
illnesses, and deaths over time nationally are shown below.

![](Project2_CDCwaterborneoutbreaks_files/figure-html/unnamed-chunk-6-1.png)

A heat-map of population-adjusted rates of outbreaks, illnesses, and
deaths over time for each state are shown below. See Appendix for the
plots of crude counts and population-adjusted rates of outbreaks,
illnesses, and deaths over time per state.

![](Project2_CDCwaterborneoutbreaks_files/figure-html/unnamed-chunk-7-1.png)

![](Project2_CDCwaterborneoutbreaks_files/figure-html/unnamed-chunk-7-2.png)

![](Project2_CDCwaterborneoutbreaks_files/figure-html/unnamed-chunk-7-3.png)

## How does case-fatality rate differ by setting?

To evaluate clinical severity across exposure environments, outbreak
settings were classified into two mutually exclusive categories: (1)
Healthcare / Long-Term Care (hospitals, nursing homes, assisted-living
facilities, clinics, and rehabilitation centers) and (2)
General/Community. For each setting, we calculated the total number of
outbreaks, percentage of outbreaks resulting in at least one fatality
(deaths \> 0), pooled case-fatality ratio (total deaths / total
illnesses), and median outbreak size (with interquartile range).

Across 60,804 outbreaks with documented exposure settings (corresponding
to 2,049,490 illnesses and 2,361 deaths), Community settings represented
62.3% of all reported outbreaks (n = 37,899) and 68.6% of all illnesses
(n = 1,406,119), while Healthcare facilities accounted for 37.7% of all
reported outbreaks (n = 22,905) and 31.4% of all illnesses (n =
643,371). Despite comprising a smaller proportion of outbreaks and
illnesses, Healthcare facilities accounted for 67.6% of all documented
fatalities and 72.8% of all fatal outbreaks. The pooled case-fatality
ratio (CFR) in healthcare facilities is 0.25%, approximately 5 times
higher than the 0.05% pooled CFR observed in Community settings.

Binary logistic regression evaluating the likelihood of fatal outbreak
occurrence (deaths \> 0) confirmed a statistically significant
difference between settings. Healthcare facilities had 4.60 times the
odds (95% CI: 4.10–5.16; p \< 0.001) of resulting in at least one
fatality, compared to community settings. These findings indicates that
healthcare environments experience substantially elevated outbreak
mortality compared to community settings.

    Waiting for profiling to be done...

                              OR 2.5 % 97.5 %
    (Intercept)             0.01  0.01   0.01
    setting_groupHealthcare 4.60  4.10   5.16

    # A tibble: 2 × 8
      setting_group Outbreaks `Total Illnesses` `Median Illnesses` `IQR Illnesses`
      <fct>             <int>             <dbl>              <dbl>           <dbl>
    1 Community         37899           1406119                  9              18
    2 Healthcare        22905            643371                 21              26
    # ℹ 3 more variables: `Total Deaths` <dbl>, `Outbreaks w/ Death` <chr>,
    #   `Pooled CFR (%)` <dbl>

## Appendix

![](Project2_CDCwaterborneoutbreaks_files/figure-html/unnamed-chunk-9-1.png)

![](Project2_CDCwaterborneoutbreaks_files/figure-html/unnamed-chunk-9-2.png)

![](Project2_CDCwaterborneoutbreaks_files/figure-html/unnamed-chunk-10-1.png)

![](Project2_CDCwaterborneoutbreaks_files/figure-html/unnamed-chunk-10-2.png)

![](Project2_CDCwaterborneoutbreaks_files/figure-html/unnamed-chunk-11-1.png)

![](Project2_CDCwaterborneoutbreaks_files/figure-html/unnamed-chunk-11-2.png)
