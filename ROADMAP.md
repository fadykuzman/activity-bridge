# Activity Bridge - Development Roadmap
**Last Updated:** November 9, 2025
**Status:** POC Phase
**Launch Target:** POC in 2 weeks, MVP in 6 weeks

---

## Philosophy: Privacy-First, Self-Hosted, Community-Driven

**Core Positioning:**
- ✅ **Self-hosted first** - Your data, your insights, your infrastructure
- ✅ **Individual developers** - Perfect productivity tracking before team features
- ✅ **Privacy by design** - No cloud dependency, no surveillance, full control
- ✅ **Community-driven** - Build what users actually need

**Market Differentiation:**
- Unlike WakaTime/RescueTime: Fully self-hosted, no subscriptions
- Unlike FlouState: Multi-editor + full computer activity context
- Unlike Motion/Reclaim.ai: Self-hosted scheduling intelligence (future)

---

## POC: Week 1-2 - "7-Day Insights"

**Goal:** Validate concept with community. Prove unified tracking works and is valuable.

### Week 1: Get Data Flowing

**Day 1-2: Docker Setup (Foundation)**
- [ ] Create docker-compose.yml with:
  - Wakapi (coding time tracking)
  - ActivityWatch server (browser activity tracking)
  - PostgreSQL (Bridge database)
- [ ] Configure services to talk to each other
- [ ] Test IDE plugin → Wakapi connection
- [ ] Test browser extension → ActivityWatch connection

**Success Check:** ✅ Wakapi and ActivityWatch collecting data

**Architecture Decision: ActivityWatch in Docker**
- **Week 1 scope**: ActivityWatch server (aw-server) in Docker + browser extensions
- **Focus**: Browser tracking + IDE tracking (via Wakapi)
- **Desktop window tracking**: Deferred to future enhancement
- **Rationale**:
  - Browser extensions work with dockerized aw-server (send to localhost:5600)
  - IDE activity fully covered by Wakapi
  - Desktop watcher requires separate host installation (increases setup complexity)
  - POC validates core value (unified browser + coding) without desktop tracking
- **Future**: Add desktop watcher setup instructions when needed (Week 2+)

**Day 3-4: Bridge Data Collection**
- [ ] Initialize Go project structure (cmd/, internal/)
- [ ] Create simple HTTP server (main.go)
- [ ] Implement Wakapi API client
- [ ] Implement ActivityWatch API client
- [ ] Design basic PostgreSQL schema (events table)
- [ ] Store fetched data in database

**Success Check:** ✅ Data from both sources in PostgreSQL

**Day 5: Minimal Dashboard**
- [ ] Set up Vite + React + TypeScript
- [ ] Create simple dashboard page
- [ ] Fetch data from Bridge API
- [ ] Display today's totals:
  - Total coding hours (from Wakapi)
  - Total computer activity hours (from ActivityWatch)
- [ ] Basic error handling + loading states

**Success Check:** ✅ Web page shows today's data

---

### Week 2: Make It Useful

**Day 6-7: 7-Day History**
- [ ] Background sync scheduler (runs every 15min)
- [ ] Fetch last 7 days from Wakapi
- [ ] Fetch last 7 days from ActivityWatch
- [ ] Store all events in database
- [ ] API endpoint: GET /api/events?days=7
- [ ] Handle sync errors gracefully

**Success Check:** ✅ Can fetch data for any past 7 days

**Day 8-9: Basic Categorization**
- [ ] Define simple categorization rules:
  - VS Code/Cursor/Neovim = coding
  - Chrome/Firefox = browsing
  - Slack/Discord = communication
  - Notion/Obsidian = learning
- [ ] Add category field to events table
- [ ] Implement categorization on sync
- [ ] Show category breakdown on dashboard
- [ ] Add simple pie chart (Recharts)

**Success Check:** ✅ Categories accurately reflect your workday

**Day 10: Timeline View**
- [ ] Create 7-day timeline component
- [ ] Bar chart: coding time per day
- [ ] Color-coded by category
- [ ] Click day to see detailed breakdown
- [ ] Basic styling (clean, minimal)

**POC Deliverable:**
✅ Dashboard shows past 7 days with meaningful categories
✅ docker-compose up → everything works
✅ Ready to screenshot and share with community

---

## Community Feedback Phase (End of Week 2)

**Where to launch:**
- Reddit: r/selfhosted, r/productivity, r/golang
- Hacker News: Show HN
- Dev.to: "I built a self-hosted activity tracker"
- Twitter/X: Share screenshots + GitHub link

**What to ask:**
1. "What features would make you use this daily?"
2. "What privacy concerns do you have?"
3. "What integrations do you need?"
4. "Would you pay for managed hosting?"

**Feedback categories:**
- 🟢 **Quick wins** → Add to Week 3-4
- 🟡 **Valuable but complex** → Week 5-8
- 🔴 **Out of scope** → v2.0 or declined
- 🔵 **Bug reports** → Fix immediately

---

## Week 3-4: Daily-Usable MVP

