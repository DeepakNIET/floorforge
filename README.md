# FloorForge

## 📖 Description

FloorForge is an AI-powered architectural visualization application that transforms 2D floor plans into stunning 3D renders. Built with modern web technologies, it leverages advanced AI models to provide architects, designers, and enthusiasts with instant, photorealistic visualizations of their floor plans.

## ✨ Features

- **AI-Powered Rendering**: Convert 2D floor plans to 3D visualizations using cutting-edge AI
- **Real-time Preview**: Instant side-by-side comparison of original and rendered designs
- **Cloud Storage**: Secure, permanent hosting for your projects and renders
- **User Authentication**: Sign in with Puter for personalized project management
- **Download Support**: Export your 3D renders as high-quality images
- **Responsive Design**: Works seamlessly across desktop and mobile devices

## 🛠️ Tech Stack

- **Frontend**: React 19, TypeScript, Tailwind CSS
- **Build Tool**: Vite
- **Icons**: Lucide React
- **Backend Services**: Puter (cloud storage, AI models, KV database)
- **AI Models**: Claude (Anthropic), Gemini (Google)
- **Routing**: React Router 7

## 🚀 Installation

### Prerequisites

- Node.js (v18 or higher)
- npm or yarn
- Git

### Setup

1. **Clone the repository**

   ```bash
   git clone https://github.com/yourusername/floorforge.git
   cd floorforge
   ```

2. **Install dependencies**

   ```bash
   npm install
   ```

3. **Environment Setup**
   Create a `.env` file in the root directory:

   ```env
   VITE_PUTER_WORKER_URL=your_puter_worker_url_here
   ```

   Get your Puter credentials from [Puter.com](https://puter.com).

4. **Start the development server**

   ```bash
   npm run dev
   ```

5. Open [http://localhost:5173](http://localhost:5173) in your browser

## 📖 Usage

1. **Sign In**: Click the "Log In" button to authenticate with Puter
2. **Upload Floor Plan**: Use the upload interface to add your 2D floor plan image
3. **Generate 3D Render**: Click "Generate" to create an AI-powered 3D visualization
4. **Compare & Download**: View the side-by-side comparison and download your render

## 📁 Project Structure

```
floorforge/
├── app/
│   ├── routes/
│   │   ├── home.tsx
│   │   └── visualizer.$id.tsx
│   ├── root.tsx
│   ├── routes.ts
│   └── root.tsx
├── components/
│   ├── Navbar.tsx
│   ├── Upload.tsx
│   └── ui/
│       └── Button.tsx
├── lib/
│   ├── ai.action.ts
│   ├── constants.ts
│   ├── puter.action.ts
│   ├── puter.hosting.ts
│   ├── puter.worker.js
│   └── utils.ts
├── public/
└── package.json
```

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

1. Fork the project
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🙏 Acknowledgments

- [Puter](https://puter.com) for cloud infrastructure and AI services
- [Lucide](https://lucide.dev) for beautiful icons
- [Tailwind CSS](https://tailwindcss.com) for styling
- [React](https://react.dev) for the UI framework
