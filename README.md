<div align="center">
  <img src="https://images.unsplash.com/photo-1460925895917-afdab827c52f?auto=format&fit=crop&q=80&w=1200" alt="Marketing AI Agent" width="100%" style="border-radius: 10px;">
  
  <br><br>
  
  <h1>🚀 Full-Stack Marketing AI Agent (n8n)</h1>
  <p><b>An absolutely autonomous, LangChain-powered Chief Marketing Officer built entirely in n8n.</b></p>

  <a href="https://n8n.io"><img src="https://img.shields.io/badge/n8n-Workflow-ff6600?style=for-the-badge&logo=n8n&logoColor=white" alt="n8n"></a>
  <a href="https://groq.com"><img src="https://img.shields.io/badge/Groq-Llama_3-f55036?style=for-the-badge" alt="Groq"></a>
  <a href="#"><img src="https://img.shields.io/badge/LangChain-Agents-blue?style=for-the-badge" alt="LangChain"></a>
</div>

<br>

## 💡 What I Built
I designed this agent to completely replace a traditional marketing department for my clients. Instead of just "generating text," I built a custom **Agentic Workflow** in n8n where the AI acts as a central brain. 

When given a brand or product name, it autonomously triggers **5 specialized tools** that I engineered to handle the entire lifecycle of a marketing campaign—from deep brand analysis to generating dynamic product images and calculating final ROI.

---

## 🛠️ How It Works (The 5 Tools)

I equipped the central agent with the following custom-built LangChain tools:

1. 🧠 **Brand & Product Analyzer:** I programmed this tool to run first. It analyzes the target brand/product, deducing the core demographic, tone of voice, and Unique Selling Propositions (USPs).
2. 🗓️ **Marketing Plan Generator:** Uses the brand analysis to architect a 30-day, omni-channel strategic campaign (Teaser, Launch, Engagement, Retargeting).
3. ✍️ **Platform Copywriter:** Simultaneously auto-generates highly-tailored, viral posts specifically formatted for **Facebook, TikTok, Instagram, and LinkedIn**.
4. 🎨 **Product Image Designer:** Hooks into a completely free, fast AI Image API (Pollinations) to instantly render **3 distinct 8K virtual product mockups** (Studio lighting, Lifestyle outdoor, and Flat-lay) directly in the chat interface!
5. 📊 **Campaign Analytics Reporter:** Once the campaign is conceptualized, this tool simulates the actual financial deployment. It calculates Total Ad Spend, ROAS, Gross Sales, and Final Profit Margins.

---

## ⚙️ Requirements

Before you can run my workflow, you will need:
- An active [n8n](https://n8n.io/) instance (Cloud or Self-Hosted).
- A free **Groq API Key** (for lightning-fast Llama-3 processing).
- The `Marketing_AI_Agent_Workflow.json` file.

*(Note: The AI Image generation is entirely free and does not require an OpenAI/DALL-E key, as I have natively routed it through the Pollinations API).*

---

## 🚀 Setup & Installation

I made the setup process incredibly simple:

1. **Import the Workflow:** 
   - Open your n8n workspace.
   - Go to `Workflows` -> `Import from File`.
   - Select my `Marketing_AI_Agent_Workflow.json` file.
2. **Connect Groq:**
   - Double-click the **Groq Chat Model** node attached to the agent.
   - Click `Credential for Groq API` and paste your free Groq API key.
3. **Start Chatting!**
   - Click the **Chat** button floating at the bottom right of your n8n canvas.
   - Type a prompt like: *"I am launching a new futuristic smart coffee mug called 'BrewAI'. Create a full marketing campaign for it."*
   - Watch the agent seamlessly trigger all 5 of my custom tools and return a comprehensive marketing package!

---

<div align="center">
  <i>Designed and engineered with ❤️</i>
</div>
