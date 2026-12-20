# Social Media Marketing and Skincare Purchase Intention: Dashboard
 
A one-page dashboard of the findings from my MSc dissertation (Management and Business Analytics, Oxford Brookes University, 2026). It looks at how four social media marketing tactics relate to UK consumers' purchase intention towards skincare brands.
 
**Live dashboard:** `https://myatpwintphyu-29.github.io/skincare-social-media-dashboard/`

![Dashboard preview](dashboard.png)
 
## The business question
 
Which social media marketing tactics are associated with higher purchase intention for skincare, and does a tactic that consumers trust also predict whether they intend to buy?
 
## Key findings
 
- Together, the four tactics explained **56.3%** of the variation in purchase intention (adjusted R² = .544).
- **Influencer marketing** (β = .283), **user-generated content** (β = .281) and **promotional content** (β = .266) were significant unique predictors.
- **Educational content** was rated highest for agreement (mean 4.33 out of 5) but added no significant unique contribution once the other tactics were included (β = .083, p = .368).
- Takeaway for brands: trust and purchase intention are not the same thing, so a balanced mix of credible influencers, real customer content, helpful information and well-judged offers looks more promising than relying on one tactic.
 
## Method
 
- **Design:** quantitative, cross-sectional online survey (five-point Likert scales)
- **Sample:** 98 UK respondents aged 18+ who use social media and had bought or used skincare in the previous 12 months (convenience sampling)
- **Analysis:** Python in Google Colab: data cleaning, descriptive statistics, Cronbach's alpha, Pearson correlation, multiple linear regression, and diagnostics (VIF, residual plots, normality tests)
 
## Repository contents
 
```
.
├── index.html        # the dashboard (open in any browser, no dependencies)
├── images/
│   └── dashboard.png # screenshot used above
└── README.md
```
 
## View it
 
Open `index.html` in a browser, or visit the live link above. The page uses plain HTML and CSS only, so there is nothing to install.
 
## Data and ethics
 
The dashboard uses aggregated results already reported in the dissertation. No individual survey responses are included in this repository. Participation in the original survey was voluntary and anonymous, with informed consent.
 
## Limitations
 
The study used a non-probability convenience sample of 98 respondents and a cross-sectional design, so the results show associations rather than cause and effect, and cannot be generalised to all UK skincare consumers. The regression residuals also showed some departure from normality.
 
## Author
 
Myat Pwint Phyu, MSc Management and Business Analytics. Based in the UK.
LinkedIn: `<https://www.linkedin.com/in/myat-pwint-phyu-67b587284/>`
 
