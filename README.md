[Bluesky Phone Number Scraper](https://apify.com/scraper-mind/bluesky-phone-number-scraper?fpr=data)

The **BlueSky Phone Number Scraper** is an Apify actor designed to extract phone numbers from **BlueSky profiles, posts, and business pages**. Whether you're conducting **lead generation, market research, or influencer outreach**, this tool simplifies the process by extracting valid phone numbers in **E.164 format**.

## 🔹 Key Features

- **Accurate Phone Extraction**: Uses an advanced detection model to extract and format phone numbers in **E.164 format**.
- **Country-Specific Parsing**: Supports **multiple countries** by mapping country names to **dial codes** and **ISO codes** for accurate number detection.
- **Deduplication**: Removes **duplicate phone numbers**, ensuring a **clean dataset**.
- **Seamless Apify Integration**: Built as an **Apify actor**, making it easy to deploy and integrate into workflows.
- **Cost-Effective & Scalable**: Provides the **best pricing** while handling both **small** and **large-scale** scraping needs efficiently.

## 🔹 Input Parameters

The scraper accepts a JSON input with the following parameters:

### 🔍 `keyword`

- **Type**: string
- **Description**: The search term to find users or businesses (e.g., `"marketing agency"`, `"fitness coach"`).
- **Default**: `"marketing agency"`

### 🌐 `platform`

- **Type**: string
- **Description**: The target platform.
- **Default**: `"BlueSky"`

### 🌎 `country`

- **Type**: string
- **Description**: The country to target when scraping phone numbers. The value should be formatted as `"Country Name (+DialCode)"`.
- **Default**: `"United States (+1)"`

### 📌 Example Input

```
{
  "keyword": "marketing agency",
  "platform": "BlueSky",
  "country": "United States (+1)"
}
```

## 🔹 Output Format

The scraper provides a **JSON array** of objects with the following fields:

- **`title`**: Name of the user or business.
- **`url`**: URL of the BlueSky profile or post.
- **`description`**: A short bio or snippet from the profile.
- **`phone_number`**: The extracted phone number in **E.164 format**.

### 📌 Example Output

```
[
  {
    "title": "Elite Marketing Agency",
    "url": "https://bsky.app/profile/elite.marketing",
    "description": "Helping businesses grow through strategic marketing.",
    "phone_number": "+1202555******"
  },
  {
    "title": "Fitness Pro Coach",
    "url": "https://bsky.app/profile/fitnesspro",
    "description": "Personal training & nutrition guidance.",
    "phone_number": "+1202888******"
  }
]
```

## 🔹 How to Use

- **Configure Input**: Set input parameters (`keyword`, `platform`, `country`) via **Apify web interface** or **API calls**.
- **Run the Scraper**: The scraper will:

- Search for relevant **BlueSky profiles and posts**.
- Extract and format **valid phone numbers**.
- Remove duplicates to ensure **clean data**.
- **Retrieve Data**: Once execution is complete, the scraped data will be available in the **output section** for download.

## 🔹 Best Use Cases

- **Business Lead Generation**: Collect phone numbers of **BlueSky users and businesses** for outreach.
- **Market Research**: Extract contact details to analyze **trends, competitors, and industry leaders**.
- **Influencer Outreach**: Find **content creators** and **brand ambassadors** for **partnerships and promotions**.
- **E-commerce & Services**: Discover businesses and professionals offering **products** or **services** on **BlueSky**.

## 🚀 Start Scraping BlueSky Phone Numbers Today!

Configure your search, select your target country, and launch the **BlueSky Phone Number Scraper** on **Apify** now!