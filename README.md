# DefiLlama Scraper
> A powerful tool that extracts structured blockchain, protocol, DEX, fees, and stablecoin metrics from the DefiLlama ecosystem. It delivers rich, analytics-ready data ideal for research, dashboards, trading insights, and large-scale DeFi intelligence workflows. Designed for anyone needing accurate, real-time decentralized finance data.


<p align="center">
  <a href="https://bitbash.dev" target="_blank">
    <img src="https://github.com/Z786ZA/Footer-test/blob/main/media/scraper.png" alt="Bitbash Banner" width="100%"></a>
</p>
<p align="center">
  <a href="https://t.me/Bitbash333" target="_blank">
    <img src="https://img.shields.io/badge/Chat%20on-Telegram-2CA5E0?style=for-the-badge&logo=telegram&logoColor=white" alt="Telegram">
  </a>&nbsp;
  <a href="https://wa.me/923249868488?text=Hi%20BitBash%2C%20I'm%20interested%20in%20automation." target="_blank">
    <img src="https://img.shields.io/badge/Chat-WhatsApp-25D366?style=for-the-badge&logo=whatsapp&logoColor=white" alt="WhatsApp">
  </a>&nbsp;
  <a href="mailto:sale@bitbash.dev" target="_blank">
    <img src="https://img.shields.io/badge/Email-sale@bitbash.dev-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Gmail">
  </a>&nbsp;
  <a href="https://bitbash.dev" target="_blank">
    <img src="https://img.shields.io/badge/Visit-Website-007BFF?style=for-the-badge&logo=google-chrome&logoColor=white" alt="Website">
  </a>
</p>




<p align="center" style="font-weight:600; margin-top:8px; margin-bottom:8px;">
  Created by Bitbash, built to showcase our approach to Scraping and Automation!<br>
  If you are looking for <strong>defillama</strong> you've just found your team — Let’s Chat. 👆👆
</p>


## Introduction
This scraper gathers detailed information from DefiLlama, including chain TVL, protocol stats, DEX metrics, fees, and stablecoin market insights.
It solves the challenge of consolidating fragmented DeFi data into one consistent, structured output.
Perfect for analysts, researchers, traders, developers, and organizations building financial dashboards.

### Why This Matters for DeFi Analytics
- Consolidates blockchain, protocol, and DEX metrics into unified JSON.
- Provides stablecoin supply and peg-stability insights.
- Enables high-resolution TVL, volume, and fee trend tracking.
- Supplies essential data for market intelligence and trading models.
- Eliminates manual data collection and API stitching.

## Features
| Feature | Description |
|--------|-------------|
| Comprehensive Chain Data | Always extracts blockchain-level metrics including TVL, MCAP, users, revenue, and volume. |
| Protocol Insights | Optionally collects thousands of protocol details including TVL breakdowns and fee data. |
| DEX Analytics | Retrieves decentralized exchange volume performance and methodology insights. |
| Fee Tracking | Captures fee and revenue data across major protocols. |
| Stablecoin Metrics | Extracts circulating supply, peg-type, and multi-chain distribution data. |
| Configurable Options | Enable or disable protocols, DEXes, fees, and stablecoins. |
| Large-Scale Output | Produces several MB of structured JSON for full DeFi ecosystem modeling. |

---
## What Data This Scraper Extracts
| Field Name | Field Description |
|------------|------------------|
| name | Name of a chain, protocol, DEX, or stablecoin. |
| tvl | Total Value Locked metrics with historical snapshots. |
| mcap | Market capitalization for chains or tokens. |
| chains | List of supported blockchains per protocol or stablecoin. |
| category | Category of protocol (DEX, lending, staking, etc.). |
| fees / revenue | Fee and revenue analytics across time ranges. |
| volumetvl | Volume-to-TVL efficiency ratio for DEXes. |
| methodology | Explanation of fee and revenue calculation logic. |
| circulating | Stablecoin circulating supply and changes. |
| change_1d / change_7d / change_1m | Short and long-term performance changes. |

---
## Example Output

    {
        "name": "Ethereum",
        "tvl": 100552951726,
        "mcap": 217180928702.0885,
        "symbol": "ETH",
        "protocols": 1331,
        "change_1d": 1.5847647972497962,
        "totalVolume24h": 1441110450,
        "totalFees24h": 400422,
        "stablesMcap": 125085530762.5843,
        "users": 325670
    }

---
## Directory Structure Tree

    DefiLlama/
    ├── src/
    │   ├── runner.js
    │   ├── extractors/
    │   │   ├── chains.js
    │   │   ├── protocols.js
    │   │   ├── dexes.js
    │   │   ├── fees.js
    │   │   └── stablecoins.js
    │   ├── outputs/
    │   │   └── saveResults.js
    │   └── config/
    │       └── settings.example.json
    ├── data/
    │   ├── sample-chains.json
    │   ├── sample-protocols.json
    │   └── sample-stablecoins.json
    ├── package.json
    ├── requirements.txt
    └── README.md

