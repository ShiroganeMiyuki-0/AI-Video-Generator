import React, { useState, useEffect, useRef } from 'react';
import { 
  Play, Pause, Download, Share2, Settings, CreditCard, 
  LayoutDashboard, Video, Image as ImageIcon, Type, 
  Music, Mic, Sparkles, Zap, Globe, Check, X, 
  Menu, Bell, LogOut, Moon, Sun, ChevronRight, 
  Loader2, Upload, Wand2, History, FileText, Layers,
  BarChart3, Users, DollarSign, ShieldAlert
} from 'lucide-react';
import { motion, AnimatePresence } from 'framer-motion';

// --- Mock Data & Constants ---

const PLANS = [
  {
    name: "Free",
    price: "$0",
    credits: "5 Credits/mo",
    features: ["720p Resolution", "Watermarked", "Standard Speed", "Community Support"],
    cta: "Get Started",
    popular: false
  },
  {
    name: "Pro",
    price: "$29",
    credits: "100 Credits/mo",
    features: ["4K Resolution", "No Watermark", "Fast Generation", "Priority Support", "Commercial License"],
    cta: "Go Pro",
    popular: true
  },
  {
    name: "Enterprise",
    price: "$99",
    credits: "Unlimited",
    features: ["API Access", "Custom Models", "Dedicated Server", "SLA", "White Labeling"],
    cta: "Contact Sales",
    popular: false
  }
];

const TEMPLATES = [
  { id: 1, title: "YouTube Shorts - Tech Review", category: "Social Media", duration: "60s" },
  { id: 2, title: "Instagram Reel - Travel Vlog", category: "Social Media", duration: "30s" },
  { id: 3, title: "Corporate Explainer", category: "Business", duration: "90s" },
  { id: 4, title: "Kids Story - Bedtime", category: "Education", duration: "120s" },
];

const PROMPT_LIBRARY = [
  { id: 1, category: "Emotional", text: "A cinematic shot of a lonely astronaut looking at Earth from Mars, sunset lighting, 8k resolution." },
  { id: 2, category: "Business", text: "Modern office space with diverse team collaborating, bright natural light, slow motion." },
  { id: 3, category: "Anime", text: "Cyberpunk city street at night, neon lights, anime style, rain falling, detailed background." },
  { id: 4, category: "Nature", text: "Drone footage flying over a lush green forest with a waterfall, misty morning." },
];

// --- Components ---

const Button = ({ children, variant = "primary", className = "", onClick, disabled, icon: Icon }) => {
  const baseStyle = "px-4 py-2 rounded-xl font-medium transition-all duration-200 flex items-center justify-center gap-2 active:scale-95";
  const variants = {
    primary: "bg-gradient-to-r from-blue-600 to-purple-600 text-white hover:shadow-lg hover:shadow-blue-500/30 disabled:opacity-50 disabled:cursor-not-allowed",
    secondary: "bg-white dark:bg-slate-800 text-slate-900 dark:text-white border border-slate-200 dark:border-slate-700 hover:bg-slate-50 dark:hover:bg-slate-700",
    ghost: "text-slate-600 dark:text-slate-400 hover:bg-slate-100 dark:hover:bg-slate-800",
    danger: "bg-red-50 text-red-600 hover:bg-red-100 dark:bg-red-900/20 dark:text-red-400"
  };

  return (
    <button 
      onClick={onClick} 
      disabled={disabled}
      className={`${baseStyle} ${variants[variant]} ${className}`}
    >
      {Icon && <Icon size={18} />}
      {children}
    </button>
  );
};

const Card = ({ children, className = "" }) => (
  <div className={`bg-white dark:bg-slate-800 rounded-2xl border border-slate-100 dark:border-slate-700 shadow-sm ${className}`}>
    {children}
  </div>
);

const Badge = ({ children, color = "blue" }) => {
  const colors = {
    blue: "bg-blue-100 text-blue-700 dark:bg-blue-900/30 dark:text-blue-300",
    purple: "bg-purple-100 text-purple-700 dark:bg-purple-900/30 dark:text-purple-300",
    green: "bg-green-100 text-green-700 dark:bg-green-900/30 dark:text-green-300",
  };
  return (
    <span className={`px-2.5 py-0.5 rounded-full text-xs font-semibold ${colors[color]}`}>
      {children}
    </span>
  );
};

// --- Main Application Component ---

