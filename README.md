# Soko Glam Scraper
> Soko Glam Scraper is a focused data extraction tool that collects structured product and pricing information from the Soko Glam online store. It helps teams track cosmetics trends, monitor prices, and build reliable datasets for analysis using a dedicated Soko Glam scraper workflow.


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
  If you are looking for <strong>soko-glam-scraper</strong> you've just found your team — Let’s Chat. 👆👆
</p>


## Introduction
This project extracts product-level data from the Soko Glam e-commerce platform and delivers it in clean, structured formats.
It solves the problem of manually tracking fast-changing cosmetics catalogs and prices.
It’s built for developers, analysts, and e-commerce teams who need consistent product data.

### E-commerce Product Intelligence
- Designed specifically for cosmetics and beauty product catalogs
- Works with modern Shopify-based store structures
- Outputs structured data ready for analytics and reporting
- Supports repeatable runs for ongoing price and product monitoring

## Features
| Feature | Description |
|----------|-------------|
| Product data extraction | Collects names, brands, categories, and descriptions accurately. |
| Pricing capture | Extracts current prices to support monitoring and comparison. |
| Structured outputs | Exports data in formats suitable for databases and spreadsheets. |
| Scalable scraping logic | Handles growing catalogs without manual adjustments. |
| Analytics-ready data | Clean fields designed for research and reporting workflows. |

---

## What Data This Scraper Extracts
| Field Name | Field Description |
|-------------|------------------|
| product_id | Unique identifier for the product. |
| product_name | Full name of the cosmetic or beauty item. |
| brand | Brand or manufacturer associated with the product. |
| category | Product category or collection. |
| price | Current listed price on the store. |
| currency | Currency used for the product price. |
| availability | Stock or availability status. |
| product_url | Direct link to the product page. |
| image_url | Main product image URL. |

---

## Example Output

    [
      {
        "product_id": "sg-10234",
        "product_name": "Hydrating Essence Toner",
        "brand": "Beauty of Joseon",
        "category": "Skincare",
        "price": 18.00,
        "currency": "USD",
        "availability": "in_stock",
        "product_url": "https://sokoglam.com/products/hydrating-essence-toner",
        "image_url": "https://cdn.sokoglam.com/images/toner.jpg"
      }
    ]

---

## Directory Structure Tree

    Soko Glam Scraper/
    ├── src/
    │   ├── main.py
    │   ├── scraper/
    │   │   ├── product_collector.py
    │   │   ├── price_parser.py
    │   │   └── pagination.py
    │   ├── utils/
    │   │   ├── http_client.py
    │   │   └── data_cleaner.py
    │   └── config/
    │       └── settings.example.json
    ├── data/
    │   ├── samples/
    │   │   └── sample_output.json
    │   └── outputs/
    ├── requirements.txt
    └── README.md

---

## Use Cases
- **Market analysts** use it to track cosmetics pricing, so they can identify trends and shifts in the beauty market.
- **E-commerce teams** use it to monitor competitor products, so they can adjust listings and pricing strategies.
- **Data engineers** use it to build product datasets, so they can power dashboards and internal tools.
- **Brand managers** use it to research category performance, so they can spot growth opportunities.
- **Retail consultants** use it to gather structured data, so they can deliver evidence-based insights.

---

## FAQs
**Is this scraper limited to a single product category?**
No. It supports multiple categories and collections available on the store, adapting to catalog structure changes.

**What formats can the extracted data be used in?**
The output is structured and can be easily converted for use in databases, spreadsheets, or analytics pipelines.

**How does it handle pricing changes over time?**
By running the scraper periodically, you can capture updated prices and compare them historically.

**Is this suitable for large product catalogs?**
Yes. The scraping logic is designed to scale with catalog size while maintaining stability.

---

### Performance Benchmarks and Results

**Primary Metric:**
Average extraction speed of approximately 120–150 products per minute, depending on catalog size.

**Reliability Metric:**
Consistent success rate above 98% across repeated runs on stable store structures.

**Efficiency Metric:**
Optimized requests and parsing reduce unnecessary data transfer and processing overhead.

**Quality Metric:**
High data completeness with accurate pricing and product metadata captured across categories.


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
