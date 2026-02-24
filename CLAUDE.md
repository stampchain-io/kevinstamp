# 🚀 KEVIN Stamp - SEO-Optimized Mystery Website

**KEVIN Stamp** is an SEO-optimized cyberpunk-themed full-stack website dedicated to the mysterious KEVIN Bitcoin Stamp phenomenon, featuring live token data, community galleries, and the complete collection of 104 self-replicating stamps.

**Quick Reference Docs**:
- **Main README**: [README.md](mdc:README.md) - Comprehensive project documentation
- **Cursor Rules**: [.cursorrules](mdc:.cursorrules) - Cursor IDE project guidelines
- **Cursor Settings**: [.cursor/settings.json](mdc:.cursor/settings.json) - IDE configuration

## 🎯 **Project Context**

### **Mission Statement**
SEO-optimized showcase for KEVIN Bitcoin Stamps (#4258-#18430), the mysterious self-replicating digital artifacts in the Bitcoin ecosystem, targeting keywords: "Bitcoin mysteries", "digital legends", "OG memes", and "Bitcoin lore".

### **Development Standards**
- **Node.js 18+** (LTS recommended)
- **React 18** with TypeScript strict mode
- **Tailwind CSS** with custom Kevin theme
- **Express.js** backend with PostgreSQL
- **SEO-first** architecture with meta tags, structured data, and performance optimization
- **Testing**: Comprehensive validation before deployment

## 📊 **Architecture Overview**

### **Core Components**

```
kevinstamp/
├── client/                          # React 18 frontend
│   ├── src/
│   │   ├── pages/                   # Route components
│   │   ├── components/              # Reusable UI components
│   │   ├── lib/                     # Utilities and contexts
│   │   └── data/                    # Static data
│   └── public/                      # Static assets
├── server/                          # Express.js backend
│   ├── index.ts                     # Server entry point
│   └── routes/                      # API routes
├── shared/                          # Shared types/schemas
│   └── schema.ts                    # Database schema
└── .cursor/                         # Cursor IDE configuration
```

### **Key Features**

**Frontend Features**:
- **Live Token Data**: Real-time KEVIN token statistics from SuperEX
- **Stamp Gallery**: Complete collection of 104 mysterious stamps (#4258-#18430)
- **Community Gallery**: Live memes from Kevin Depot
- **Multi-language**: English and Chinese support
- **Responsive Design**: Mobile-first cyberpunk theme
- **Matrix Rain**: Terminal-style animations

**SEO & Performance**:
- **Advanced Meta Tags**: Comprehensive meta tags with targeted keywords
- **JSON-LD Structured Data**: KEVIN token and website schema
- **Open Graph & Twitter Cards**: Optimal social sharing
- **Core Web Vitals**: Optimized with lazy loading, resource hints
- **XML Sitemap**: Image sitemaps for stamp collections
- **Analytics**: Google Analytics 4, Microsoft Clarity, Web Vitals monitoring

**Backend API**:
- `/api/stamps` - Complete Kevin stamp collection
- `/api/token` - Live KEVIN token data from exchanges
- `/api/community` - Live memes from Kevin Depot
- `/api/kevin-inquiry` - Exclusive stamp acquisition inquiries

## 🛠️ **Development Workflow**

**See [README.md](mdc:README.md) for:**
- Installation and setup
- Development server commands
- Production build process
- Replit deployment workflow

### **Common Commands**

```bash
# Development
npm install                # Install dependencies
npm run dev               # Start development server (http://localhost:5000)
npm run check             # TypeScript compilation check

# Production
npm run build             # Production build (Vite + esbuild)
npm start                 # Start production server

# Database
npm run db:push           # Push schema changes to PostgreSQL
```

### **Tech Stack**

**Frontend**:
- React 18 with TypeScript
- Tailwind CSS with custom theme
- React Query for data fetching
- shadcn/ui component library
- Orbitron & Share Tech Mono fonts

**Backend**:
- Express.js server
- Drizzle ORM with PostgreSQL (Neon)
- TypeScript strict mode

**Build Tools**:
- Vite for frontend bundling
- esbuild for backend bundling
- tsx for development hot reload

## 🎨 **Design System**

### **Kevin Theme Colors**

```css
--kevin-orange: #ff6b35;
--kevin-charcoal: #2d3748;
--kevin-graphite: #1a202c;
--kevin-neon: #00ff88;
--kevin-magenta: #ff0080;
--kevin-cyan: #00ffff;
```

### **Typography**
- **Headings**: Orbitron (pixel font)
- **Code/Terminal**: Share Tech Mono
- **Body**: System font stack

### **Component Library**
- shadcn/ui base components
- Custom pixel-art styling
- Matrix rain animations
- Terminal-style interfaces

## 🔧 **Configuration**

### **Environment Variables**

```bash
# Server
PORT=5000                              # Server port
NODE_ENV=development                   # Environment

# Database
DATABASE_URL=your_neon_postgres_url    # PostgreSQL connection string

# SEO & Analytics
GA_MEASUREMENT_ID=G-XXXXXXXXXX         # Google Analytics 4
CLARITY_PROJECT_ID=XXXXXXX             # Microsoft Clarity
SITE_URL=https://kevinstamp.io         # Your domain
DEFAULT_OG_IMAGE=/kevin-original.png   # Default social image

# Search Console Verification
GOOGLE_SITE_VERIFICATION=your_code     # Google Search Console
BING_SITE_VERIFICATION=your_code       # Bing Webmaster Tools
```

## 🚀 **SEO Configuration**

### **Target Keywords**

**Primary Keywords**:
- KEVIN Bitcoin stamps
- Bitcoin mysteries
- Digital legends
- OG memes
- Ghost in the machine
- SRC-20 token

**Long-tail Keywords**:
- self-replicating Bitcoin stamps
- KEVIN stamp collection
- Bitcoin lore and legends
- digital artifacts blockchain
- meme token SRC-20

### **SEO Checklist**

**Before Deployment**:
- [ ] All pages have unique title tags (50-60 characters)
- [ ] Meta descriptions are compelling (150-160 characters)
- [ ] Keywords strategically placed in content
- [ ] H1 tags unique and descriptive
- [ ] XML sitemap generated
- [ ] Robots.txt configured
- [ ] Page speed >90 (Lighthouse)
- [ ] Mobile-friendly design validated
- [ ] HTTPS enabled

**Post-Deployment**:
```bash
# Submit sitemap to Google
curl "https://www.google.com/ping?sitemap=https://kevinstamp.io/sitemap.xml"

# Submit sitemap to Bing
curl "https://www.bing.com/ping?sitemap=https://kevinstamp.io/sitemap.xml"
```

## 🚨 **Deployment**

### **Replit (Primary Deployment)**

1. Import from GitHub
2. Set environment variables (DATABASE_URL, analytics IDs)
3. Replit auto-deploys from main branch

### **Manual Deployment**

```bash
npm run build
npm start
```

## 🐛 **Troubleshooting**

### **Common Issues**

**Tailwind CSS not loading**:
```bash
npm install tailwindcss-animate
```

**TypeScript errors**:
```bash
npm run check
# Fix reported issues
```

**Port conflicts**:
```bash
PORT=3000 npm run dev
```

**Database connection**:
- Verify Neon PostgreSQL URL is set in `.env`
- Run `npm run db:push` for schema updates

### **Development Tips**

- Use Cursor IDE with configured `.cursorrules` for best experience
- Follow existing code patterns (see `.cursorrules`)
- Test builds locally before pushing to Replit
- Monitor Core Web Vitals with built-in analytics

## 📝 **Database Schema**

**Key Tables**:
- `users` - User authentication
- `kevin_inquiries` - Contact form submissions
- Token data types and interfaces (see `shared/schema.ts`)

## 🤝 **Contributing**

1. Follow established code patterns in `.cursorrules`
2. Use TypeScript strictly
3. Maintain SEO best practices (meta tags, semantic HTML)
4. Test builds locally before pushing
5. Update documentation as needed

## 🎯 **The KEVIN Legend**

> "Kevin is a feature, not a bug. Kevin is the ghost in the machine."

From mysterious self-replicating stamps (#4258-#18430) to the first SRC-20 token, KEVIN represents the intersection of art, technology, and the unknown in the Bitcoin ecosystem.

**Social Links**:
- Twitter: @thekevinstamp
- Telegram: @thekevinstamp

---

**Built with ❤️ for the Bitcoin Stamp community**
**Maintained with Cursor IDE**
**Deployed on Replit**
