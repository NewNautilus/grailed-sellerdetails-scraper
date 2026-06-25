[Grailed Sellerdetails Scraper](https://apify.com/nifty.codes/grailed-sellerdetails-scraper?fpr=data)

This actor extracts Seller Profile Details from Grailed. It captures comprehensive user metadata including reputation metrics, transaction history, and seller badges. Use this tool to analyze seller performance and trust levels on the platform.

### Data Fields

| Field Name | Description | Example |
| --- | --- | --- |
| Username | The seller's display name | "hypebeast_nyc" |
| Bio | The seller's profile description | "Selling rare archive pieces. Shipping worldwide." |
| Location | Seller's listed location | "New York, USA" |
| Join Date | When the account was created | "2018-05-12" |
| Avatar URL | Link to the profile image | "[https://grailed-images.com/avatar.jpg](https://grailed-images.com/avatar.jpg)" |
| Follower Count | Number of users following this seller | 1250 |
| Following Count | Number of users this seller follows | 45 |
| Total Items For Sale | Current active listings | 82 |
| Total Transactions | Combined buy and sell count | 412 |
| Total Items Sold | Number of items sold | 380 |
| Total Items Bought | Number of items purchased | 32 |
| Seller Rating | Average star rating | 4.9 |
| Seller Rating Count | Number of seller reviews | 310 |
| Seller Tags | Descriptive tags for the seller | ["Reliable", "Fast Shipper"] |
| Buyer Rating | Average rating as a buyer | 5.0 |
| Buyer Rating Count | Number of buyer reviews | 28 |
| Is Verified | Verification status | true |
| Is Trusted Seller | Trusted seller badge status | true |
| Is Quick Responder | Quick responder badge status | true |
| Is Speedy Shipper | Speedy shipper badge status | false |
| Power Seller Tier | Current seller tier level | "Gold" |
| Trust Score | Internal platform trust metric | 98 |
| Departments | Fashion categories sold | ["Menswear", "Footwear"] |
| Expedited Shipping | If expedited shipping is offered | true |
| Country | ISO country code | "US" |
| Seller URL | Direct link to profile | "[https://www.grailed.com/hypebeast_nyc](https://www.grailed.com/hypebeast_nyc)" |

### Input

- `urls`: Array of Grailed seller profile URLs.
- `maxItems`: Maximum number of profiles to process.

### Example Input

```
{
  "urls": ["https://www.grailed.com/users/12345/profile"],
  "maxItems": 10
}
```

### Example Output

```
[
  {
    "Username": "archive_collector",
    "Bio": "Japanese designer specialist.",
    "Location": "Tokyo, JP",
    "Join Date": "2019-02-10",
    "Avatar URL": "https://grailed-images.com/u1.jpg",
    "Follower Count": 5400,
    "Following Count": 120,
    "Total Transactions": 950,
    "Total Items Sold": 900,
    "Total Items Bought": 50,
    "Seller Rating": 5.0,
    "Seller Rating Count": 720,
    "Seller Tags": ["Authentic", "Great Communication"],
    "Is Verified": true,
    "Is Trusted Seller": true,
    "Is Quick Responder": true,
    "Is Speedy Shipper": true,
    "Power Seller Tier": "Platinum",
    "Trust Score": 100,
    "Departments": ["Menswear"],
    "Country": "JP",
    "Seller URL": "https://www.grailed.com/archive_collector"
  },
  {
    "Username": "streetwear_resell",
    "Bio": "New drops every Friday.",
    "Location": "London, UK",
    "Join Date": "2021-11-20",
    "Avatar URL": "https://grailed-images.com/u2.jpg",
    "Follower Count": 800,
    "Following Count": 30,
    "Total Transactions": 150,
    "Total Items Sold": 145,
    "Total Items Bought": 5,
    "Seller Rating": 4.8,
    "Seller Rating Count": 110,
    "Seller Tags": ["Fast Shipping"],
    "Is Verified": false,
    "Is Trusted Seller": true,
    "Is Quick Responder": false,
    "Is Speedy Shipper": true,
    "Power Seller Tier": "Silver",
    "Trust Score": 85,
    "Departments": ["Menswear", "Accessories"],
    "Country": "GB",
    "Seller URL": "https://www.grailed.com/streetwear_resell"
  }
]
```

### Want more from Grailed?

This actor only covers **Seller Profile Details**. The full **Grailed Scraper** browser extension also includes **Products in a List, Listing Details, Seller Reviews, Seller Followers/Following** with unlimited personal use, real-time scraping with your logged-in sessions, CSV/Excel/JSON export, field customization, and scheduled monitoring.

**[Get the Grailed Scraper extension](https://nifty.codes/e/grailed-scraper)**

### Disclaimer

This tool extracts publicly available data. Users are responsible for compliance with applicable terms of service.