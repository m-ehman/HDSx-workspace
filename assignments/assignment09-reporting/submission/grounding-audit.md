# Grounding Audit

| Claim in report | Evidence type | Evidence location | Verified | Decision |
|---|---|---|---|---|
| "Average BMI was higher in 2021-2023 than in 1999-2000 in all three income groups." (Results) | Code output | Table 2, first and last rows (`tbl-bmi` chunk); Figure 1 | Yes. Low 28.8 to 30.4, Middle 29.0 to 30.3, High 27.9 to 29.2. | Keep, with descriptive wording: compares two waves, not a trend |
| "The high-income group had the lowest average BMI in every wave." (Results) | Code output | Table 2, all 11 rows | Yes. High is the lowest value in every row. | Keep |
| "Middle-income adults had average BMIs close to those of low-income adults, no more than 0.5 apart in any wave" (Results) | Code output | Table 2, Low and Middle columns | Yes. The largest gap is 0.5, in 2011-2012 (29.4 and 28.9). | Rewritten: "close" now has a number |
| "The analysis excludes 6,286 adults who were missing BMI, income group or both, leaving 50,851." (Methods) | Code output | Table 1 (`tbl-missing` chunk) | Yes. 57,137 adults minus 50,851 included is 6,286. | Keep |
| "The data come from the US National Health and Nutrition Examination Survey" and "NHANES is run by the US Centers for Disease Control and Prevention." (Data Source) | Citation | `cdc-nhanes` in `references.bib`; References list | Yes. The citation renders, and the cited NHANES page names CDC/NCHS as its content source. | Keep |
| "It draws a separate sample of people each year and releases the data in two-year survey waves." (Data Source) | Citation | `cdc-nhanes-design` in `references.bib`; References list | Yes, after revision. The cited sample design page says "each annual sample is nationally representative" and that data are released in two-year cycles. | Rewritten, with a new citation |
| "They describe the people in this dataset, not all US adults" and "It does not show that income causes differences in BMI" (Limitations) | Limitation | Limitations: "Unweighted" and "Not causal"; last paragraph of Methods | Yes. The code uses no survey weights, and the text makes no causal claims. | Keep |

## Notes

- **Separate sample each year:** the first draft said NHANES "surveys a new sample of people in each survey wave" and cited only the NHANES home page, which does not describe sampling. I reworded the claim to match the CDC sample design page and added that page to `references.bib`. The same page supports the "Unweighted" limitation, so I cited it there too.
- **"Close to":** I added a number (no more than 0.5 apart) so readers can check the claim against Table 2.
- **Change across waves:** the text compares the first and latest waves rather than describing a trend, as in my M1 feedback and A8 slides. It also says BMI did not rise in every wave.
- **Dips:** the text names only dips visible in Table 2. Middle income also dipped slightly in 2007-2008, but both waves round to 29.1, so I left it out.
- **Income label:** the dataset labels the top group "High Income (>3.5)". The `PIR` column shows that the group includes 50 adults at exactly 3.5, so the report says "3.5 or more".
- **"Public-use":** the cited NHANES page does not use this term. It comes from the course data notes (`examples/nhanes-equity/README.md`), which also say the files support descriptive classroom learning only.
- **Template wording:** the template's summary ("mean BMI differs across income groups") was replaced with specific claims that each point to a table.
- **Age range:** a final review found that NHANES records everyone aged 80 or older as 80 from 2007-2008 on, so "aged 20 to 80" was not accurate for later waves. I clarified this in Methods and cited the CDC documentation.

## AI-Use Check

AI helped draft the report text, so I checked it for the five problems listed in the Week 10 citations and grounding page:

- **Invented sources:** none. All three references open and match their entries in `references.bib`.
- **Stronger claims than the code supports:** every number in the text matches Table 1 or Table 2. Claude's draft called the snapshot "version 6", which the course never states, so I removed it.
- **Causal language:** causal words appear only in sentences saying the results do not show causes.
- **Missing limitations:** all seven appear under Limitations, and the figure caption repeats the y-axis and unweighted points.
- **Mismatched names or statistics:** column names in the code match the CSV, and the income cut-offs in Methods match the `PIR` column.