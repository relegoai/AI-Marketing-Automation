# AI Marketing Automation Workflow

An intelligent n8n workflow that automatically generates and publishes cross-platform marketing content using AI. This workflow creates LinkedIn posts and Twitter/X tweets for your services, running on a scheduled basis to maintain consistent social media presence.

## 🎯 What This Workflow Does

1. **Automatically triggers** every 8 hours
2. **Selects a random service** from your predefined service portfolio
3. **Generates LinkedIn content** using AI with brand-specific voice and requirements
4. **Creates Twitter/X content** by converting the LinkedIn post to tweet format
5. **Publishes to both platforms** simultaneously
6. **Sanitizes text** to ensure proper formatting across platforms

## 🏗️ Workflow Architecture

```
Schedule Trigger (8h) → Service Selection → AI Content Generation → Platform Publishing
                                              ↓
                                    LinkedIn Post ← Text Sanitizer
                                              ↓
                                    Twitter Conversion → Text Sanitizer → Tweet
```

## 📋 Prerequisites

### Required n8n Nodes
- **Core Nodes**: Schedule Trigger, Code, HTTP Request
- **AI Nodes**: `@n8n/n8n-nodes-langchain` (AI Agent, OpenAI Chat Model, Memory)
- **Social Media Nodes**: LinkedIn, Twitter/X

### Required API Credentials
- **OpenAI API Key** - For content generation
- **LinkedIn OAuth2 API** - For posting to LinkedIn
- **Twitter/X OAuth2 API** - For posting to Twitter/X

### Required Services
- n8n instance (self-hosted or cloud)
- OpenAI account with API access
- LinkedIn Developer account
- Twitter/X Developer account

## 🚀 Setup Instructions

### 1. Import the Workflow
1. Copy the contents of `Marketing Workflow.json`
2. In n8n, go to **Workflows** → **Import from JSON**
3. Paste the JSON content and import

### 2. Configure API Credentials

#### OpenAI API
1. Go to **Settings** → **Credentials** → **Add Credential**
2. Select **OpenAI**
3. Enter your OpenAI API key
4. Name it "OpenAI API Key"

#### LinkedIn API
1. Create a LinkedIn Developer app at [LinkedIn Developer Platform](https://developer.linkedin.com/)
2. Configure OAuth2 settings
3. In n8n: **Settings** → **Credentials** → **LinkedIn OAuth2 API**
4. Enter your Client ID, Client Secret, and complete OAuth flow
5. Name it "LinkedIn account"

#### Twitter/X API
1. Create a Twitter Developer app at [Twitter Developer Portal](https://developer.twitter.com/)
2. Generate OAuth 2.0 credentials
3. In n8n: **Settings** → **Credentials** → **Twitter OAuth2 API**
4. Configure OAuth2 settings
5. Name it "X/Twitter API"

### 3. Customize Your Services

Edit the `Services1` node to include your own services. The current structure includes:

```javascript
{
  "service": "Your Service Name",
  "description": "Detailed description of what you offer",
  "audience": "Target audience description",
  "angle": "marketing-angle-keyword"
}
```

### 4. Customize Brand Voice

Modify the system messages in both AI Agent nodes to match your brand:

**LinkedIn AI Agent** - Update the system message with:
- Your company name and services
- Your brand voice characteristics
- Words/phrases to avoid
- Specific requirements

**Twitter AI Agent** - Adjust for your Twitter voice:
- Platform-specific tone
- Character limits
- Engagement style

### 5. Set LinkedIn Person ID

In the "Create a post" node, update the `person` parameter with your LinkedIn profile ID:
```json
"person": "YOUR_LINKEDIN_PERSON_ID"
```

To find your LinkedIn Person ID:
1. Use LinkedIn API to get your profile information
2. Or check n8n's LinkedIn node documentation for guidance

## ⚙️ Configuration Options

### Schedule Frequency
Default: Every 8 hours
- Modify the `Schedule Trigger1` node interval
- Options: minutes, hours, days, weeks

### Content Variations
The workflow includes 15 different service/audience/angle combinations:
- **MVP Launch Package** (5 variations)
- **Custom AI Assistants** (5 variations)  
- **AI Development & Automation** (5 variations)

### Memory System
- Uses window buffer memory to maintain context
- Prevents repetitive content
- Configurable context window (default: 20 messages)

## 🔧 Customization Guide

### Adding New Services
1. Edit the `Services1` code node
2. Add new service objects to the array
3. Follow the existing structure for consistency

### Modifying Content Requirements
Update the prompt text in AI Agent nodes to change:
- Post length requirements
- Formatting preferences
- Call-to-action styles
- Hashtag usage

### Platform-Specific Adjustments
Each platform has text sanitizers that:
- Replace special characters
- Normalize spacing
- Clean up formatting issues

## 🔍 Monitoring & Debugging

### Execution Logs
- Check n8n execution history for run details
- Monitor API response codes
- Review generated content before posting

### Common Issues
1. **API Rate Limits**: Adjust schedule frequency if hitting limits
2. **Content Rejection**: Review platform posting guidelines
3. **Memory Overflow**: Reduce context window if needed

### Testing
1. Disable the schedule trigger temporarily
2. Use manual execution to test individual components
3. Check each node's output data

## 📊 Content Strategy

### LinkedIn Posts
- 3-4 short paragraphs (2-3 lines each)
- Under 200 words
- Pain point → solution → engagement question
- 2-3 relevant hashtags
- Professional tone

### Twitter/X Tweets
- Under 280 characters
- Punchy and scroll-stopping
- No hashtags
- Conversational tone
- Single tweet format

## 🛡️ Security Notes

- All credential IDs have been removed from this public version
- Set up your own API credentials securely
- Review n8n security best practices
- Consider rate limiting and usage monitoring

## 📝 License

This workflow is provided as-is for educational and commercial use. Customize according to your needs and platform terms of service.

## 🤝 Contributing

Feel free to:
- Fork and improve the workflow
- Add new service templates
- Enhance the AI prompts
- Create platform-specific optimizations

## 📞 Support

For questions about this workflow:
1. Check n8n community forums
2. Review platform-specific API documentation
3. Test individual nodes for troubleshooting

---

**Built by Relego AI Solutions** - Specializing in AI automation and development workflows.