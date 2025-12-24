Affiliate Product Recommendation Bot (AI-Powered)

An AI-driven affiliate intelligence system built using Python and Google Gemini 1.5 Flash API to help marketers identify the most profitable products to promote.

This tool automates affiliate product analysis by evaluating key business factors such as market trends, commission structures, product popularity, price positioning, and estimated ROI. Instead of manually researching dozens of products, users can simply provide product details through the terminal and receive data-driven recommendations within seconds.

🚀 Features

AI-powered product recommendation engine using Google Gemini 1.5 Flash

Multi-factor analysis:

Commission rates

Product pricing

Popularity & trend signals

ROI potential

CLI-based input system for fast execution

Automated ranking of products with clear business justification

Saves hours of manual affiliate research and improves conversion-focused decision making

🛠 Tech Stack

Python

Google Gemini 1.5 Flash API

REST APIs

CLI-based Automation

⚙ How It Works

User inputs a list of products with brief descriptions and commission details.

The bot sends structured prompts to the Gemini API.

AI analyzes each product based on business profitability factors.

Returns a ranked list of recommended products with explanations.

▶ Setup & Run
pip install -r requirements.txt


Insert your Google Gemini API key in affBOT.py:

API_KEY = "YOUR_API_KEY_HERE"


Run the bot:

python affBOT.py


Enter product details in the terminal and wait 5–10 seconds to receive optimized affiliate recommendations.

📈 Use Case

Perfect for affiliate marketers, growth teams, and e-commerce businesses to automate product research and focus on high-ROI opportunities.
