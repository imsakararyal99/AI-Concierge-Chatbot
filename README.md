---

## 🗺️ Architecture: today vs. planned

![Resort AI and cloud architecture](./assets/resort-architecture.png)

**Live today:** Guests interact with an OpenAI-powered concierge chatbot directly on [hnresort.com](https://hnresort.com).

**Planned migration:** Moving inquiry handling to a serverless AWS pipeline — API Gateway → Lambda → DynamoDB — to reduce cost and improve scalability as the resort grows.
