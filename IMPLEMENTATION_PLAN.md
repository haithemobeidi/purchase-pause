# Purchase Pause - Detailed Implementation Plan

## Document Purpose
This document provides a comprehensive, phase-by-phase implementation plan for building Purchase Pause. Future development sessions can follow this plan to build the app systematically.

---

## Table of Contents
1. [Pre-Development Phase](#pre-development-phase)
2. [Phase 1: MVP Foundation](#phase-1-mvp-foundation)
3. [Phase 2: Auto-Intervention & Enhancement](#phase-2-auto-intervention--enhancement)
4. [Phase 3: Mobile & Optimization](#phase-3-mobile--optimization)
5. [Phase 4: Premium & Scale](#phase-4-premium--scale)
6. [Technical Stack](#technical-stack)
7. [File Structure](#file-structure)
8. [Development Checklist](#development-checklist)

---

## Pre-Development Phase

### Duration: 2-3 weeks
### Goal: Validate demand and finalize technical approach

#### Sub-Phase 1.1: Demand Validation (Week 1)

**Tasks:**
1. **Create Landing Page**
   - Single page explaining the concept
   - Value proposition: "Save $3,000/year by pausing before impulse purchases"
   - Email signup for beta access
   - Screenshots of mockup
   - Evidence-based messaging (cite research)

   **Tech Stack:**
   - Simple HTML/CSS or Webflow/Carrd
   - Mailchimp/ConvertKit for email capture

   **Success Criteria:**
   - 500+ email signups in 2 weeks
   - If < 200: Pivot or reconsider
   - If 500+: Strong validation, proceed

2. **Social Media Validation**
   - Post concept on Reddit (r/personalfinance, r/productivity)
   - Twitter/X thread explaining the idea
   - Track engagement and feedback

   **Success Criteria:**
   - Positive sentiment > 70%
   - Comments requesting beta access

#### Sub-Phase 1.2: Technical Validation (Week 2)

**Tasks:**
1. **Schema.org Detection Test**
   - Build minimal Node.js script
   - Test on top 20 e-commerce sites:
     - Amazon, eBay, Etsy, Shopify stores
     - Target, Walmart, Best Buy
     - Fashion sites (ASOS, Zara, H&M)
     - Food delivery (Uber Eats, DoorDash)

   **Code:**
   ```javascript
   // test-detection.js
   const puppeteer = require('puppeteer');

   const testSites = [
     'https://www.amazon.com/dp/B08N5WRWNW',
     'https://www.ebay.com/itm/...',
     // ... 18 more
   ];

   async function testProductDetection(url) {
     const browser = await puppeteer.launch();
     const page = await browser.newPage();
     await page.goto(url);

     // Check for Schema.org
     const hasSchema = await page.evaluate(() => {
       const scripts = document.querySelectorAll('script[type="application/ld+json"]');
       for (let script of scripts) {
         try {
           const data = JSON.parse(script.textContent);
           if (data['@type'] === 'Product') {
             return {
               found: true,
               name: data.name,
               price: data.offers?.price,
               currency: data.offers?.priceCurrency
             };
           }
         } catch(e) {}
       }
       return { found: false };
     });

     await browser.close();
     return hasSchema;
   }

   // Run tests and calculate accuracy
   ```

   **Success Criteria:**
   - >90% detection accuracy
   - <5% false positives
   - If fails: Need site-specific whitelist approach

2. **Button Detection Test**
   - Test heuristic button finding
   - Compare Schema.org vs button detection

   **Success Criteria:**
   - Combined approach finds cart buttons on >95% of sites

#### Sub-Phase 1.3: UX Testing (Week 3)

**Tasks:**
1. **Update HTML Mockup**
   - Replace text inputs with buttons (per CRITICAL_REVIEW.md)
   - Add progress indicators
   - Mobile-responsive design
   - Test on actual phone

2. **User Testing (10 participants)**
   - Recruit via beta email list
   - Give them shopping tasks
   - Measure:
     - Completion rate (target >60%)
     - Time to complete (target <30 seconds)
     - Annoyance level 1-10 (target <5)
     - Would-use score 1-10 (target >7)

   **Test Script:**
   ```
   Task: "Imagine you're shopping for headphones on Amazon.
   You've found a pair for $199. Click 'Add to Cart'."

   [Intervention appears]

   Observer notes:
   - Did they complete or skip?
   - How long did it take?
   - What was their facial expression?
   - Post-test questions
   ```

**Decision Point:**
- If all 3 sub-phases pass → Proceed to Phase 1
- If any fails → Iterate or pivot

---

## Phase 1: MVP Foundation

### Duration: 6-8 weeks
### Goal: Build working Chrome extension with passive tracking + manual intervention

### Sub-Phase 1.1: Project Setup (Week 1)

**Tasks:**
1. **Initialize Project**
   ```bash
   mkdir purchase-pause-extension
   cd purchase-pause-extension
   npm init -y
   npm install react react-dom zustand lucide-react
   npm install -D vite @vitejs/plugin-react typescript
   npm install -D @types/chrome @types/react @types/react-dom
   ```

2. **Setup File Structure**
   ```
   purchase-pause-extension/
   ├── manifest.json
   ├── package.json
   ├── tsconfig.json
   ├── vite.config.ts
   ├── public/
   │   ├── background.js
   │   └── icons/
   │       ├── icon-16.png
   │       ├── icon-48.png
   │       └── icon-128.png
   ├── src/
   │   ├── content/
   │   │   ├── contentScript.ts
   │   │   ├── detectionEngine.ts
   │   │   └── pageTracker.ts
   │   ├── sidepanel/
   │   │   ├── SidePanel.tsx
   │   │   ├── Dashboard.tsx
   │   │   ├── Settings.tsx
   │   │   └── sidepanel.html
   │   ├── shared/
   │   │   ├── storage.ts
   │   │   ├── types.ts
   │   │   └── utils.ts
   │   └── store/
   │       └── appStore.ts
   ```

3. **Configure Manifest V3**
   ```json
   {
     "manifest_version": 3,
     "name": "Purchase Pause",
     "version": "0.1.0",
     "description": "Evidence-based tool to reduce impulse buying",

     "permissions": [
       "storage",
       "sidePanel"
     ],

     "host_permissions": [
       "*://*/*"
     ],

     "background": {
       "service_worker": "background.js"
     },

     "side_panel": {
       "default_path": "sidepanel.html"
     },

     "content_scripts": [
       {
         "matches": ["<all_urls>"],
         "js": ["content/contentScript.js"],
         "run_at": "document_idle"
       }
     ],

     "action": {
       "default_title": "Purchase Pause"
     },

     "icons": {
       "16": "icons/icon-16.png",
       "48": "icons/icon-48.png",
       "128": "icons/icon-128.png"
     }
   }
   ```

4. **Setup Vite Build**
   ```typescript
   // vite.config.ts
   import { defineConfig } from 'vite';
   import react from '@vitejs/plugin-react';

   export default defineConfig({
     plugins: [react()],
     build: {
       rollupOptions: {
         input: {
           sidepanel: 'src/sidepanel/sidepanel.html',
           content: 'src/content/contentScript.ts'
         },
         output: {
           entryFileNames: '[name].js',
           chunkFileNames: '[name].js',
           assetFileNames: '[name].[ext]'
         }
       }
     }
   });
   ```

### Sub-Phase 1.2: Detection Engine (Week 2)

**Tasks:**
1. **Build Schema.org Detection**
   ```typescript
   // src/content/detectionEngine.ts

   interface ProductData {
     isProduct: boolean;
     name?: string;
     price?: number;
     currency?: string;
     url?: string;
   }

   export class DetectionEngine {
     detectProductPage(): ProductData {
       // Method 1: JSON-LD Schema.org
       const jsonLdData = this.checkJsonLd();
       if (jsonLdData.isProduct) return jsonLdData;

       // Method 2: Microdata
       const microdataData = this.checkMicrodata();
       if (microdataData.isProduct) return microdataData;

       return { isProduct: false };
     }

     private checkJsonLd(): ProductData {
       const scripts = document.querySelectorAll('script[type="application/ld+json"]');

       for (let script of scripts) {
         try {
           const data = JSON.parse(script.textContent || '');

           if (data['@type'] === 'Product') {
             return {
               isProduct: true,
               name: data.name,
               price: parseFloat(data.offers?.price || data.offers?.[0]?.price),
               currency: data.offers?.priceCurrency || data.offers?.[0]?.priceCurrency,
               url: window.location.href
             };
           }

           // Check for @graph
           if (Array.isArray(data['@graph'])) {
             const product = data['@graph'].find((item: any) => item['@type'] === 'Product');
             if (product) {
               return {
                 isProduct: true,
                 name: product.name,
                 price: parseFloat(product.offers?.price),
                 currency: product.offers?.priceCurrency,
                 url: window.location.href
               };
             }
           }
         } catch(e) {
           console.error('Error parsing JSON-LD:', e);
         }
       }

       return { isProduct: false };
     }

     private checkMicrodata(): ProductData {
       const productElement = document.querySelector('[itemtype*="schema.org/Product"]');

       if (productElement) {
         return {
           isProduct: true,
           name: productElement.querySelector('[itemprop="name"]')?.textContent || undefined,
           price: parseFloat(productElement.querySelector('[itemprop="price"]')?.textContent || '0'),
           currency: productElement.querySelector('[itemprop="priceCurrency"]')?.getAttribute('content') || undefined,
           url: window.location.href
         };
       }

       return { isProduct: false };
     }

     findAddToCartButtons(): HTMLElement[] {
       const buttons: HTMLElement[] = [];

       // Text content search
       document.querySelectorAll('button, input[type="submit"], a.button').forEach(el => {
         const text = el.textContent?.toLowerCase().trim() || '';
         const value = (el as HTMLInputElement).value?.toLowerCase() || '';
         const ariaLabel = el.getAttribute('aria-label')?.toLowerCase() || '';

         if (
           text.includes('add to cart') ||
           text.includes('add to bag') ||
           text.includes('buy now') ||
           value.includes('add to cart') ||
           ariaLabel.includes('add to cart')
         ) {
           buttons.push(el as HTMLElement);
         }
       });

       // Class/ID search
       const selectors = [
         '.add-to-cart',
         '.addtocart',
         '.add-cart',
         '#add-to-cart',
         '#addToCart'
       ];

       selectors.forEach(selector => {
         try {
           document.querySelectorAll(selector).forEach(el => {
             if (!buttons.includes(el as HTMLElement)) {
               buttons.push(el as HTMLElement);
             }
           });
         } catch(e) {}
       });

       return buttons;
     }
   }
   ```

2. **Build Page Tracker**
   ```typescript
   // src/content/pageTracker.ts

   export interface PageVisit {
     url: string;
     productName: string | null;
     price: number | null;
     currency: string | null;
     timestamp: number;
     duration: number;
   }

   export class PageTracker {
     private startTime: number;
     private productData: ProductData;

     constructor(productData: ProductData) {
       this.startTime = Date.now();
       this.productData = productData;
     }

     async trackPageVisit(): Promise<void> {
       const visit: PageVisit = {
         url: window.location.href,
         productName: this.productData.name || null,
         price: this.productData.price || null,
         currency: this.productData.currency || null,
         timestamp: this.startTime,
         duration: Date.now() - this.startTime
       };

       // Store in chrome.storage.local
       const { pageVisits = [] } = await chrome.storage.local.get('pageVisits');
       pageVisits.push(visit);

       // Keep last 1000 visits
       if (pageVisits.length > 1000) {
         pageVisits.shift();
       }

       await chrome.storage.local.set({ pageVisits });
     }
   }
   ```

3. **Build Content Script**
   ```typescript
   // src/content/contentScript.ts

   import { DetectionEngine } from './detectionEngine';
   import { PageTracker } from './pageTracker';

   let pageTracker: PageTracker | null = null;

   async function init() {
     const detector = new DetectionEngine();
     const productData = detector.detectProductPage();

     if (productData.isProduct) {
       console.log('[Purchase Pause] Product page detected:', productData);

       // Track page visit
       pageTracker = new PageTracker(productData);

       // Show subtle indicator
       showActiveIndicator();
     }
   }

   function showActiveIndicator() {
     // Small badge showing extension is active
     const indicator = document.createElement('div');
     indicator.id = 'purchase-pause-indicator';
     indicator.textContent = 'PP';
     indicator.style.cssText = `
       position: fixed;
       bottom: 20px;
       right: 20px;
       width: 40px;
       height: 40px;
       background: #0891b2;
       color: white;
       border-radius: 50%;
       display: flex;
       align-items: center;
       justify-content: center;
       font-size: 12px;
       font-weight: bold;
       z-index: 999999;
       cursor: pointer;
       box-shadow: 0 2px 8px rgba(0,0,0,0.2);
     `;

     indicator.addEventListener('click', () => {
       chrome.runtime.sendMessage({ action: 'openSidePanel' });
     });

     document.body.appendChild(indicator);
   }

   // Run on page load
   if (document.readyState === 'loading') {
     document.addEventListener('DOMContentLoaded', init);
   } else {
     init();
   }

   // Track when user leaves page
   window.addEventListener('beforeunload', () => {
     if (pageTracker) {
       pageTracker.trackPageVisit();
     }
   });
   ```

### Sub-Phase 1.3: Side Panel UI (Week 3)

**Tasks:**
1. **Build Zustand Store**
   ```typescript
   // src/store/appStore.ts

   import { create } from 'zustand';

   interface PageVisit {
     url: string;
     productName: string | null;
     price: number | null;
     timestamp: number;
   }

   interface AppState {
     currentScreen: 'dashboard' | 'settings';
     pageVisits: PageVisit[];
     monthlyBudget: number;

     setScreen: (screen: 'dashboard' | 'settings') => void;
     loadPageVisits: () => Promise<void>;
     setMonthlyBudget: (budget: number) => void;
   }

   export const useAppStore = create<AppState>((set) => ({
     currentScreen: 'dashboard',
     pageVisits: [],
     monthlyBudget: 200,

     setScreen: (screen) => set({ currentScreen: screen }),

     loadPageVisits: async () => {
       const { pageVisits = [] } = await chrome.storage.local.get('pageVisits');
       set({ pageVisits });
     },

     setMonthlyBudget: async (budget) => {
       await chrome.storage.sync.set({ monthlyBudget: budget });
       set({ monthlyBudget: budget });
     }
   }));
   ```

2. **Build Dashboard Component**
   ```typescript
   // src/sidepanel/Dashboard.tsx

   import React, { useEffect, useMemo } from 'react';
   import { useAppStore } from '../store/appStore';
   import { ShoppingBag, TrendingDown, Eye } from 'lucide-react';

   export const Dashboard: React.FC = () => {
     const { pageVisits, loadPageVisits } = useAppStore();

     useEffect(() => {
       loadPageVisits();
     }, []);

     const stats = useMemo(() => {
       const now = Date.now();
       const oneWeekAgo = now - (7 * 24 * 60 * 60 * 1000);

       const thisWeek = pageVisits.filter(v => v.timestamp > oneWeekAgo);

       const totalViewed = thisWeek.reduce((sum, v) => sum + (v.price || 0), 0);

       return {
         pagesViewed: thisWeek.length,
         totalValue: totalViewed,
         avgPerItem: thisWeek.length > 0 ? totalViewed / thisWeek.length : 0
       };
     }, [pageVisits]);

     return (
       <div className="p-6">
         <h1 className="text-2xl font-bold mb-6">Your Shopping Insights</h1>

         <div className="grid gap-4 mb-6">
           <StatCard
             icon={<Eye className="w-6 h-6" />}
             label="Products Viewed This Week"
             value={stats.pagesViewed}
           />

           <StatCard
             icon={<ShoppingBag className="w-6 h-6" />}
             label="Total Value Viewed"
             value={`$${stats.totalValue.toFixed(2)}`}
           />

           <StatCard
             icon={<TrendingDown className="w-6 h-6" />}
             label="Average Per Item"
             value={`$${stats.avgPerItem.toFixed(2)}`}
           />
         </div>

         <div className="bg-blue-50 p-4 rounded-lg">
           <h2 className="font-semibold mb-2">📊 You're building awareness!</h2>
           <p className="text-sm text-gray-700">
             We're tracking your shopping patterns. After 2 weeks, you can opt into
             interventions to help pause before purchases.
           </p>
         </div>

         <div className="mt-6">
           <h2 className="font-semibold mb-3">Recent Products Viewed</h2>
           <div className="space-y-2">
             {pageVisits.slice(0, 10).map((visit, i) => (
               <div key={i} className="p-3 bg-gray-50 rounded">
                 <div className="font-medium text-sm truncate">
                   {visit.productName || 'Unknown Product'}
                 </div>
                 <div className="text-xs text-gray-500">
                   ${visit.price?.toFixed(2) || '0.00'} • {new Date(visit.timestamp).toLocaleDateString()}
                 </div>
               </div>
             ))}
           </div>
         </div>
       </div>
     );
   };

   const StatCard: React.FC<{ icon: React.ReactNode; label: string; value: string | number }> =
     ({ icon, label, value }) => (
     <div className="p-4 bg-white border rounded-lg">
       <div className="flex items-center gap-3">
         <div className="text-cyan-600">{icon}</div>
         <div>
           <div className="text-2xl font-bold">{value}</div>
           <div className="text-sm text-gray-600">{label}</div>
         </div>
       </div>
     </div>
   );
   ```

3. **Build Settings Component**
   ```typescript
   // src/sidepanel/Settings.tsx

   import React, { useState, useEffect } from 'react';
   import { useAppStore } from '../store/appStore';

   export const Settings: React.FC = () => {
     const { monthlyBudget, setMonthlyBudget } = useAppStore();
     const [localBudget, setLocalBudget] = useState(monthlyBudget);

     useEffect(() => {
       setLocalBudget(monthlyBudget);
     }, [monthlyBudget]);

     const handleSave = () => {
       setMonthlyBudget(localBudget);
     };

     return (
       <div className="p-6">
         <h1 className="text-2xl font-bold mb-6">Settings</h1>

         <div className="space-y-6">
           <div>
             <label className="block text-sm font-medium mb-2">
               Monthly Budget for Impulse Purchases
             </label>
             <input
               type="number"
               value={localBudget}
               onChange={(e) => setLocalBudget(Number(e.target.value))}
               className="w-full p-2 border rounded"
             />
             <p className="text-xs text-gray-500 mt-1">
               Average person spends $282/month on impulse buys
             </p>
           </div>

           <div className="bg-yellow-50 p-4 rounded-lg">
             <h3 className="font-semibold mb-2">🔜 Coming Soon: Interventions</h3>
             <p className="text-sm text-gray-700">
               After 2 weeks of tracking, you can enable Purchase Pause interventions
               to help you make mindful buying decisions.
             </p>
           </div>

           <button
             onClick={handleSave}
             className="w-full bg-cyan-600 text-white py-2 rounded font-medium hover:bg-cyan-700"
           >
             Save Settings
           </button>
         </div>
       </div>
     );
   };
   ```

4. **Build Main Side Panel**
   ```typescript
   // src/sidepanel/SidePanel.tsx

   import React from 'react';
   import { useAppStore } from '../store/appStore';
   import { Dashboard } from './Dashboard';
   import { Settings } from './Settings';
   import { Home, Settings as SettingsIcon } from 'lucide-react';

   export const SidePanel: React.FC = () => {
     const { currentScreen, setScreen } = useAppStore();

     return (
       <div className="h-full flex flex-col">
         {/* Header */}
         <div className="bg-gradient-to-r from-cyan-600 to-cyan-500 text-white p-4">
           <h1 className="text-xl font-bold">⏸️ Purchase Pause</h1>
           <p className="text-sm opacity-90">Financial Mindfulness Tool</p>
         </div>

         {/* Content */}
         <div className="flex-1 overflow-y-auto">
           {currentScreen === 'dashboard' && <Dashboard />}
           {currentScreen === 'settings' && <Settings />}
         </div>

         {/* Navigation */}
         <div className="border-t flex">
           <button
             onClick={() => setScreen('dashboard')}
             className={`flex-1 p-4 flex flex-col items-center gap-1 ${
               currentScreen === 'dashboard' ? 'bg-cyan-50 text-cyan-600' : 'text-gray-600'
             }`}
           >
             <Home className="w-5 h-5" />
             <span className="text-xs">Dashboard</span>
           </button>

           <button
             onClick={() => setScreen('settings')}
             className={`flex-1 p-4 flex flex-col items-center gap-1 ${
               currentScreen === 'settings' ? 'bg-cyan-50 text-cyan-600' : 'text-gray-600'
             }`}
           >
             <SettingsIcon className="w-5 h-5" />
             <span className="text-xs">Settings</span>
           </button>
         </div>
       </div>
     );
   };
   ```

### Sub-Phase 1.4: Testing & Polish (Week 4)

**Tasks:**
1. **Build & Load Extension**
   ```bash
   npm run build
   # Load dist/ folder in chrome://extensions (Developer Mode)
   ```

2. **Test on 20+ Sites**
   - Amazon, eBay, Etsy, etc.
   - Verify product detection
   - Check page tracking
   - Test side panel

3. **Bug Fixes & Polish**
   - Fix detection issues
   - Improve UI/UX
   - Add error handling

**Deliverable:** Working MVP with passive tracking only

---

## Phase 2: Auto-Intervention & Enhancement

### Duration: 8-10 weeks
### Goal: Add intervention system with button-based UX

### Sub-Phase 2.1: Intervention UI Components (Weeks 1-2)

**Tasks:**
1. **Build Overlay Container**
   ```typescript
   // src/content/overlay/InterventionOverlay.tsx

   import React from 'react';
   import ReactDOM from 'react-dom/client';
   import { InterventionFlow } from './InterventionFlow';

   interface OverlayProps {
     productName: string;
     price: number;
     currency: string;
     onComplete: (result: 'proceed' | 'cancel') => void;
   }

   export function showInterventionOverlay(props: OverlayProps) {
     // Create overlay container
     const container = document.createElement('div');
     container.id = 'purchase-pause-overlay-root';
     container.style.cssText = `
       position: fixed;
       top: 0;
       left: 0;
       width: 100%;
       height: 100%;
       z-index: 2147483647;
     `;

     document.body.appendChild(container);

     // Render React component
     const root = ReactDOM.createRoot(container);
     root.render(<InterventionFlow {...props} />);
   }
   ```

2. **Build Button-Based Intervention Flow**
   ```typescript
   // src/content/overlay/InterventionFlow.tsx

   import React, { useState } from 'react';

   interface Step {
     id: string;
     type: 'emoji-choice' | 'button-choice' | 'visual-gauge' | 'checkbox-multi';
     question: string;
     options?: any[];
   }

   const steps: Step[] = [
     {
       id: 'emotion',
       type: 'emoji-choice',
       question: 'How are you feeling right now?',
       options: [
         { emoji: '😊', text: 'Happy', value: 'happy' },
         { emoji: '😰', text: 'Stressed', value: 'stressed' },
         { emoji: '😴', text: 'Bored', value: 'bored' },
         { emoji: '😢', text: 'Sad', value: 'sad' }
       ]
     },
     {
       id: 'need',
       type: 'button-choice',
       question: 'Is this a need or a want?',
       options: [
         { text: 'I need it', icon: '✓', value: 'need' },
         { text: 'I want it', icon: '❤️', value: 'want' },
         { text: 'Not sure', icon: '🤔', value: 'unsure' }
       ]
     },
     // ... more steps
   ];

   export const InterventionFlow: React.FC<OverlayProps> = ({
     productName,
     price,
     currency,
     onComplete
   }) => {
     const [currentStep, setCurrentStep] = useState(0);
     const [answers, setAnswers] = useState<Record<string, any>>({});

     const step = steps[currentStep];

     const handleAnswer = (value: any) => {
       setAnswers({ ...answers, [step.id]: value });

       if (currentStep < steps.length - 1) {
         setCurrentStep(currentStep + 1);
       } else {
         // Show final decision
         showFinalDecision();
       }
     };

     return (
       <div className="fixed inset-0 bg-black bg-opacity-50 flex items-center justify-center p-4">
         <div className="bg-white rounded-lg max-w-md w-full p-6">
           {/* Progress Indicator */}
           <div className="mb-6">
             <div className="text-sm text-gray-600 text-center mb-2">
               Step {currentStep + 1} of {steps.length}
             </div>
             <div className="flex justify-center gap-2">
               {steps.map((_, i) => (
                 <div
                   key={i}
                   className={`w-2 h-2 rounded-full ${
                     i <= currentStep ? 'bg-cyan-600' : 'bg-gray-300'
                   }`}
                 />
               ))}
             </div>
           </div>

           {/* Product Info */}
           <div className="mb-6 p-4 bg-gray-50 rounded">
             <div className="font-medium">{productName}</div>
             <div className="text-2xl font-bold text-cyan-600">
               {currency}{price.toFixed(2)}
             </div>
           </div>

           {/* Question */}
           <h2 className="text-xl font-semibold mb-4 text-center">
             {step.question}
           </h2>

           {/* Options */}
           {step.type === 'emoji-choice' && (
             <div className="grid grid-cols-2 gap-3">
               {step.options?.map(opt => (
                 <button
                   key={opt.value}
                   onClick={() => handleAnswer(opt.value)}
                   className="p-4 border-2 rounded-lg hover:border-cyan-600 hover:bg-cyan-50 transition"
                 >
                   <div className="text-4xl mb-2">{opt.emoji}</div>
                   <div className="text-sm font-medium">{opt.text}</div>
                 </button>
               ))}
             </div>
           )}

           {step.type === 'button-choice' && (
             <div className="space-y-3">
               {step.options?.map(opt => (
                 <button
                   key={opt.value}
                   onClick={() => handleAnswer(opt.value)}
                   className="w-full p-4 border-2 rounded-lg hover:border-cyan-600 hover:bg-cyan-50 transition text-left flex items-center gap-3"
                 >
                   <span className="text-2xl">{opt.icon}</span>
                   <span className="font-medium">{opt.text}</span>
                 </button>
               ))}
             </div>
           )}
         </div>
       </div>
     );
   };
   ```

(Continued in next message due to length...)

---

**Files Created/Updated:**
✅ RESEARCH_FINDINGS.md - Added tiered opt-in system + UX design principles
✅ CRITICAL_REVIEW.md - Added Issue 8: Text Input UX problem
⏳ IMPLEMENTATION_PLAN.md - Creating comprehensive phases (in progress)

Should I continue with the rest of the implementation plan?