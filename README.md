# MIS 561 Portfolio
Portfolio of projects from my Data Visualization course. This will include the completion of assignments in Excel, Tableau, PowerBI through DataCamp, Adobe Express, and various AI tools.

[Tableau Public](https://public.tableau.com/app/profile/camden.barner/vizzes) · [LinkedIn](https://www.linkedin.com/in/camden-barner/)

**Assignments in order**
1. [Initial E-Commerce Profitability Analysis](#initial-e-commerce-profitability-analysis) (Pt. 1)
2. [Account Profitability and Service Tiers](#account-profitability-and-service-tiers) (Pt. 2)
3. [Power BI Training](#power-bi-training)
4. [Card Portfolio Review - Contactless Readiness](#card-portfolio-review---contactless-readiness) (Pt. 3)
5. [Card Growth Analysis - Wildcat Rewards Offer](#card-growth-analysis---wildcat-rewards-offer) (Pt. 4)
6. [Product Pitch with Generative AI in Adobe Express](#product-pitch-with-generative-ai-in-adobe-express)
7. [Brand Standard Application in Tableau](#brand-standard-application-in-tableau)

---

## Initial E-Commerce Profitability Analysis

**Advancing in Excel and Tableau Pt. 1 · Revised Dec 8, 2026**

Developed a basic profitability set of dashboards for Southwest Office Solutions and explained the design choices through storytelling. The question for Anita Reyes, VP of Merchandising: which product subcategory should go on the margin recovery plan? Recommended Tables, the only subcategory losing money in all three customer segments.

[View the Tableau workbook](https://public.tableau.com/app/profile/camden.barner/viz/InitialE-CommerceProfitabilityAnalysis_17967897667540/ProfitbyStateandSubcategory)

One thing I'd change: I would like to look more into other ways to view profitability, including heatmaps or other charts, alongside best practices for dashboard organization and color choices that best catch the stakeholder's eye.

AI use: Claude (Anthropic), Dec 6 to 8, 2026, used to check the workbook against my instructor feedback, confirm record counts and figures against the data, and clean up titles and layout. I reviewed every change.

---

## Account Profitability and Service Tiers

**Advancing in Excel and Tableau Pt. 2 · Revised Dec 8, 2026**

Developed customer account dashboards for Southwest Office Solutions and explained design choices through professional communication and storytelling. The question for Marcus Reyes, VP of Sales: what single change should be made to the FY2026 account service policy? Recommended requiring manager approval at a 15% discount for Inside Sales accounts.

[View the Tableau workbook](https://public.tableau.com/app/profile/camden.barner/viz/AccountProfitabilityandServiceTiers_17967894607990/AccountProfitabilitybyTier)

One thing I'd change: I waited too long to do the assignment and had issues making the visuals uniform. In the future, I would do my work ahead of time, focus on each piece of the assignment, and leave time to try Tableau features I have not worked with before.

AI use: Claude (Anthropic), Dec 6 to 8, 2026, used to check the workbook against my instructor feedback, confirm figures against the data, and clean up titles and layout. I reviewed every change.

---

## Power BI Training

**DataCamp courses · Sep 27 to Oct 12, 2026**

[View the Power BI story on Tableau Public](https://public.tableau.com/app/profile/camden.barner/viz/PowerBITrainingCertifications-Refined/PowerBITrainingCertificates) · Certificates are in the [power-bi folder](power-bi)

**Sep 27, 2026 · Introduction to Power BI**

**Oct 6, 2026 · Introduction to DAX in Power BI**

In my workbook, I calculated profit margin by hand by dividing total profit by total sales, which gave one fixed percentage that only changed when I rebuilt it. In Power BI, I would build it as a measure, Profit Margin Ratio = DIVIDE([TotalProfit],[TotalSales]), rather than a calculated column. A column would calculate a margin for each individual order, and averaging those gives the wrong answer for a region or product line, while a measure recalculates the ratio from the totals of whatever you have filtered. Because it lives in the model, the number stays accurate as new sales data comes in, without anyone needing to update the formula.

**Oct 12, 2026 · Data Visualization in Power BI**

My use of Power BI focused on learning the tool itself, but also on gaining additional insight into my data through features such as drilling down or up and enhanced filtering, which I was previously unable to provide in Tableau or Excel. It allows us to design dashboards that filter across visualizations, highlight poor product performance, and support clear decisions. I would use Tableau for exploring data and building initial views, and Power BI for recurring dashboards where users need to drill down and filter across visuals to make decisions. My remaining gap is limited experience with Power BI, as some steps still feel counterintuitive.

---

## Card Portfolio Review - Contactless Readiness

**Advancing in Excel and Tableau Pt. 3 · Dec 8, 2026**

Developed a card portfolio dashboard for Bear Down Bank showing which cards cannot tap to pay and when they expire. The question for Renee Castillo, Director of Card Operations: which non-contactless cards should go in this quarter's early replacement batch? Recommended replacing the 440 cards that expire April 2027 or later, for about $3,520.

[View the Tableau workbook](https://public.tableau.com/app/profile/camden.barner/viz/CardPortfolioReview-ContactlessReadiness_17967896166790/ContactlessCardPortfolio)

One thing I'd change: I did not finish this assignment on time and completed it during my portfolio revision. Next time I would give myself more time so I could test more chart options before choosing one.

AI use: Claude (Anthropic), Dec 7 to 8, 2026, used to confirm card and customer counts against the data, verify the replacement windows and cost figures, and draft text that I reviewed and edited.

---

## Card Growth Analysis - Wildcat Rewards Offer

**Advancing in Excel and Tableau Pt. 4 · Revised Dec 8, 2026**

Developed credit and debit card dashboards for Bear Down Bank while considering each customer's generation, income and debt, and calculated eligibility from debt to income and FICO score. The question for Jordan Ellis, VP of Card Growth: which group should receive the Wildcat Rewards pilot? Recommended Gen Z, with 128 customers qualifying at the 670 cutoff.

[View the Tableau workbook](https://public.tableau.com/app/profile/camden.barner/viz/CardGrowthAnalysis-WildcatRewardsOffer_17967895739430/WildcatRewardsEligibility)

One thing I'd change: if more data was available, I would analyze individual debt more closely and build a view that screens out customers whose higher debt and lower early-career income make them riskier. I would also explore how their scores are calculated and do some predictive analysis on how likely they are to pay back the card.

AI use: Claude (Anthropic), Dec 6 to 8, 2026, used to check the workbook against my instructor feedback, run a spell check, confirm eligibility counts against the data, and clean up titles and layout. I reviewed every change.

---

## Product Pitch with Generative AI in Adobe Express

**Nov 15, 2026**

Pitch to Jordan Ellis, VP of Card Growth at Bear Down Bank: approve a six-week Wildcat Rewards pilot mailing to 128 qualified Gen Z customers.

[View the pitch in Adobe Express](https://new.express.adobe.com/id/urn:aaid:sc:US:a9820641-702e-4b17-88bf-cea4461d51c7?accept=true&invite=true&promoid=Z2G1FQKR&mv=other) · PDF in the [adobe folder](adobe)

Toughest objection: Gen Z only beats Millennials by two customers, so why Gen Z? Slide 4 answers it: Gen Z has the highest qualifying rate (26% vs. 23%) and the most customers with no credit card at all, 297 of 484 (61%) vs. 220 of 558 (39%), so it is the largest untapped group.

AI use: Claude (Claude Opus 5.5, Anthropic), Nov 15, 2026, used to draft slide titles and some text, check figures within the dataset to confirm my findings, suggest slide layouts and brand colors for consistency, and identify the toughest objection once the pitch was finished. No AI-generated images, charts or data.

---

## Brand Standard Application in Tableau

**Nov 24, 2026, revised Dec 8, 2026**

Rebranded a public IMDb movie dashboard, then built a brief for Alicia Grant, Manager of Advertiser Partnerships: do family-friendly movies draw enough audience engagement to support their own ad package?

[View the Tableau workbook](https://public.tableau.com/app/profile/camden.barner/viz/FamilyFilmAudienceAnalysis-IMDbAdPackage/IMDbMovies2000to2022)

One thing I'd change: I would check the data's grain before building calculations. The data has one row per person per movie, so summing votes directly inflated every total until I fixed it at the movie level.

AI use: Claude (Anthropic) helped write Tableau calculations, verified the votes per movie figures, and drafted text that I reviewed and edited, Nov 24, 2026.

---

**Training and credentials:** Power BI certificates in the [power-bi folder](power-bi) · AI Fluency: Framework and Foundations (Anthropic) in the [ai folder](ai)
