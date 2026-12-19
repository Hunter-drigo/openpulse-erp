OpenPulse ERP 🚀

Open-source, self-hosted ERP & historical marketplace intelligence engine for global e-commerce sellers.



📖 Overview

OpenPulse ERP bridges the gap between multi-channel e-commerce operations and deep competitive analytics. Currently, sellers operating across global marketplaces (such as Mercado Livre, Amazon, and Shopee) must pay for fragmented, closed-source ERPs and expensive price-tracking tools (like Keepa).
OpenPulse unifies inventory/order management with a time-series market intelligence engine in a single, self-hosted stack—giving sellers and developers full data ownership without vendor lock-in.

✨ Core Features (Planned & In-Progress)


📦 Unified Multi-Marketplace ERP

• Real-Time Inventory Sync: Centralized stock control with automated safety-stock buffers across multiple sales channels.
• Order & Fulfillment Pipeline: Unified dashboard to process orders, track logistics statuses, and handle multi-warehouse operations.
• Modular Connector Architecture: Plugin-based adapters for REST/Webhook integrations with Mercado Livre, Amazon SP-API, and Shopee Open Platform.

📈 Keepa-Style Market Intelligence

• Historical Price & Buy Box Tracking: Time-series ingestion workers recording price fluctuations, promotional badges, and Buy Box winners over time.
• Competitor Stock & Velocity Estimators: Track listing stock variations to estimate daily sales velocity and market demand.
• Margin & Fee Calculators: Automated breakdown of marketplace commissions, fulfillment fees, and net profit per SKU.

🏗️ Proposed Architecture

Mostrar código
Baixar SVG do diagrama
• Backend: Node.js / TypeScript (or Python workers for data ingestion)
• Database: PostgreSQL + TimescaleDB (for high-frequency price/stock history) + Redis (queues & rate-limiting)
• Frontend: Next.js, Tailwind CSS, and Apache ECharts for interactive historical graphs
• Deployment: One-command docker-compose up for easy self-hosting

🗺️ Roadmap

• [x] Project architecture & database schema design
• [ ] Phase 1: Dockerized core setup + PostgreSQL/TimescaleDB initialization
• [ ] Phase 2: First marketplace connector (Mercado Livre OAuth, catalog & stock sync)
• [ ] Phase 3: Keepa-style historical price & Buy Box tracking worker
• [ ] Phase 4: Web dashboard with interactive price history charts & profit analytics
• [ ] Phase 5: Amazon SP-API & Shopee connectors + public plugin SDK

🤝 Contributing

Contributions are welcome! Since the project is in its early architecture phase, feel free to open an Issue to discuss connector designs, database optimizations, or feature requests before submitting a Pull Request.
1. Fork the repository
2. Create your feature branch (git checkout -b feature/amazing-connector)
3. Commit your changes (git commit -m 'Add new marketplace connector')
4. Push to the branch (git push origin feature/amazing-connector)
5. Open a Pull Request

📄 License

Distributed under the MIT License. See LICENSE for more information.
