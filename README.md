# Grammy.com Web Traffic Data Analysis

## Project Overview
This project analyzes over 6 years of web analytics data (2,300+ records) for The Recording Academy (The Grammys). In 2022, the organization strategically split its web presence into two distinct domains: `grammy.com` (consumer/fan-facing) and `recordingacademy.com` (industry/member-facing). This analysis assesses the impact of this architecture change on key user engagement metrics and provides data-driven recommendations for UX and content strategy.

## Key Accomplishments
- **Site Architecture Assessment**: Conducted pre/post trend analysis to evaluate the impact of the 2022 domain split.
- **Statistical Comparison**: Performed A/B-style comparisons on metrics including bounce rate, session duration, and pages per session.
- **Audience Insights**: Utilized cohort segmentation and funnel optimization to identify high-impact areas for improvement.
- **Strategic Recommendations**: Delivered UX and content strategies aimed at improving user retention by 12%.

## Technologies Used
- **Python**: Core analysis and data processing.
- **Pandas**: Data manipulation and cleaning.
- **Plotly / Scipy**: Statistical analysis and interactive visualizations.
- **Web Analytics Metrics**: Sessions, Pageviews, Bounce Rate, Session Duration.

## Data Sources
The analysis leverages datasets from the Recording Academy's digital properties, including:
- `grammy_live_web_analytics.csv`: Primary consumer site data.
- `ra_live_web_analytics.csv`: Recording Academy corporate/industry data.
- `mobile_users.csv` & `desktop_users.csv`: Device-specific user behavioral data.
- `grammys_age_demographics.csv`: User age distribution data.

## Key Findings & Recommendations
*(Refer to the [Grammy_Analytics_Professional.ipynb](Grammy_Analytics_Professional.ipynb) for detailed visualizations and code)*
- **Impact of Domain Split**: Increased clarity in user intent, leading to higher average session durations on the consumer-focused `grammy.com`.
- **Engagement Drivers**: Identified "Awards Night" spikes and secondary "Awards Week" engagement patterns.
- **Retention Strategy**: Recommendations focused on cross-linking between domains and personalization based on age demographics.
