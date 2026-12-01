# Amazon Product Experience Analysis

An independent research project focused on understanding customer feedback, identifying product issues, and finding ways to improve the customer experience.

I brought together Amazon customer reviews, return data, and product listing evaluations to get a better understanding of how our products were performing. I developed a consistent process for reviewing each product, looking for common customer concerns, and sharing recommendations with company leadership.

> Due to company confidentiality, the report included in this repository has been intentionally blurred. This repository focuses on the research methodology, analytical process, and business decisions behind the project.

## Why I Started This Project

While working in customer service, I noticed during a team meeting that several of our products had fallen below a 4-star rating on Amazon. Since our company takes pride in creating quality mobility products, I wanted to understand what was causing customers to leave lower ratings.

I started by reading the reviews for those products one by one. As I learned more, I realized that customer ratings only told part of the story. I wanted to get a better understanding of what was happening, so I expanded my research to include return rates, Amazon listing evaluations, and our best-selling products.

This project started entirely on my own initiative. After presenting my initial findings to my manager, he shared my work with the CEO. They met to discuss how they wanted the project to expand, and my manager then brought those expectations back to me. I continued my research, taking the project beyond the original products I had set out to investigate.

## Business Problem

Amazon provided return information for products that had been flagged by its system, but I wanted to understand how all of our products were performing, not just the ones Amazon identified.

To get a broader picture, I used QuickBooks to compare the number of units Amazon ordered within a given date range with the number of units returned to us during that same period. This allowed me to calculate estimated return rates for products that didn't have return metrics readily available through Amazon.

Although these calculations weren't exact, they gave me a way to compare products and identify which ones might need a closer look.

## Project Goals

I wanted this project to help the company:

- Improve Amazon product ratings
- Reduce customer returns
- Improve customer satisfaction
- Understand common customer complaints
- Identify opportunities to improve products and listings
- Share findings and recommendations with leadership

## Methodology

I didn't start this project with a set process or a predefined plan. I started by noticing that several products had low Amazon ratings and wanted to understand why customers were unhappy.

I initially expected Amazon to provide the return-rate information I needed, but quickly realized that the available reports didn't give me the full picture. I had to find other ways to gather the information and build my own process as I went.

As I investigated more products, I developed a consistent approach that combined QuickBooks data, Amazon return reports, product listings, and customer reviews. I read every available customer review, both positive and negative, to get a better understanding of the overall customer experience.

```mermaid
flowchart TD
    A[Select Product / SKU] --> B[Pull Shipment Data from QuickBooks]
    B --> C[Check Amazon Return Reports]
    C --> D[Calculate Estimated Return Rate]
    D --> E[Review Amazon Listing]
    E --> F[Read Every Customer Review]
    F --> G[Identify Recurring Themes]
    G --> H[Determine Common Issues]
    H --> I{Area of Improvement}

    I --> J[Amazon Listing]
    I --> K[Customer Service]
    I --> L[Instructions / Design]
```

Although every product was different, I followed the same general workflow so I could compare findings across products and make consistent recommendations.

## Research Workflow

As I read through customer reviews, I documented my findings in Google Docs. I kept track of recurring issues and counted each time a complaint appeared, even when the same review mentioned an issue more than once.

Once I finished reading the reviews for a product, I organized my notes and grouped similar issues together. When presenting my findings, I used terms like "a few," "several," or "many" to summarize how often an issue appeared. I used consistent number ranges for these terms so the summaries would be applied similarly across products. When an issue only appeared once, I made that clear as well.

I also used ChatGPT as a tool to help condense and organize my notes so the findings would be easier to understand and present to leadership.

This helped me turn thousands of individual customer reviews into organized findings that could be shared and discussed with other departments.

## Data Sources

I used four sources of information throughout this project:

- QuickBooks: Used to review shipment information and estimate product return rates.
- Amazon Return Reports: Used to review available return information for products flagged by Amazon.
- Amazon Product Listings: Used to evaluate product descriptions, images, and overall presentation, as well as identify areas where listing information may have contributed to customer confusion or misunderstandings.
- Amazon Customer Reviews: Used to understand customer experiences, identify recurring complaints, and recognize areas for improvement.

## Tools Used

In addition to my research sources, I used:

- Google Docs: Used to document and organize customer feedback, track research findings, and create the final report.
- ChatGPT: To help condense notes and improve the clarity of my report.
- Grammarly: To review grammar and writing clarity.

## Project Metrics

| Metric | Value |
|---------|------:|
| Products Analyzed | 11 |
| Customer Reviews Read | ~10,000 |
| Data Sources Used | 4 |
| Time Spent Analyzing | Several Weeks |

## Business Impact

My research and recommendations helped bring attention to several areas where the company could improve the customer experience.

My report included suggestions for:

- Amazon Listings: Improving product descriptions, images, and listing information to better set customer expectations.
- Customer Service Procedures: Providing guidance on how to respond to specific questions and recurring customer concerns.
- Product Instructions: Clarifying instructions to address areas where customers experienced confusion.
- Packaging: Identifying opportunities to improve product packaging.

Some recommendations were implemented, resulting in updates to product listings, customer service procedures, instructions, and packaging. Other departments chose to approach certain improvements differently.

The report was shared with company leadership and provided information that could be used when making decisions about product and customer experience improvements.

## Key Takeaways

This project allowed me to demonstrate my ability to:

- Independently identify a problem and take initiative to investigate it.
- Adapt and find alternative ways to gather information when the data I needed wasn't available.
- Analyze large amounts of customer feedback to identify recurring complaints and trends.
- Gather and compare information from multiple business sources.
- Develop a repeatable research process to evaluate products consistently.
- Organize complex findings into clear, understandable reports.
- Present research and recommendations to management and company leadership.
- Recognize opportunities for improvement across product listings, customer service, instructions, and packaging.

## Confidentiality

The original report contains company information that cannot be publicly shared, including sales data, return metrics, product identifiers, and internal business recommendations.

To respect company confidentiality, the report has been included in this repository with the inside pages blurred. The cover page remains visible, while the remaining pages demonstrate the structure and organization of the original report without exposing confidential information.

This repository is intended to showcase my research process, analytical approach, and ability to turn customer feedback into organized findings and actionable recommendations.

## Repository Structure

* **report/**

  * Amazon_Return_Product_Analysis_Blurred.pdf
