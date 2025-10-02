# Purchase Pause - File Index

## Purpose
This file provides a comprehensive overview of every file in the project, what it does, and its current status. Updated automatically at the end of each session.

---

## 📋 Documentation Files

### `/CLAUDE.md`
**Purpose:** Project instructions for Claude Code agents
**Key Sections:**
- End session protocol (mandatory)
- Session start protocol
- Development guidelines
- Technical stack reference

**Dependencies:** None
**Last Modified:** 2025-10-02 (Initial creation)
**Status:** Active

---

### `/README.md`
**Purpose:** Project overview and quick start guide
**Key Sections:**
- Evidence-based techniques reference
- Tech stack summary
- Project status
- Development roadmap

**Dependencies:** None
**Last Modified:** Initial creation
**Status:** Active

---

### `/RESEARCH_FINDINGS.md`
**Purpose:** Comprehensive research documentation and evidence base
**Key Sections:**
- Impulse buying psychology
- Price range analysis ($28.90 average)
- User retention & annoyance research (71% uninstall from notifications)
- Intervention frequency research (max 1/day recommended)
- Consumer spending patterns (small purchases are the problem)
- Tiered opt-in intervention system (5 levels)
- UX design principles (button-first approach)

**Dependencies:** None
**Last Modified:** 2025-10-02
**Status:** Active - Reference document

**Key Findings:**
- Average impulse purchase: $28.90 (not $20-50 as assumed)
- 9.75 purchases per month = $282/month total
- Text input = 10-20% completion, buttons = 50-70%
- Maximum 1 intervention per day to avoid uninstalls

---

### `/CRITICAL_REVIEW.md`
**Purpose:** Critical analysis of design decisions and known issues
**Key Sections:**
- What works well (evidence foundation, technical approach)
- 8 critical issues identified with solutions
- Issue 1: Intervention frequency (too disruptive)
- Issue 2: 15-minute delay too long (use 2-5-15 options)
- Issue 3: Easy to bypass (use gamification)
- Issue 4: Potential shame/guilt (non-judgmental language)
- Issue 5: Legitimate purchases (whitelist system)
- Issue 6: Mobile gap (fast-track mobile)
- Issue 7: Privacy concerns (encryption)
- Issue 8: Text input UX (button-based solution)

**Dependencies:** RESEARCH_FINDINGS.md
**Last Modified:** 2025-10-02
**Status:** Active - Reference document

**Critical Recommendations:**
- Smart intervention triggers (risk score system)
- Passive tracking first (weeks 1-2)
- Button-first UX (NO text input)
- Cumulative tracking as killer feature

---

### `/IMPLEMENTATION_PLAN.md`
**Purpose:** Phase-by-phase development guide with detailed tasks
**Key Sections:**
- Pre-Development Phase (demand validation, technical testing)
- Phase 1: MVP Foundation (6-8 weeks)
  - Sub-Phase 1.1: Project setup
  - Sub-Phase 1.2: Detection engine (Schema.org + button detection)
  - Sub-Phase 1.3: Side panel UI (Dashboard, Settings)
  - Sub-Phase 1.4: Testing & polish
- Phase 2-4: Planned but not detailed yet

**Dependencies:** RESEARCH_FINDINGS.md, CRITICAL_REVIEW.md
**Last Modified:** 2025-10-02 (40% complete)
**Status:** In Progress - Needs phases 2-4 detailed

**Includes:**
- Complete code examples for detection engine
- File structure templates
- Vite and Manifest V3 configuration
- Zustand store setup
- React component scaffolding

---

### `/handoff/MASTER_HANDOFF_INDEX.md`
**Purpose:** Summary of all development sessions
**Key Sections:**
- Recent sessions (newest first)
- Session statistics
- Project milestones
- Quick navigation

**Dependencies:** Individual handoff files
**Last Modified:** 2025-10-02 (Initial creation)
**Status:** Active - Auto-updated each session

---

### `/FILE_INDEX.md`
**Purpose:** This file - comprehensive file documentation
**Key Sections:**
- Documentation files
- Mockup files
- Source code (future)
- Configuration files (future)

