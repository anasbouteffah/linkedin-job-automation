# LinkedIn Job Application Automation Workflow

This n8n workflow automates the process of finding and applying for LinkedIn jobs by:
1. Scraping LinkedIn job listings using Apify
2. Extracting contact emails from job descriptions using AI
3. Generating personalized application emails with AI
4. Automatically sending applications or saving jobs for manual follow-up

## 🚀 Features

- **Automated Job Scraping**: Searches LinkedIn for specific job titles in your location
- **AI Email Detection**: Intelligently finds contact emails in job descriptions
- **Personalized Applications**: AI-generated, tailored application emails
- **Smart Routing**: Sends emails when possible, saves to spreadsheet when not
- **Professional Templates**: Well-crafted email templates for job applications

## 📋 Prerequisites

Before setting up this workflow, you'll need accounts for:
- [Apify](https://apify.com) (for LinkedIn scraping)
- [OpenRouter](https://openrouter.ai) (for AI models)
- Gmail account (for sending emails)
- Google Sheets (for job tracking)
- n8n instance (self-hosted or cloud)

## 🔧 Setup Instructions

### 1. Apify Configuration

1. **Create Apify Account**:
   - Go to [apify.com](https://apify.com)
   - Sign up for a free account
   - Navigate to your dashboard

2. **Get API Token**:
   - Go to "Settings" → "Integrations" → "API tokens"
   - Create a new token
   - Copy the token (format: `apify_api_xxxxxxxxxx`)

3. **Find the LinkedIn Jobs Scraper**:
   - Go to [Apify Store](https://apify.com/store)
   - Search for "bebity~linkedin-jobs-scraper"
   - Note the actor ID: `bebity~linkedin-jobs-scraper`

4. **Configure the Workflow**:
   - In the "Start LinkedIn Job Scraping" node
   - Replace the URL with your API token:
     ```
     https://api.apify.com/v2/acts/bebity~linkedin-jobs-scraper/runs?token=YOUR_APIFY_TOKEN
     ```
   - Update the JSON body parameters:
     ```json
     {
         "location": "your_location",
         "proxy": {
             "useApifyProxy": true,
             "apifyProxyGroups": ["RESIDENTIAL"]
         },
         "publishedAt": "r86400",
         "rows": 10,
         "title": "your_job_title"
     }
     ```

5. **Update the Fetch Results Node**:
   - In "Fetch Scraped Job Results" node
   - Replace the URL with your API token:
     ```
     https://api.apify.com/v2/acts/bebity~linkedin-jobs-scraper/runs/last/dataset/items?token=YOUR_APIFY_TOKEN
     ```

### 2. OpenRouter AI Setup

1. **Create OpenRouter Account**:
   - Go to [openrouter.ai](https://openrouter.ai)
   - Sign up and verify your email
   - Add credits to your account

2. **Get API Key**:
   - Go to "Keys" section
   - Create a new API key
   - Copy the key

3. **Configure n8n Credentials**:
   - In n8n, go to "Credentials"
   - Create new "OpenRouter API" credential
   - Paste your API key
   - Name it "OpenRouter account"

4. **Update AI Nodes**:
   - Ensure "AI Language Model" and "AI Email Composer Model" nodes use your OpenRouter credential
   - Models are set to `openai/gpt-4o-mini` (you can change to other models)

### 3. Gmail Configuration

1. **Enable Gmail API**:
   - Go to [Google Cloud Console](https://console.cloud.google.com)
   - Create a new project or select existing one
   - Enable Gmail API
   - Create OAuth 2.0 credentials

2. **Configure n8n Gmail Credential**:
   - In n8n, create new "Gmail OAuth2" credential
   - Enter your OAuth credentials
   - Complete the authorization flow

3. **Update Email Settings**:
   - In "Send Email Application" node
   - Update the `sendTo` field with your email address
   - Customize the subject line format if needed

### 4. Google Sheets Setup

1. **Create Application Tracking Sheet**:
   - Create a new Google Sheet
   - Add headers: `Job Title`, `Company`, `Apply URL`, `Date Added`, `Status`
   - Copy the sheet ID from the URL

2. **Configure Google Sheets Credential**:
   - Create "Google Sheets OAuth2 API" credential in n8n
   - Complete authorization

3. **Update Sheet Configuration**:
   - In "Add to Application Sheet" node
   - Replace the document ID with your sheet ID
   - Ensure the sheet name matches (default: "Sheet1")

## 🎯 Usage Instructions

### Running the Workflow

1. **Manual Execution**:
   - Click "When clicking 'Execute workflow'" node
   - Click "Execute Workflow" to start

2. **Schedule Automation** (Optional):
   - Replace manual trigger with "Schedule Trigger" node
   - Set desired frequency (daily, weekly, etc.)

### Customizing Job Search

Edit the JSON body in "Start LinkedIn Job Scraping" node:

```json
{
    "location": "Morocco",           // Your target location
    "title": "data analyst",        // Job title to search
    "publishedAt": "r86400",        // Last 24 hours (r604800 for week)
    "rows": 10                      // Number of jobs to fetch
}
```

### Personalizing Applications

The AI automatically customizes emails based on:
- Job title and description
- Company name
- Required skills mentioned

To modify the email template, edit the prompt in "AI Email Composer" node.

## 📊 Workflow Logic

```mermaid
graph TD
    A[Manual Trigger] --> B[Scrape LinkedIn Jobs]
    B --> C[Wait 60 seconds]
    C --> D[Fetch Results]
    D --> E[Format Job Data]
    E --> F[AI Extract Emails]
    F --> G{Email Found?}
    G -->|Yes| H[Generate Personalized Email]
    G -->|No| I[Add to Google Sheet]
    H --> J[Send Application Email]
```

## 🛠️ Troubleshooting

### Common Issues

1. **Apify Scraping Fails**:
   - Check your API token is valid
   - Verify you have sufficient Apify credits
   - Try reducing the number of rows requested

2. **AI Models Not Working**:
   - Ensure OpenRouter credits are available
   - Check API key is correctly configured
   - Try switching to different models if one is unavailable

3. **Gmail Not Sending**:
   - Verify Gmail OAuth is properly configured
   - Check if Gmail API is enabled in Google Cloud
   - Ensure you have necessary permissions

4. **Google Sheets Errors**:
   - Confirm sheet ID is correct
   - Check Google Sheets API is enabled
   - Verify OAuth permissions include Sheets access

### Rate Limits

- **Apify**: Free tier has limited compute units
- **OpenRouter**: Pay-per-use pricing for AI models
- **Gmail**: 250 emails per day for personal accounts
- **LinkedIn**: Apify handles rate limiting automatically

## 📈 Optimization Tips

1. **Adjust Search Parameters**:
   - Use specific job titles for better matches
   - Experiment with location variations
   - Try different time ranges (r86400, r604800, r2592000)

2. **Improve Email Detection**:
   - Monitor which emails are found vs missed
   - Update AI prompts based on patterns
   - Consider adding fallback contact methods

3. **Track Success Rates**:
   - Monitor response rates to sent emails
   - A/B test different email templates
   - Keep successful templates for future use

## 📝 Legal Considerations

- Ensure compliance with LinkedIn's Terms of Service
- Respect website scraping policies
- Follow CAN-SPAM Act guidelines for email marketing
- Consider GDPR implications if handling EU data
- Use responsibly and ethically

## 🔐 Security Notes

- Store all API keys securely in n8n credentials
- Regularly rotate API tokens
- Use environment variables for sensitive data
- Monitor for unauthorized access
- Keep n8n instance updated

## 📞 Support

For issues with:
- **n8n**: Check [n8n documentation](https://docs.n8n.io)
- **Apify**: Visit [Apify support](https://help.apify.com)
- **OpenRouter**: Check [OpenRouter docs](https://openrouter.ai/docs)

---

**Disclaimer**: This tool is for educational and personal use. Always respect platform terms of service and local laws regarding automated job applications.