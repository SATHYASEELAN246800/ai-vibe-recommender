
# AI Tool Pulse 🚀

[Live Demo](https://sathyaseelan6381.databutton.app/ai-tool-pulse) | [Databutton Project Workspace](https://databutton.com/projects/4814020b-82e2-4f81-8b4d-3d1b4b47b59e/ui/App/build)

---

## Overview

**AI Tool Pulse** is an MVP-level AI Recommendation Engine built with **Databutton AI**, designed to dynamically aggregate, categorize, and recommend AI and vibe coding tools across multiple domains including **Data Science, Full Stack, Design, Marketing, Sales, LLMs, and more**.  

The system continuously fetches new tools from platforms like **Bolt.new, Lovable.dev, Tempo, Cosmic.new, Base44, Bubble.ai, Spnix.ai**, and other AI directories, providing real-time recommendations based on custom use cases.  

This project serves as a **central hub** for discovering trending AI tools and building a **personalized AI workflow** efficiently.

---

## Features ✨

- Real-time aggregation of **1000+ AI tools** from multiple sources  
- Categorization across domains: **Arts, Design, Marketing, Sales, IT, Full Stack, Data Science, LLMs**  
- Search and filter tools by **category, pricing (free/freemium/paid), tags, and popularity**  
- Automatic updates of new tools in real-time via API integrations  
- **Official documentation links** fetched for each tool  
- User-friendly, **responsive UI** with dark/light mode support  
- Ability to **favorite tools** and save watchlists  
- Admin panel for managing tools and ingestion  
- **Self-learning recommendation engine** to suggest best tools per user use case  

---

## Tech Stack 🛠️

**Frontend:**  
- React.js  
- Tailwind CSS (responsive and modern UI)  

**Backend:**  
- Python (Databutton Functions)  
- Firebase / Firestore (real-time database and auth)  

**AI Layer:**  
- LangChain (tool summarization & recommendation logic)  
- OpenAI GPT API (intelligent insights & categorization)  
- Hugging Face models (classification, tagging, and enrichment)  

**Integrations:**  
- Real-time tool fetch from: Bolt.new, Lovable.dev, Tempo, Cosmic.new, Base44, Bubble.ai, Spnix.ai, GitHub, Product Hunt, AI directories (e.g., FutureTools)  

**DevOps / Deployment:**  
- Hosted on Databutton AI platform  
- Docker-ready (for future local deployment)  
- CI/CD ready via Databutton automation  

**Utilities / Enhancements:**  
- WebSocket for real-time updates  
- Firebase Auth (OAuth Google/GitHub + email login)  
- Cron jobs for scheduled ingestion  
- Tailwind-based responsive UI components  
- API endpoints for external integrations  

---

## Screenshots

![Dashboard](screenshots/dashboard.png)  
![Tool Detail](screenshots/tool-detail.png)  
![Search & Filters](screenshots/search-filters.png)  

---

## Getting Started ⚡

### Prerequisites

- Node.js >= 18.x  
- Python >= 3.10  
- Databutton account  

### Local Setup

1. **Clone the repo**  
```bash
git clone https://github.com/<your-username>/vibehub-ai-recommender.git
cd vibehub-ai-recommender
````

2. **Install Frontend Dependencies**

```bash
cd frontend
npm install
npm run dev
```

3. **Setup Backend (Databutton Functions)**

```bash
cd backend
pip install -r requirements.txt
# Configure Databutton Functions environment
```

4. **Configure Firebase**

* Setup Firestore and Auth credentials in `.env.local`

```env
FIREBASE_API_KEY=your_api_key
FIREBASE_PROJECT_ID=your_project_id
FIREBASE_AUTH_DOMAIN=your_auth_domain
```

5. **Run the Application Locally**

```bash
# Frontend
npm run dev
# Backend (Databutton Functions)
databutton run
```

---

## Usage

* Open the [Live Demo](https://sathyaseelan6381.databutton.app/ai-tool-pulse)
* Explore AI tools by categories or search by keywords
* Click on any tool to view full documentation and official links
* Add tools to your favorites or watchlist for personal tracking

---

## Future Enhancements 🚀

* Add **personalized recommendations** based on user behavior
* Integrate **more AI directories** and third-party APIs
* Export favorites and watchlists as **CSV/PDF**
* Advanced analytics dashboard for usage trends and tool popularity
* Progressive Web App (PWA) support for offline usage

---

## Contribution 🤝

Contributions are welcome! Please follow the steps below:

1. Fork the repository
2. Create a new branch (`git checkout -b feature-name`)
3. Commit your changes (`git commit -m 'Add new feature'`)
4. Push to the branch (`git push origin feature-name`)
5. Open a Pull Request

---

## License

This project is **MIT Licensed**. See [LICENSE](LICENSE) for more details.

---

## Contact

**Author:** Sathya Seelan
**Email:** [sathya@example.com](mailto:sathya@example.com)
**LinkedIn:** [https://www.linkedin.com/in/sathyaseelan](https://www.linkedin.com/in/sathyaseelan)
**Project Live:** [https://sathyaseelan6381.databutton.app/ai-tool-pulse](https://sathyaseelan6381.databutton.app/ai-tool-pulse)
**Databutton Workspace:** [https://databutton.com/projects/4814020b-82e2-4f81-8b4d-3d1b4b47b59e/ui/App/build](https://databutton.com/projects/4814020b-82e2-4f81-8b4d-3d1b4b47b59e/ui/App/build)

---

## Acknowledgements 🙏

* Databutton AI for platform and hosting
* Tailwind CSS & React for UI
* OpenAI GPT & Hugging Face for AI integrations
* Bolt.new, Lovable.dev, Base44, Tempo, Cosmic.new, Bubble.ai, Spnix.ai for inspiring vibe coding tools

---

```