**Goal:** Production-quality tool you'd use every day. Polish based on early feedback.

### Week 3: Trust & Export

**Day 11-12: Data Accuracy Improvements**
- [ ] Better activity merging (don't double-count IDE + desktop tracking)
- [ ] Handle overlapping events correctly
- [ ] Show confidence scores for categories
- [ ] Add manual category override (user can correct mistakes)

**Day 13-14: Export & Backup**
- [ ] Export to CSV (Excel-friendly)
- [ ] Export to JSON (for power users)
- [ ] Date range selector for exports
- [ ] One-click full backup
- [ ] Import backup functionality

**Day 15: Simple Insights**
- [ ] Calculate "most productive hour" (simple aggregation)
- [ ] Calculate "most focused day of week"
- [ ] Calculate "average coding time per day"
- [ ] Show context switches per day
- [ ] Display 3-5 actionable insights

**Week 3 Deliverable:**
✅ Data accurate enough to trust for decisions
✅ Can export for time tracking/billing
✅ Basic productivity insights shown

---

### Week 4: Smooth Experience

**Day 16-17: Performance**
- [ ] Optimize dashboard load time (<1 second)
- [ ] Add database indexes for common queries
- [ ] Implement query result caching
- [ ] Background sync runs silently (no UI blocking)
- [ ] Add loading skeletons (professional feel)

**Day 18-19: Visual Polish**
- [ ] Clean, minimal UI design
- [ ] Dark mode implementation
- [ ] Better chart interactions (tooltips, zoom, click)
- [ ] Responsive design (mobile-friendly basics)
- [ ] Accessibility improvements (keyboard nav, ARIA)

**Day 20: Documentation**
- [ ] Comprehensive README with:
  - Installation instructions
  - Screenshots/demo GIF
  - Troubleshooting guide
  - Architecture diagram
- [ ] API documentation
- [ ] Contributing guide
- [ ] FAQ section

**Week 4 Deliverable:**
✅ Production-quality POC
✅ Fast, reliable, looks professional
✅ Ready for serious community feedback

---

## Week 5-8: Feature Expansion (TBD)

**Approach:** Community-driven sprints based on feedback

**Potential features (prioritize based on feedback):**

### High Priority Candidates
- Real-time dashboard updates (WebSocket)
- Goals & targets tracking
- Weekly/monthly reports
- Comparison views (this week vs last week)
- Better mobile experience
- Notification system (break reminders, goals achieved)

### Medium Priority Candidates
- Focus mode / Pomodoro timer
- Advanced filtering & search
- Custom categorization rules (user-defined)
- Project-specific insights
- Integration with git commits

### Advanced Features (if time permits)
- Basic AI insights (pattern detection)
- Work intent classification (creating vs exploring vs debugging)
- Correlation analysis (productivity patterns)
- PDF report generation

**Decision process:**
- Review community feedback after Week 4
- Vote on top 3 features with early users
- Lock in Week 5-6 plan
- Repeat for Week 7-8

---

## v2.0 Roadmap (Month 3-4)

**Target:** Advanced features for power users

### Team Features (Privacy-First Approach)
- [ ] Managed hosting per team member
- [ ] Individual data ownership (each member has own instance)
- [ ] Opt-in sharing controls (choose what team sees)
- [ ] Team dashboard (aggregated opt-in data only)
- [ ] Privacy settings UI (granular control)

**Positioning:** Developer-controlled transparency, not surveillance

### Calendar Integration (Self-Hosted)
- [ ] CalDAV integration (read any calendar)
  - Nextcloud Calendar
  - Google Calendar
  - Outlook Calendar
- [ ] Show scheduled vs actual time on timeline
- [ ] Detect: "Meeting scheduled 2-3pm, actually ran 2-3:20pm"
- [ ] Calculate time estimation accuracy

### Advanced Categorization
- [ ] Work intent classification:
  - Creating (new features/files)
  - Exploring (reading code, research)
  - Refactoring (improving existing code)
  - Debugging (fixing issues)
- [ ] Use git commit patterns for classification
- [ ] File change patterns (new vs modified vs deleted)

### FlouState-Style Insights
- [ ] Pattern matching for work types
- [ ] "You code best 9-11am" detection
- [ ] Context switching impact quantification
- [ ] Project overload detection
- [ ] Learning vs execution ratio

**v2.0 Timeline:** 8 weeks after MVP launch

---

## v3.0 Roadmap (Month 5-6)

**Target:** Monetization + Advanced AI

### Cloud Service Integration (Premium Feature)
- [ ] Connect WakaTime account (optional)
- [ ] Connect RescueTime account (optional)
- [ ] Hybrid tracking: self-hosted + cloud sync
- [ ] Universal consolidator positioning

**Pricing:** $5/month for cloud sync feature

### AI Scheduling Intelligence (Self-Hosted)
- [ ] Local LLM integration (Ollama)
- [ ] Basic rule-based scheduling:
  - "Block 2hrs daily for deep work"
  - "No meetings before 10am"
  - "Auto-buffer 15min after meetings"
- [ ] AI learns from your patterns:
  - "Meetings usually run 15% over"
  - "You need 20min to regain focus after Slack"
  - "Tuesdays are your most productive days"
- [ ] Smart task scheduling suggestions

**Positioning:** Self-hosted Motion/Reclaim.ai alternative

### Advanced AI Insights
- [ ] LLM-powered work analysis (optional, local)
- [ ] Git diff analysis for work intent
- [ ] Natural language weekly summaries
- [ ] Burnout prediction (based on patterns)
- [ ] Personalized productivity recommendations

### Managed Hosting
- [ ] Multi-tenant architecture
- [ ] Stripe billing integration
- [ ] Individual hosting: $8/month
- [ ] Team hosting: $12/member/month
- [ ] Premium features (cloud sync, advanced AI)

**v3.0 Timeline:** 8 weeks after v2.0 launch

---

## Long-Term Vision (Beyond v3.0)

### Mobile App (React Native)
- View-only dashboard on phone
- Daily summary notifications
- Quick goal tracking

### Custom Desktop Watcher (Go)
- Replace ActivityWatch option with native Go watcher
- Lighter weight, faster
- Better cross-platform support

### Ecosystem Integrations
- Slack: Daily summary bot
- Discord: Productivity stats in status
- Notion: Export insights to workspace
- Obsidian: Daily note generation

### Community Features
- Public leaderboards (opt-in, anonymized)
- Productivity challenges
- Share insights with friends
- Template sharing (categorization rules, insights queries)

---

## Success Metrics

### POC Success (Week 2)
- ✅ 10+ GitHub stars
- ✅ 3+ community members testing
- ✅ Clear feedback on top 3 desired features
- ✅ No major privacy concerns raised

### MVP Success (Week 4)
- ✅ 50+ GitHub stars
- ✅ 10+ active users (dogfooding)
- ✅ 5+ feature requests documented
- ✅ Production-ready quality

### v1.0 Success (Week 8)
- ✅ 200+ GitHub stars
- ✅ 50+ active users
- ✅ Featured on Hacker News front page
- ✅ 3+ blog posts from users
- ✅ Ready for Show HN launch

### v2.0 Success (Month 4)
- ✅ 500+ GitHub stars
- ✅ 100+ active users
- ✅ 5+ companies using for teams
- ✅ First paying customers (managed hosting)

---

## Technical Debt Management

**Allowed in POC (Week 1-2):**
- Hardcoded configurations
- Minimal error handling
- No tests
- Quick and dirty UI

**Required by MVP (Week 4):**
- Configuration via env vars
- Graceful error handling
- Core logic tests (>50% coverage)
- Professional UI/UX

**Required by v1.0 (Week 8):**
- Full test coverage (>80%)
- Integration tests
- Performance benchmarks
- Security audit

---

## Risk Mitigation

### Risk: Docker complexity for users
**Mitigation:**
- Comprehensive setup docs with screenshots
- Video walkthrough
- Pre-built images (no local build needed)
- Fallback: Shell script installer

### Risk: ActivityWatch Docker issues
**Mitigation:**
- Test multiple AW Docker images
- Document known working versions
- Fallback: Connect to desktop AW app via API

### Risk: Scope creep
**Mitigation:**
- HARD RULE: Timebox each feature (max 2 days)
- New ideas → Future.md
- Community votes on priorities

### Risk: Low adoption
**Mitigation:**
- Launch early and often (POC at Week 2)
- Engage r/selfhosted community
- Solve real pain point (proven by gap-analysis)
- Free forever (self-hosted)

---

## Development Principles

1. **Ship weekly** - Every week produces working software
2. **Vertical slices** - Each feature is end-to-end (backend + frontend + docs)
3. **Community-first** - Build what users ask for, not assumptions
4. **Privacy-always** - Never compromise on self-hosted, local-first architecture
5. **Quality matters** - Fast iteration, but production-ready quality
6. **Learn in public** - Document journey, share progress, engage community

---

## Next Actions

### Immediate (Today)
- [x] Create ROADMAP.md
- [x] Rename SOURCE-OF-TRUTH.md → VISION.md
- [ ] Review roadmap with fresh eyes tomorrow
- [ ] Commit to starting Week 1 on Monday

### This Weekend (Prep)
- [ ] Install Docker Desktop
- [ ] Test: `docker run ghcr.io/muety/wakapi:latest`
- [ ] Sketch basic UI mockups
- [ ] Set up Neovim for Go development

### Monday (Week 1 Start)
- [ ] Create GitHub repository: `activity-bridge`
- [ ] Initialize Go module
- [ ] Start Day 1-2 tasks
- [ ] Tweet: "Building self-hosted activity tracker in public"

---

**Status:** ✅ **ROADMAP LOCKED - Ready to Build**
**Next Review:** End of POC (Week 2)
**Community Launch:** Week 2 (2 weeks from start)
**First MVP:** Week 4 (4 weeks from start)
