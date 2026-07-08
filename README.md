[Bchighschoolfootball Scoreleader Scraper](https://apify.com/getdataforme/bchighschoolfootball-scoreleader-scraper?fpr=data)

This Apify Actor scrapes high school football statistics from bchighschoolfootball.com, extracting detailed player and team performance data for various seasons. It provides reliable, structured data for analysis, enabling users to track passing leaders, rushing stats, and more without manual effort. Ideal for coaches, analysts, and enthusiasts seeking accurate, up-to-date football insights.

## Features

- **Comprehensive Data Extraction**: Scrapes passing, rushing, receiving, and defensive stats for players and teams across multiple seasons.
- **Flexible Season Selection**: Supports a wide range of seasons from 2006 to 2026, allowing targeted data pulls.
- **High Reliability**: Built with robust error handling to ensure consistent data retrieval from dynamic web pages.
- **Customizable Requests**: Control the crawl depth with max requests per crawl to optimize performance and costs.
- **Structured JSON Output**: Delivers clean, machine-readable data for easy integration into databases or analytics tools.
- **Fast and Efficient**: Leverages Apify's scalable infrastructure for quick scraping without overloading target sites.
- **No Coding Required**: User-friendly interface for non-technical users to configure and run extractions.

## Input Parameters

| Parameter | Type | Required | Description | Example |
| --- | --- | --- | --- | --- |
| startUrl | string | Yes | The stats page URL to crawl. Defaults to a specific league page. | "[https://www.bchighschoolfootball.com/leagues/stats_football.cfm?leagueID=6713&clientID=652](https://www.bchighschoolfootball.com/leagues/stats_football.cfm?leagueID=6713&clientID=652)" |
| seasonId | string | Yes | Select the season to scrape stats for from a predefined list. | "72895" (for 2026 AAA Varsity) |
| maxRequestsPerCrawl | integer | No | Maximum number of requests allowed per crawl to manage load and costs. | 100 |

## Example Usage

To run the Actor, provide input parameters like this:

```
{
  "startUrl": "https://www.bchighschoolfootball.com/leagues/stats_football.cfm?leagueID=6713&clientID=652",
  "seasonId": "66472",
  "maxRequestsPerCrawl": 50
}
```

Example output in JSON format:

```
[
  {
    "season": "2023 AAA Varsity",
    "statType": "PASSING LEADERS",
    "playerId": "1978475",
    "playerName": "Liam Marshall",
    "playerHref": "rosters_profile.cfm?clientID=652&leagueID=6713&teamID=603523&playerID=1978475&printPage=0",
    "teamId": "603523",
    "teamName": "Carson Graham",
    "teamHref": "stats_1team.cfm?clientID=652&teamID=603523&leagueID=6713",
    "Games Played": "6",
    "Passes Completed (Completions)": "95",
    "Passes Thrown (Attempts)": "136",
    "Completion Percentage": "69.9",
    "Total Yards": "1361",
    "Average Yards per Game": "226.83",
    "Longest Pass": "70",
    "Touchdowns Thrown": "20",
    "Touchdown Percentage": "14.7",
    "Interceptions Thrown": "4",
    "Interception Percentage": "2.9",
    "Times Sacked": "7",
    "Total Yards Sacked": "4"
  }
]
```

## Use Cases

- **Sports Analytics**: Analyze player performance trends to inform coaching strategies or fantasy football decisions.
- **Competitive Intelligence**: Compare team stats across seasons for scouting and recruitment purposes.
- **Academic Research**: Gather data for studies on high school athletics, player development, or sports psychology.
- **Media and Journalism**: Compile statistics for articles, broadcasts, or reports on local football leagues.
- **Fan Engagement**: Build apps or websites displaying real-time stats for community engagement.
- **Business Automation**: Automate data collection for sports betting models or performance tracking tools.

## Installation and Usage

1. Search for "Bchighschoolfootball Scoreleader Scraper" in the Apify Store
2. Click "Try for free" or "Run"
3. Configure input parameters
4. Click "Start" to begin extraction
5. Monitor progress in the log
6. Export results in your preferred format (JSON, CSV, Excel)

## Output Format

The Actor outputs an array of JSON objects, each representing a player's stats for the selected season and stat type. Key fields include player details (ID, name, href), team info (ID, name, href), and specific metrics like games played, completions, yards, touchdowns, and percentages. Data is structured for easy parsing, with numerical values as strings for consistency.

## Support

For custom/simplified outputs or bug reports, please contact:

- Email: [support@getdataforme.com](mailto:support@getdataforme.com)
- Subject line: "custom support"
- Contact form: [https://getdataforme.com/contact/](https://getdataforme.com/contact/)

We're here to help you get the most out of this Actor!

---

**Concise Description (248 characters):**

Extract high school football stats effortlessly from bchighschoolfootball.com! Get detailed player/team data across seasons, with flexible inputs and reliable JSON output. Perfect for analytics, research, and fan apps. Features: season selection, customizable requests, fast scraping. Try it free on Apify Store!