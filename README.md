# Research Pro 📚

> An AI-powered platform for exploring machine learning and AI research papers with intelligent summarization, visual explanations, and insightful analysis.

[![Next.js](https://img.shields.io/badge/Next.js-14+-black?logo=next.js)](https://nextjs.org/)
[![License](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](CONTRIBUTING.md)

## 🌟 Overview

Research Pro transforms complex AI and machine learning research papers into accessible, digestible content. Whether you're a researcher, student, or AI enthusiast, Research Pro helps you understand cutting-edge papers through:

- **Intelligent Summarization**: Get the key insights from papers in minutes
- **Visual Explanations**: Complex concepts illustrated through clear diagrams and visualizations
- **Structured Analysis**: Breaking down methodology, results, and implications
- **Blog Interface**: Browse and discover papers in a clean, reader-friendly format
- **Admin Dashboard**: Manage content, papers, and analytics

## ✨ Features

### For Readers
- 📖 **Paper Library**: Browse curated AI/ML research papers
- 🔍 **Smart Search**: Find papers by topic, author, or keywords
- 📊 **Visual Insights**: Charts, diagrams, and infographics explaining key concepts
- 💡 **TL;DR Summaries**: Quick overviews for busy professionals
- 🏷️ **Topic Tags**: Organized by research areas (NLP, Computer Vision, RL, etc.)

### For Admins
- ✏️ **Content Management**: Add, edit, and publish paper analyses
- 📈 **Analytics Dashboard**: Track popular papers and user engagement
- 🎨 **Rich Editor**: Create engaging visualizations and explanations
- 👥 **User Management**: Handle permissions and access control

## 🚀 Getting Started

### Prerequisites

- Node.js 18+ 
- npm or yarn
- Git

### Installation

1. **Clone the repository**
```bash
git clone https://github.com/yourusername/research-pro.git
cd research-pro
```

2. **Install dependencies**
```bash
npm install
# or
yarn install
```

3. **Set up environment variables**
```bash
cp .env.example .env.local
```

Edit `.env.local` with your configuration:
```env
DATABASE_URL=your_database_url
NEXT_PUBLIC_API_URL=http://localhost:3000
NEXTAUTH_SECRET=your_secret_key
NEXTAUTH_URL=http://localhost:3000
```

4. **Run database migrations**
```bash
npm run db:migrate
```

5. **Start the development server**
```bash
npm run dev
```

Visit [http://localhost:3000](http://localhost:3000) to see your application.

## 📁 Project Structure

```
research-pro/
├── app/                    # Next.js 14 app directory
│   ├── (blog)/            # Public blog routes
│   │   ├── page.tsx       # Homepage with paper list
│   │   ├── paper/         # Individual paper pages
│   │   └── layout.tsx     # Blog layout
│   ├── admin/             # Admin dashboard
│   │   ├── papers/        # Paper management
│   │   ├── analytics/     # Analytics dashboard
│   │   └── layout.tsx     # Admin layout
│   └── api/               # API routes
├── components/            # Reusable components
│   ├── ui/               # UI components
│   ├── paper/            # Paper-specific components
│   └── visualizations/   # Chart and diagram components
├── lib/                   # Utility functions
├── public/               # Static assets
└── styles/               # Global styles
```

## 🛠️ Tech Stack

- **Framework**: [Next.js 14](https://nextjs.org/) with App Router
- **Language**: TypeScript
- **Styling**: Tailwind CSS
- **Database**: PostgreSQL with Prisma ORM
- **Authentication**: NextAuth.js
- **Visualization**: D3.js / Recharts
- **Deployment**: Vercel

## 📝 Usage

### Adding a New Paper

1. Navigate to `/admin/papers/new`
2. Fill in paper details (title, authors, abstract, PDF link)
3. Write your summary and analysis
4. Add visualizations using the visual editor
5. Publish or save as draft

### Creating Visualizations

Research Pro supports multiple visualization types:
- Architecture diagrams
- Performance charts
- Methodology flowcharts
- Comparison tables
- Interactive demos

## 🤝 Contributing

We welcome contributions! Please see our [Contributing Guide](CONTRIBUTING.md) for details.

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🙏 Acknowledgments

- Research papers from [arXiv](https://arxiv.org/)
- Open source AI/ML community
- Contributors and maintainers

## 📧 Contact

- Project Link: [https://github.com/yourusername/research-pro](https://github.com/yourusername/research-pro)
- Issues: [https://github.com/yourusername/research-pro/issues](https://github.com/yourusername/research-pro/issues)

---

Made with ❤️ by the Research Pro team