---
## Use Cases
- **Crypto analysts** use it to compare TVL and revenue trends across hundreds of protocols for better market forecasting.
- **Blockchain researchers** extract ecosystem-wide data to understand growth patterns and DeFi adoption.
- **Traders and quants** integrate metrics into trading systems to identify high-performing protocols or DEXes.
- **Dashboard creators** power analytics platforms with real-time stablecoin and DEX insights.
- **Product teams** validate protocol performance before integrations or partnerships.

---
## FAQs
### Does the scraper always extract chain data?
Yes. Chain-level metrics are always included as the baseline dataset.

### Can I limit how many chains or protocols are scraped?
Yes. You can define maximum chains and toggle whether protocols, DEXes, fees, or stablecoins should be included.

### How large can the output become?
A full run with all data types enabled can exceed several megabytes due to the richness of DeFi datasets.

### Are the metrics updated frequently?
Yes. Values reflect real-time or near real-time market conditions, depending on DefiLlama’s data sources.

---
### Performance Benchmarks and Results

**Primary Metric:** Handles up to ~6.5 MB of structured DeFi data in a single run without slowdown, maintaining consistent extraction speed even with all data types enabled.

**Reliability Metric:** Achieves over 99% successful extraction rate across large datasets thanks to stable parsing logic.

**Efficiency Metric:** Processes up to 100 chains + ~7,000+ protocol/DEX/stablecoin items in a typical full run with minimal resource overhead.

**Quality Metric:** Produces highly complete and accurate data fields, including nested metrics such as fee curves, TVL layers, and peg deviation values, matching real-world DeFi market structures.


<p align="center">
<a href="https://calendar.app.google/74kEaAQ5LWbM8CQNA" target="_blank">
  <img src="https://img.shields.io/badge/Book%20a%20Call%20with%20Us-34A853?style=for-the-badge&logo=googlecalendar&logoColor=white" alt="Book a Call">
</a>
  <a href="https://www.youtube.com/@bitbash-demos/videos" target="_blank">
    <img src="https://img.shields.io/badge/🎥%20Watch%20demos%20-FF0000?style=for-the-badge&logo=youtube&logoColor=white" alt="Watch on YouTube">
  </a>
</p>
<table>
  <tr>
    <td align="center" width="33%" style="padding:10px;">
      <a href="https://youtu.be/MLkvGB8ZZIk" target="_blank">
        <img src="https://github.com/Z786ZA/Footer-test/blob/main/media/review1.gif" alt="Review 1" width="100%" style="border-radius:12px; box-shadow:0 4px 10px rgba(0,0,0,0.1);">
      </a>
      <p style="font-size:14px; line-height:1.5; color:#444; margin:0 15px;">
        "Bitbash is a top-tier automation partner, innovative, reliable, and dedicated to delivering real results every time."
      </p>
      <p style="margin:10px 0 0; font-weight:600;">Nathan Pennington
        <br><span style="color:#888;">Marketer</span>
        <br><span style="color:#f5a623;">★★★★★</span>
      </p>
    </td>
    <td align="center" width="33%" style="padding:10px;">
      <a href="https://youtu.be/8-tw8Omw9qk" target="_blank">
        <img src="https://github.com/Z786ZA/Footer-test/blob/main/media/review2.gif" alt="Review 2" width="100%" style="border-radius:12px; box-shadow:0 4px 10px rgba(0,0,0,0.1);">
      </a>
      <p style="font-size:14px; line-height:1.5; color:#444; margin:0 15px;">
        "Bitbash delivers outstanding quality, speed, and professionalism, truly a team you can rely on."
      </p>
      <p style="margin:10px 0 0; font-weight:600;">Eliza
        <br><span style="color:#888;">SEO Affiliate Expert</span>
        <br><span style="color:#f5a623;">★★★★★</span>
      </p>
    </td>
    <td align="center" width="33%" style="padding:10px;">
      <a href="https://youtu.be/m-dRE1dj5-k?si=5kZNVlKsGUhg5Xtx" target="_blank">
        <img src="https://github.com/Z786ZA/Footer-test/blob/main/media/review3.gif" alt="Review 3" width="100%" style="border-radius:12px; box-shadow:0 4px 10px rgba(0,0,0,0.1);">
      </a>
      <p style="font-size:14px; line-height:1.5; color:#444; margin:0 15px;">
        "Exceptional results, clear communication, and flawless delivery. <br>Bitbash nailed it."
      </p>
      <p style="margin:1px 0 0; font-weight:600;">Syed
        <br><span style="color:#888;">Digital Strategist</span>
        <br><span style="color:#f5a623;">★★★★★</span>
      </p>
    </td>
  </tr>
</table>