**Dependencies:** None
**Last Modified:** 2025-10-02 (Initial creation)
**Status:** Active - Auto-updated each session

---

## 🎨 Mockup Files

### `/mockup-interactive.html`
**Purpose:** Original HTML mockup with text input fields
**Key Features:**
- Fake shopping site with FOMO tactics
- Purchase intervention flow
- 15-minute timer
- Cognitive challenge with text inputs (DEPRECATED APPROACH)
- Financial impact visualization
- Success tracking

**Dependencies:** None (standalone HTML)
**Last Modified:** Initial creation
**Status:** Deprecated - Use mockup-improved.html instead

**Issues:**
- Text input fields (abandoned approach)
- Predicted 10-20% completion rate
- Poor mobile UX

---

### `/mockup-improved.html`
**Purpose:** Improved HTML mockup with button-based UX
**Key Features:**
- Fake shopping site with FOMO tactics
- Button-first intervention flow (NO text input)
- Emoji emotional check (2 seconds)
- Button choices for need vs want (5 seconds)
- Visual budget gauge (no input required)
- FOMO detection with checkboxes
- Cumulative spending warning
- Financial impact breakdown
- Progress indicators

**Dependencies:** None (standalone HTML)
**Last Modified:** 2025-10-02
**Status:** Active - Current design reference

**Improvements:**
- 60px minimum button height (mobile-friendly)
- 15-30 second completion time (vs 2-5 minutes)
- 50-70% predicted completion rate (vs 10-20%)
- Excellent mobile UX
- Progress dots and step counters

**Screens:**
1. Cumulative warning + intervention choice
2. Quick 2-minute pause
3. Emoji emotional check
4. Need vs want buttons
5. Visual budget gauge
6. Financial impact
7. Final decision
8. Essential purchase override
9. FOMO checkbox detection
10. Success/completion

---

## 📁 Directory Structure

### `/handoff/`
**Purpose:** Contains all session handoff documents
**Contents:**
- `MASTER_HANDOFF_INDEX.md` - Session summary index
- `YYYY-MM-DD_HH-MM-SS_EST.md` - Individual handoff files (created each session)

**Status:** Active - Auto-populated

---

## 🚧 Future Files (Not Yet Created)

### Source Code (Phase 1)
- `/src/content/contentScript.ts` - Main content script
- `/src/content/detectionEngine.ts` - Schema.org and button detection
- `/src/content/pageTracker.ts` - Track page visits
- `/src/sidepanel/SidePanel.tsx` - Main side panel component
- `/src/sidepanel/Dashboard.tsx` - Dashboard view
- `/src/sidepanel/Settings.tsx` - Settings view
- `/src/store/appStore.ts` - Zustand state management
- `/src/shared/storage.ts` - Chrome storage utilities
- `/src/shared/types.ts` - TypeScript type definitions

### Configuration Files (Phase 1)
- `/package.json` - NPM dependencies and scripts
- `/tsconfig.json` - TypeScript configuration
- `/vite.config.ts` - Vite build configuration
- `/manifest.json` - Chrome extension manifest (v3)

### Build Output
- `/dist/` - Vite build output (gitignored)
- `/node_modules/` - NPM packages (gitignored)

---

## 📊 File Statistics

**Total Files:** 7
**Documentation:** 5
**Mockups:** 2
**Source Code:** 0 (not started)
**Configuration:** 0 (not started)

**Lines of Documentation:** ~2,000+
**Research Citations:** 15+

---

## 🔍 Quick File Lookup

**Need research data?** → `RESEARCH_FINDINGS.md`
**Need design rationale?** → `CRITICAL_REVIEW.md`
**Need build instructions?** → `IMPLEMENTATION_PLAN.md`
**Need session history?** → `handoff/MASTER_HANDOFF_INDEX.md`
**Need project rules?** → `CLAUDE.md`
**Need to see UX?** → `mockup-improved.html`

---

Last Updated: 2025-10-02 (Initial creation)
Next Update: End of next session