export default function App() {
  // Global State
  const [darkMode, setDarkMode] = useState(true);
  const [isAuthenticated, setIsAuthenticated] = useState(false);
  const [view, setView] = useState('landing'); // landing, auth, dashboard, generator, library, templates, pricing, settings, admin
  const [credits, setCredits] = useState(12);
  
  // Generator State
  const [generationStatus, setGenerationStatus] = useState('idle'); // idle, processing, complete
  const [progress, setProgress] = useState(0);
  const [generatedVideo, setGeneratedVideo] = useState(null);
  
  // Form State
  const [prompt, setPrompt] = useState("");
  const [settings, setSettings] = useState({
    style: 'Cinematic',
    duration: '15s',
    ratio: '16:9',
    voice: 'None',
    subtitles: true,
    music: true
  });

  // Effects
  useEffect(() => {
    if (darkMode) document.documentElement.classList.add('dark');
    else document.documentElement.classList.remove('dark');
  }, [darkMode]);

  const handleLogin = () => {
    setIsAuthenticated(true);
    setView('dashboard');
  };

  const handleGenerate = () => {
    if (!prompt) return;
    if (credits <= 0) {
      alert("Insufficient credits!");
      setView('pricing');
      return;
    }

    setGenerationStatus('processing');
    setProgress(0);
    
    // Simulate generation process
    const interval = setInterval(() => {
      setProgress(prev => {
        if (prev >= 100) {
          clearInterval(interval);
          setGenerationStatus('complete');
          setCredits(c => c - 1);
          // Generate a placeholder video URL or use a static one for demo
          setGeneratedVideo("https://assets.mixkit.co/videos/preview/mixkit-abstract-technology-network-lines-2786-large.mp4"); 
          return 100;
        }
        return prev + 2; // 50 ticks * 50ms = 2.5s approx
      });
    }, 50);
  };

  // --- Views ---

  const LandingPage = () => (
    <div className="min-h-screen bg-slate-50 dark:bg-slate-900 text-slate-900 dark:text-white overflow-hidden">
      {/* Navbar */}
      <nav className="fixed w-full z-50 backdrop-blur-md bg-white/70 dark:bg-slate-900/70 border-b border-slate-200 dark:border-slate-800">
        <div className="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-16 flex items-center justify-between">
          <div className="flex items-center gap-2 cursor-pointer" onClick={() => setView('landing')}>
            <div className="w-8 h-8 bg-gradient-to-br from-blue-500 to-purple-600 rounded-lg flex items-center justify-center">
              <Sparkles className="text-white" size={20} />
            </div>
            <span className="font-bold text-xl tracking-tight">AI Video Studio Pro</span>
          </div>
          <div className="hidden md:flex items-center gap-8 font-medium text-sm text-slate-600 dark:text-slate-300">
            <a href="#" className="hover:text-blue-500 transition-colors">Features</a>
            <a href="#" className="hover:text-blue-500 transition-colors">Pricing</a>
            <a href="#" className="hover:text-blue-500 transition-colors">Showcase</a>
          </div>
          <div className="flex items-center gap-4">
            <Button variant="ghost" onClick={() => setDarkMode(!darkMode)}>
              {darkMode ? <Sun size={20} /> : <Moon size={20} />}
            </Button>
            <Button variant="secondary" onClick={() => setView('auth')}>Log In</Button>
            <Button onClick={() => setView('auth')}>Get Started</Button>
          </div>
        </div>
      </nav>

      {/* Hero */}
      <section className="pt-32 pb-20 px-4 relative">
        <div className="absolute top-0 left-1/2 -translate-x-1/2 w-[1000px] h-[500px] bg-blue-500/20 dark:bg-blue-500/10 blur-[120px] rounded-full pointer-events-none" />
        
        <div className="max-w-4xl mx-auto text-center relative z-10">
          <motion.div 
            initial={{ opacity: 0, y: 20 }}
            animate={{ opacity: 1, y: 0 }}
            className="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-blue-50 dark:bg-blue-900/30 text-blue-600 dark:text-blue-300 text-sm font-medium mb-6 border border-blue-100 dark:border-blue-800"
          >
            <Zap size={14} /> New: 4K Video Generation Available
          </motion.div>
          
          <motion.h1 
            initial={{ opacity: 0, y: 20 }}
            animate={{ opacity: 1, y: 0 }}
            transition={{ delay: 0.1 }}
            className="text-5xl md:text-7xl font-bold tracking-tight mb-6 bg-clip-text text-transparent bg-gradient-to-b from-slate-900 to-slate-600 dark:from-white dark:to-slate-400"
          >
            Create AI Videos <br/> in Seconds
          </motion.h1>
          
          <motion.p 
            initial={{ opacity: 0, y: 20 }}
            animate={{ opacity: 1, y: 0 }}
            transition={{ delay: 0.2 }}
            className="text-lg md:text-xl text-slate-600 dark:text-slate-400 mb-10 max-w-2xl mx-auto"
          >
            Turn text, images, or ideas into stunning professional videos instantly. No editing skills required.
          </motion.p>

          <motion.div 
            initial={{ opacity: 0, scale: 0.95 }}
            animate={{ opacity: 1, scale: 1 }}
            transition={{ delay: 0.3 }}
            className="max-w-2xl mx-auto bg-white dark:bg-slate-800 p-2 rounded-2xl shadow-xl border border-slate-200 dark:border-slate-700 flex flex-col md:flex-row gap-2"
          >
            <input 
              type="text" 
              placeholder="Describe your video idea..." 
              className="flex-1 bg-transparent border-none outline-none px-4 py-3 text-slate-900 dark:text-white placeholder-slate-400"
            />
            <Button onClick={() => setView('auth')} className="md:w-auto w-full">
              Generate Video <Wand2 size={18} />
            </Button>
          </motion.div>

          <div className="mt-12 flex items-center justify-center gap-8 text-slate-500 dark:text-slate-500 grayscale opacity-70">
             {/* Mock Logos */}
             <span className="font-bold text-xl">NETFLIX</span>
             <span className="font-bold text-xl">YOUTUBE</span>
             <span className="font-bold text-xl">TIKTOK</span>
             <span className="font-bold text-xl">META</span>
          </div>
        </div>
      </section>

      {/* Features Grid */}
      <section className="py-20 bg-white dark:bg-slate-900/50">
        <div className="max-w-7xl mx-auto px-4">
          <div className="grid grid-cols-1 md:grid-cols-3 gap-8">
            {[
              { icon: Type, title: "Text to Video", desc: "Simply type your prompt and watch the magic happen." },
              { icon: ImageIcon, title: "Image to Video", desc: "Animate static images into dynamic scenes." },
              { icon: Mic, title: "AI Voiceover", desc: "Natural sounding voices in 50+ languages." },
              { icon: Layers, title: "Scene Generator", desc: "Auto-generate multiple scenes for storytelling." },
              { icon: Music, title: "Auto Sync", desc: "Music and effects perfectly timed to visuals." },
              { icon: Globe, title: "Multi-Language", desc: "Translate and dub videos instantly." },
            ].map((feature, idx) => (
              <Card key={idx} className="p-6 hover:shadow-md transition-shadow">
                <div className="w-12 h-12 bg-blue-50 dark:bg-blue-900/20 rounded-xl flex items-center justify-center text-blue-600 dark:text-blue-400 mb-4">
                  <feature.icon size={24} />
                </div>
                <h3 className="text-xl font-semibold mb-2">{feature.title}</h3>
                <p className="text-slate-600 dark:text-slate-400">{feature.desc}</p>
              </Card>
            ))}
          </div>
        </div>
      </section>

      {/* Pricing Preview */}
      <section className="py-20 px-4">
        <div className="max-w-7xl mx-auto text-center">
          <h2 className="text-3xl font-bold mb-12">Simple Pricing</h2>
          <div className="grid grid-cols-1 md:grid-cols-3 gap-8 max-w-5xl mx-auto">
            {PLANS.map((plan, idx) => (
              <Card key={idx} className={`p-8 relative ${plan.popular ? 'border-blue-500 ring-2 ring-blue-500/20' : ''}`}>
                {plan.popular && (
                  <div className="absolute top-0 left-1/2 -translate-x-1/2 -translate-y-1/2 bg-blue-600 text-white px-3 py-1 rounded-full text-sm font-medium">
                    Most Popular
                  </div>
                )}
                <h3 className="text-xl font-semibold mb-2">{plan.name}</h3>
                <div className="text-4xl font-bold mb-6">{plan.price}<span className="text-lg font-normal text-slate-500">/mo</span></div>
                <ul className="space-y-4 mb-8 text-left">
                  {plan.features.map((feat, i) => (
                    <li key={i} className="flex items-center gap-2 text-slate-600 dark:text-slate-300">
                      <Check size={16} className="text-green-500" /> {feat}
                    </li>
                  ))}
                </ul>
                <Button variant={plan.popular ? 'primary' : 'secondary'} className="w-full" onClick={() => setView('auth')}>
                  {plan.cta}
                </Button>
              </Card>
            ))}
          </div>
        </div>
      </section>

      {/* Footer */}
      <footer className="bg-slate-50 dark:bg-slate-950 py-12 border-t border-slate-200 dark:border-slate-800">
        <div className="max-w-7xl mx-auto px-4 flex flex-col md:flex-row justify-between items-center gap-6">
          <div className="flex items-center gap-2">
            <div className="w-6 h-6 bg-gradient-to-br from-blue-500 to-purple-600 rounded flex items-center justify-center">
              <Sparkles className="text-white" size={14} />
            </div>
            <span className="font-bold">AI Video Studio Pro</span>
          </div>
          <div className="text-slate-500 text-sm">© 2026 AI Video Studio Pro. All rights reserved.</div>
          <div className="flex gap-6 text-slate-500">
            <a href="#" className="hover:text-blue-500">Privacy</a>
            <a href="#" className="hover:text-blue-500">Terms</a>
            <a href="#" className="hover:text-blue-500">Twitter</a>
          </div>
        </div>
      </footer>
    </div>
  );

  const AuthPage = () => (
    <div className="min-h-screen flex items-center justify-center bg-slate-50 dark:bg-slate-900 p-4">
      <Card className="w-full max-w-md p-8">
        <div className="text-center mb-8">
          <div className="w-12 h-12 bg-gradient-to-br from-blue-500 to-purple-600 rounded-xl flex items-center justify-center mx-auto mb-4">
            <Sparkles className="text-white" size={24} />
          </div>
          <h2 className="text-2xl font-bold">Welcome Back</h2>
          <p className="text-slate-500 mt-2">Enter your details to access your workspace</p>
        </div>
        
        <div className="space-y-4">
          <div>
            <label className="block text-sm font-medium mb-1">Email</label>
            <input type="email" className="w-full px-4 py-2 rounded-lg border border-slate-300 dark:border-slate-600 bg-transparent focus:ring-2 focus:ring-blue-500 outline-none" placeholder="name@example.com" />
          </div>
          <div>
            <label className="block text-sm font-medium mb-1">Password</label>
            <input type="password" className="w-full px-4 py-2 rounded-lg border border-slate-300 dark:border-slate-600 bg-transparent focus:ring-2 focus:ring-blue-500 outline-none" placeholder="••••••••" />
          </div>
          <Button className="w-full" onClick={handleLogin}>Sign In</Button>
          
          <div className="relative my-6">
            <div className="absolute inset-0 flex items-center"><div className="w-full border-t border-slate-200 dark:border-slate-700"></div></div>
            <div className="relative flex justify-center text-sm"><span className="px-2 bg-white dark:bg-slate-800 text-slate-500">Or continue with</span></div>
          </div>

          <div className="grid grid-cols-2 gap-4">
            <Button variant="secondary" onClick={handleLogin}>Google</Button>
            <Button variant="secondary" onClick={handleLogin}>GitHub</Button>
          </div>
        </div>
        
        <p className="text-center mt-8 text-sm text-slate-500">
          Don't have an account? <button className="text-blue-500 font-medium hover:underline" onClick={() => {}}>Sign up</button>
        </p>
      </Card>
    </div>
  );

  const DashboardLayout = ({ children }) => {
    const navItems = [
      { id: 'dashboard', label: 'Dashboard', icon: LayoutDashboard },
      { id: 'generator', label: 'Create Video', icon: Video },
      { id: 'library', label: 'My Videos', icon: History },
      { id: 'prompts', label: 'Prompt Library', icon: FileText },
      { id: 'templates', label: 'Templates', icon: Layers },
      { id: 'pricing', label: 'Billing', icon: CreditCard },
      { id: 'admin', label: 'Admin Panel', icon: ShieldAlert }, // Visible for demo
    ];

    return (
      <div className="min-h-screen bg-slate-50 dark:bg-slate-950 flex">
        {/* Sidebar */}
        <aside className="w-64 bg-white dark:bg-slate-900 border-r border-slate-200 dark:border-slate-800 hidden md:flex flex-col fixed h-full z-20">
          <div className="p-6 flex items-center gap-2 border-b border-slate-100 dark:border-slate-800">
            <div className="w-8 h-8 bg-gradient-to-br from-blue-500 to-purple-600 rounded-lg flex items-center justify-center">
              <Sparkles className="text-white" size={18} />
            </div>
            <span className="font-bold text-lg truncate">AI Studio Pro</span>
          </div>
          
          <nav className="flex-1 p-4 space-y-1 overflow-y-auto">
            {navItems.map(item => (
              <button
                key={item.id}
                onClick={() => setView(item.id)}
                className={`w-full flex items-center gap-3 px-4 py-3 rounded-xl text-sm font-medium transition-colors ${
                  view === item.id 
                    ? 'bg-blue-50 dark:bg-blue-900/20 text-blue-600 dark:text-blue-400' 
                    : 'text-slate-600 dark:text-slate-400 hover:bg-slate-50 dark:hover:bg-slate-800'
                }`}
              >
                <item.icon size={18} />
                {item.label}
              </button>
            ))}
          </nav>

          <div className="p-4 border-t border-slate-100 dark:border-slate-800">
            <div className="bg-slate-50 dark:bg-slate-800 rounded-xl p-4 mb-4">
              <div className="flex justify-between text-xs mb-2">
                <span className="font-medium">Credits</span>
                <span className="text-blue-500 font-bold">{credits} left</span>
              </div>
              <div className="w-full bg-slate-200 dark:bg-slate-700 h-2 rounded-full overflow-hidden">
                <div className="bg-blue-500 h-full rounded-full" style={{ width: `${(credits / 20) * 100}%` }}></div>
              </div>
              <button onClick={() => setView('pricing')} className="w-full mt-3 text-xs font-medium text-blue-600 hover:underline">Upgrade Plan</button>
            </div>
            
            <div className="flex items-center gap-3 px-2">
              <div className="w-8 h-8 rounded-full bg-gradient-to-tr from-purple-500 to-pink-500 flex items-center justify-center text-white font-bold text-xs">JD</div>
              <div className="flex-1 min-w-0">
                <p className="text-sm font-medium truncate">John Doe</p>
                <p className="text-xs text-slate-500 truncate">Pro Plan</p>
              </div>
              <button onClick={() => setView('landing')} className="text-slate-400 hover:text-red-500"><LogOut size={16}/></button>
            </div>
          </div>
        </aside>

        {/* Mobile Header */}
        <div className="md:hidden fixed top-0 w-full bg-white dark:bg-slate-900 border-b border-slate-200 dark:border-slate-800 z-30 px-4 h-16 flex items-center justify-between">
           <div className="flex items-center gap-2">
             <Sparkles className="text-blue-500" size={20} />
             <span className="font-bold">AI Studio</span>
           </div>
           <Button variant="ghost" onClick={() => setView('settings')}><Settings size={20}/></Button>
        </div>

        {/* Main Content */}
        <main className="flex-1 md:ml-64 p-4 md:p-8 pt-20 md:pt-8 overflow-y-auto h-screen">
          {children}
        </main>
      </div>
    );
  };

  const DashboardHome = () => (
    <div className="space-y-8">
      <div className="flex justify-between items-end">
        <div>
          <h1 className="text-2xl font-bold">Dashboard</h1>
          <p className="text-slate-500">Welcome back, here's what's happening.</p>
        </div>
        <Button onClick={() => setView('generator')} icon={Video}>New Project</Button>
      </div>

      <div className="grid grid-cols-1 md:grid-cols-3 gap-6">
        <Card className="p-6">
          <div className="flex items-center gap-4">
            <div className="p-3 bg-blue-100 dark:bg-blue-900/30 text-blue-600 rounded-lg"><Video size={24}/></div>
            <div>
              <p className="text-sm text-slate-500">Total Videos</p>
              <p className="text-2xl font-bold">24</p>
            </div>
          </div>
        </Card>
        <Card className="p-6">
          <div className="flex items-center gap-4">
            <div className="p-3 bg-purple-100 dark:bg-purple-900/30 text-purple-600 rounded-lg"><Zap size={24}/></div>
            <div>
              <p className="text-sm text-slate-500">Credits Left</p>
              <p className="text-2xl font-bold">{credits}</p>
            </div>
          </div>
        </Card>
        <Card className="p-6">
          <div className="flex items-center gap-4">
            <div className="p-3 bg-green-100 dark:bg-green-900/30 text-green-600 rounded-lg"><BarChart3 size={24}/></div>
            <div>
              <p className="text-sm text-slate-500">Views Generated</p>
              <p className="text-2xl font-bold">1.2k</p>
            </div>
          </div>
        </Card>
      </div>

      <div>
        <h2 className="text-lg font-semibold mb-4">Recent Projects</h2>
        <div className="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-6">
          {[1, 2, 3, 4].map((i) => (
            <div key={i} className="group relative aspect-video bg-slate-200 dark:bg-slate-800 rounded-xl overflow-hidden cursor-pointer">
               <img src={`https://placehold.co/600x400/1e293b/FFF?text=Video+${i}`} alt="Thumbnail" className="w-full h-full object-cover opacity-80 group-hover:opacity-100 transition-opacity" />
               <div className="absolute inset-0 flex items-center justify-center opacity-0 group-hover:opacity-100 transition-opacity bg-black/20">
                 <Play className="text-white fill-white" size={32} />
               </div>
               <div className="absolute bottom-0 left-0 right-0 p-3 bg-gradient-to-t from-black/80 to-transparent">
                 <p className="text-white text-sm font-medium truncate">Project Title {i}</p>
                 <p className="text-slate-300 text-xs">2 hours ago</p>
               </div>
            </div>
          ))}
        </div>
      </div>
    </div>
  );

  const VideoGenerator = () => (
    <div className="h-full flex flex-col lg:flex-row gap-6">
      {/* Input Panel */}
      <div className="flex-1 flex flex-col gap-6 overflow-y-auto pr-2">
        <div>
          <h2 className="text-xl font-bold mb-1">Create New Video</h2>
          <p className="text-slate-500 text-sm">Describe your vision and let AI do the rest.</p>
        </div>

        <Card className="p-6 space-y-6">
          <div>
            <label className="block text-sm font-medium mb-2">Prompt</label>
            <textarea 
              value={prompt}
              onChange={(e) => setPrompt(e.target.value)}
              className="w-full h-32 px-4 py-3 rounded-xl border border-slate-200 dark:border-slate-700 bg-slate-50 dark:bg-slate-900 focus:ring-2 focus:ring-blue-500 outline-none resize-none"
              placeholder="A futuristic cyberpunk city with neon lights and flying cars, cinematic lighting, 8k resolution..."
            />
            <div className="flex justify-between mt-2">
               <button className="text-xs text-blue-500 flex items-center gap-1 hover:underline"><Wand2 size={12}/> Enhance Prompt</button>
               <span className="text-xs text-slate-400">{prompt.length}/500</span>
            </div>
          </div>

          <div className="grid grid-cols-2 gap-4">
            <div>
              <label className="block text-sm font-medium mb-2">Style</label>
              <select 
                value={settings.style}
                onChange={(e) => setSettings({...settings, style: e.target.value})}
                className="w-full px-3 py-2 rounded-lg border border-slate-200 dark:border-slate-700 bg-transparent"
              >
                <option>Cinematic</option>
                <option>Anime</option>
                <option>Realistic</option>
                <option>3D Render</option>
                <option>Oil Painting</option>
              </select>
            </div>
            <div>
              <label className="block text-sm font-medium mb-2">Aspect Ratio</label>
              <div className="flex bg-slate-100 dark:bg-slate-900 rounded-lg p-1">
                {['16:9', '9:16', '1:1'].map(ratio => (
                  <button
                    key={ratio}
                    onClick={() => setSettings({...settings, ratio})}
                    className={`flex-1 text-xs py-1.5 rounded-md transition-colors ${settings.ratio === ratio ? 'bg-white dark:bg-slate-700 shadow-sm font-medium' : 'text-slate-500'}`}
                  >
                    {ratio}
                  </button>
                ))}
              </div>
            </div>
          </div>

          <div className="grid grid-cols-2 gap-4">
             <div>
               <label className="block text-sm font-medium mb-2">Duration</label>
               <select 
                value={settings.duration}
                onChange={(e) => setSettings({...settings, duration: e.target.value})}
                className="w-full px-3 py-2 rounded-lg border border-slate-200 dark:border-slate-700 bg-transparent"
               >
                 <option>5s</option>
                 <option>15s</option>
                 <option>30s</option>
                 <option>60s</option>
               </select>
             </div>
             <div>
               <label className="block text-sm font-medium mb-2">Voiceover</label>
               <select 
                value={settings.voice}
                onChange={(e) => setSettings({...settings, voice: e.target.value})}
                className="w-full px-3 py-2 rounded-lg border border-slate-200 dark:border-slate-700 bg-transparent"
               >
                 <option>None</option>
                 <option>English (US) - Male</option>
                 <option>English (US) - Female</option>
                 <option>Spanish - Female</option>
               </select>
             </div>
          </div>

          <div className="flex items-center gap-4 pt-2">
             <label className="flex items-center gap-2 cursor-pointer">
               <input type="checkbox" checked={settings.subtitles} onChange={() => setSettings({...settings, subtitles: !settings.subtitles})} className="rounded text-blue-500" />
               <span className="text-sm">Auto Subtitles</span>
             </label>
             <label className="flex items-center gap-2 cursor-pointer">
               <input type="checkbox" checked={settings.music} onChange={() => setSettings({...settings, music: !settings.music})} className="rounded text-blue-500" />
               <span className="text-sm">Background Music</span>
             </label>
          </div>

          <Button 
            className="w-full py-4 text-lg" 
            onClick={handleGenerate}
            disabled={generationStatus === 'processing' || !prompt}
          >
            {generationStatus === 'processing' ? (
              <>Generating... <Loader2 className="animate-spin" /></>
            ) : (
              <>Generate Video <Sparkles size={20} /></>
            )}
          </Button>
        </Card>
      </div>

      {/* Output Panel */}
      <div className="lg:w-[500px] flex flex-col gap-6">
         <Card className="flex-1 bg-black rounded-2xl overflow-hidden relative flex items-center justify-center min-h-[400px]">
            {generationStatus === 'idle' && (
              <div className="text-center text-slate-500 p-8">
                <Video size={48} className="mx-auto mb-4 opacity-50" />
                <p>Your generated video will appear here.</p>
              </div>
            )}
            
            {generationStatus === 'processing' && (
              <div className="w-full max-w-xs text-center">
                <div className="mb-4 relative">
                   <Loader2 size={64} className="animate-spin text-blue-500 mx-auto" />
                   <div className="absolute inset-0 flex items-center justify-center text-xs font-bold">{progress}%</div>
                </div>
                <p className="text-sm text-slate-300 animate-pulse">Creating scenes...</p>
                <div className="w-full bg-slate-800 h-1 mt-4 rounded-full overflow-hidden">
                  <div className="bg-blue-500 h-full transition-all duration-300" style={{ width: `${progress}%` }}></div>
                </div>
              </div>
            )}

            {generationStatus === 'complete' && generatedVideo && (
              <div className="w-full h-full relative group">
                <video 
                  src={generatedVideo} 
                  controls 
                  autoPlay 
                  loop
                  className="w-full h-full object-contain"
                />
                <div className="absolute top-4 right-4 flex gap-2 opacity-0 group-hover:opacity-100 transition-opacity">
                  <Button variant="secondary" className="!p-2"><Download size={18}/></Button>
                  <Button variant="secondary" className="!p-2"><Share2 size={18}/></Button>
                </div>
              </div>
            )}
         </Card>

         {generationStatus === 'complete' && (
           <div className="grid grid-cols-2 gap-4">
             <Button variant="secondary" onClick={() => setGenerationStatus('idle')}>Create Another</Button>
             <Button variant="primary">Save to Library</Button>
           </div>
         )}
      </div>
    </div>
  );

  const PromptLibrary = () => (
    <div className="space-y-6">
       <div className="flex justify-between items-center">
         <h2 className="text-2xl font-bold">Prompt Library</h2>
         <Button icon={Wand2}>Generate Ideas</Button>
       </div>
       
       <div className="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6">
         {PROMPT_LIBRARY.map((item) => (
           <Card key={item.id} className="p-6 hover:border-blue-500 transition-colors group">
             <div className="flex justify-between items-start mb-4">
               <Badge color="purple">{item.category}</Badge>
               <button className="text-slate-400 hover:text-blue-500"><FileText size={18}/></button>
             </div>
             <p className="text-slate-700 dark:text-slate-300 mb-6 line-clamp-3 italic">"{item.text}"</p>
             <Button variant="secondary" className="w-full" onClick={() => {
               setPrompt(item.text);
               setView('generator');
             }}>Use Prompt</Button>
           </Card>
         ))}
       </div>
    </div>
  );

  const Templates = () => (
    <div className="space-y-6">
      <h2 className="text-2xl font-bold">Video Templates</h2>
      <div className="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-6">
        {TEMPLATES.map(t => (
          <Card key={t.id} className="overflow-hidden group cursor-pointer">
            <div className="aspect-[9/16] bg-slate-200 dark:bg-slate-800 relative">
               <div className="absolute inset-0 flex items-center justify-center text-slate-400">
                 <Play size={40} className="opacity-50 group-hover:scale-110 transition-transform"/>
               </div>
               <div className="absolute top-2 right-2 bg-black/60 text-white text-xs px-2 py-1 rounded">{t.duration}</div>
            </div>
            <div className="p-4">
              <h3 className="font-semibold truncate">{t.title}</h3>
              <p className="text-sm text-slate-500">{t.category}</p>
              <Button variant="ghost" className="w-full mt-2 text-sm">Use Template</Button>
            </div>
          </Card>
        ))}
      </div>
    </div>
  );

  const AdminPanel = () => (
    <div className="space-y-6">
      <h2 className="text-2xl font-bold text-red-500 flex items-center gap-2"><ShieldAlert /> Admin Dashboard</h2>
      
      <div className="grid grid-cols-1 md:grid-cols-4 gap-4">
        <Card className="p-4 border-l-4 border-l-blue-500">
          <p className="text-xs text-slate-500 uppercase">Total Users</p>
          <p className="text-2xl font-bold">12,403</p>
        </Card>
        <Card className="p-4 border-l-4 border-l-green-500">
          <p className="text-xs text-slate-500 uppercase">Revenue (Mo)</p>
          <p className="text-2xl font-bold">$42,500</p>
        </Card>
        <Card className="p-4 border-l-4 border-l-purple-500">
          <p className="text-xs text-slate-500 uppercase">Videos Generated</p>
          <p className="text-2xl font-bold">85,200</p>
        </Card>
        <Card className="p-4 border-l-4 border-l-orange-500">
          <p className="text-xs text-slate-500 uppercase">Server Load</p>
          <p className="text-2xl font-bold">34%</p>
        </Card>
      </div>

      <Card className="overflow-hidden">
        <div className="p-4 border-b border-slate-200 dark:border-slate-700 font-semibold">Recent User Activity</div>
        <table className="w-full text-sm text-left">
          <thead className="bg-slate-50 dark:bg-slate-900 text-slate-500">
            <tr>
              <th className="px-4 py-3">User</th>
              <th className="px-4 py-3">Action</th>
              <th className="px-4 py-3">Time</th>
              <th className="px-4 py-3">Status</th>
            </tr>
          </thead>
          <tbody className="divide-y divide-slate-100 dark:divide-slate-800">
            {[1,2,3,4,5].map(i => (
              <tr key={i}>
                <td className="px-4 py-3">user_{100+i}@example.com</td>
                <td className="px-4 py-3">Generated Video (4K)</td>
                <td className="px-4 py-3">2 mins ago</td>
                <td className="px-4 py-3"><span className="text-green-500">Success</span></td>
              </tr>
            ))}
          </tbody>
        </table>
      </Card>
    </div>
  );

  const PricingPage = () => (
     <div className="max-w-5xl mx-auto">
       <div className="text-center mb-12">
         <h2 className="text-3xl font-bold mb-4">Upgrade Your Plan</h2>
         <p className="text-slate-500">Unlock higher resolution, faster generation, and more credits.</p>
       </div>
       <div className="grid grid-cols-1 md:grid-cols-3 gap-8">
          {PLANS.map((plan, idx) => (
            <Card key={idx} className={`p-8 relative flex flex-col ${plan.popular ? 'border-blue-500 ring-2 ring-blue-500/20 scale-105 z-10' : ''}`}>
              {plan.popular && (
                <div className="absolute top-0 left-1/2 -translate-x-1/2 -translate-y-1/2 bg-blue-600 text-white px-3 py-1 rounded-full text-sm font-medium">
                  Best Value
                </div>
              )}
              <h3 className="text-xl font-semibold mb-2">{plan.name}</h3>
              <div className="text-4xl font-bold mb-6">{plan.price}<span className="text-lg font-normal text-slate-500">/mo</span></div>
              <ul className="space-y-4 mb-8 flex-1">
                {plan.features.map((feat, i) => (
                  <li key={i} className="flex items-center gap-2 text-slate-600 dark:text-slate-300">
                    <Check size={16} className="text-green-500" /> {feat}
                  </li>
                ))}
              </ul>
              <Button variant={plan.popular ? 'primary' : 'secondary'} className="w-full">
                {plan.cta}
              </Button>
            </Card>
          ))}
       </div>
     </div>
  );

  // --- View Routing ---

  if (!isAuthenticated) {
    return view === 'auth' ? <AuthPage /> : <LandingPage />;
  }

  return (
    <DashboardLayout>
      <AnimatePresence mode="wait">
        <motion.div
          key={view}
          initial={{ opacity: 0, y: 10 }}
          animate={{ opacity: 1, y: 0 }}
          exit={{ opacity: 0, y: -10 }}
          transition={{ duration: 0.2 }}
        >
          {view === 'dashboard' && <DashboardHome />}
          {view === 'generator' && <VideoGenerator />}
          {view === 'library' && <div className="text-center py-20 text-slate-500">My Videos Library (Coming Soon)</div>}
          {view === 'prompts' && <PromptLibrary />}
          {view === 'templates' && <Templates />}
          {view === 'pricing' && <PricingPage />}
          {view === 'admin' && <AdminPanel />}
          {view === 'settings' && <div className="text-center py-20 text-slate-500">Settings Panel (Coming Soon)</div>}
        </motion.div>
      </AnimatePresence>
    </DashboardLayout>
  );
}
