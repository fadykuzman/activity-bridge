# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Activity Bridge is a self-hosted unified activity tracking dashboard that combines:
- **Wakapi** (coding time tracking - WakaTime alternative)
- **ActivityWatch** (general desktop/browser activity tracking)
- **AI-powered insights** for productivity patterns and work analysis

**Current Status**: Planning phase → Ready to build (POC target: 2 weeks, MVP: 6 weeks)

**Tech Stack**:
- Backend: Go (aligns with Wakapi's codebase)
- Frontend: React (web dashboard)
- Mobile: React Native (future)
- Database: PostgreSQL (Bridge), SQLite (development/self-hosted option)
- Deployment: Docker Compose (batteries-included setup)

## Project Philosophy & Constraints

### Core Positioning
- **Privacy-first**: Self-hosted first, managed hosting later (v3.0)
- **Individual developers**: Perfect for freelancers, remote workers before team features
- **Zero-config deployment**: User runs ONE command (`docker-compose up -d`), everything works
- **Community-driven**: Build based on user feedback from r/selfhosted, developer communities
- **Test-driven development**: Comprehensive test coverage from POC onwards (unit → integration → API → E2E)

### Learning Context
This project serves dual purposes:
1. **Real SaaS product** solving developer productivity tracking
2. **Go learning vehicle** for developer transition from JavaScript/TypeScript to Go

**Key learning objectives** integrated into implementation:
- Concurrency (goroutines, channels, worker pools)
- Interfaces and dependency injection
- Table-driven testing patterns
- HTTP clients and external API integration
- Context usage for cancellation/timeouts
- System design (data pipelines, caching, real-time updates)
- Data structures & algorithms (time-series merging, interval algorithms)

### Design Constraints from Research

**ActivityWatch Integration**:
- ActivityWatch team explicitly discourages centralized/managed hosting
- No built-in authentication or multi-tenancy
- For managed hosting: Build custom Go watchers instead of hosting ActivityWatch
- For self-hosted: Support ActivityWatch as optional integration via REST API

**Privacy Architecture**:
- Never combine detailed coding + browsing data in ways that enable surveillance
- Position as "developer empowerment" not "management monitoring"
- Granular privacy controls for any team features
- Local-first data storage

## Development Workflow

### Project Structure (Planned)

```
activity-bridge/
├── cmd/
│   └── bridge/
│       └── main.go              # Entry point
├── internal/
│   ├── api/                     # HTTP handlers
│   │   ├── server.go
│   │   ├── events.go
│   │   ├── insights.go
│   │   └── websocket.go
│   ├── clients/                 # External API clients
│   │   ├── wakapi.go           # Wakapi API integration
│   │   ├── wakapi_test.go
│   │   ├── activitywatch.go    # ActivityWatch API integration
│   │   └── activitywatch_test.go
│   ├── correlation/             # Data merging & categorization
│   │   ├── merger.go           # Interval merging algorithm
│   │   ├── categorizer.go      # Activity classification
│   │   └── insights.go         # Pattern detection
│   ├── storage/                 # Database layer
│   │   ├── postgres.go
│   │   ├── models.go
│   │   └── migrations/
│   └── sync/                    # Background sync engine
│       ├── scheduler.go         # Periodic data fetching
│       └── workers.go           # Worker pool patterns
├── web/                         # React dashboard
│   ├── src/
│   │   ├── components/
│   │   │   ├── Timeline.tsx
│   │   │   ├── Summary.tsx
│   │   │   └── Insights.tsx
│   │   ├── hooks/
│   │   │   ├── useEvents.ts
│   │   │   └── useWebSocket.ts
│   │   └── App.tsx
│   └── package.json
├── docker-compose.yml           # All services bundled
├── Dockerfile
├── Makefile
└── docs/
    ├── VISION.md               # Product vision & roadmap source of truth
    ├── ROADMAP.md              # Week-by-week execution plan
    ├── gap-analysis.md         # Market research & positioning
    └── wakapi-activitywatch-bridge-technical-feasibility.md
```

### Commands (To Be Implemented)

**Development:**
```bash
# Run Go service locally
make run

# Run tests with race detection
make test

# Run only specific package tests
go test -v ./internal/clients/...

# Build for production
make build

# Run linter
make lint
```

**Docker development:**
```bash
# Start all services (Wakapi + ActivityWatch + Bridge + DB)
docker-compose up -d

# View logs
docker-compose logs -f bridge

# Rebuild after code changes
docker-compose up -d --build bridge

# Stop everything
docker-compose down
```

**Frontend development:**
```bash
cd web
npm install
npm run dev          # Vite dev server
npm run build        # Production build
npm test            # Run tests
```

## Architecture & System Design

### Data Flow Architecture

```
┌─────────────────────────────────────────────────────────┐
│     User's Machine (localhost) - Docker Compose         │
│                                                          │
│  ┌────────────────────────────────────────────────┐   │
│  │  Dashboard (React) - localhost:8080            │   │
│  │  - Real-time timeline                          │   │
│  │  - Insights & analytics                        │   │
│  └────────────────────────────────────────────────┘   │
│                        │                                │
│                        ▼                                │
│  ┌────────────────────────────────────────────────┐   │
│  │  Bridge Service (Go) - localhost:8081          │   │
│  │  - API aggregation (pull-based polling)        │   │
│  │  - Data correlation (interval merging)         │   │
│  │  - Background sync (every 15 minutes)          │   │
│  │  - WebSocket server (real-time updates)        │   │
│  └────────────────────────────────────────────────┘   │
│         │              │              │                │
│         ▼              ▼              ▼                │
│  ┌──────────┐  ┌──────────┐  ┌──────────────┐        │
│  │ Wakapi   │  │Activity  │  │ PostgreSQL   │        │
│  │ (3000)   │  │Watch     │  │ (Bridge DB)  │        │
│  │          │  │ (5600)   │  │              │        │
│  └──────────┘  └──────────┘  └──────────────┘        │
└─────────────────────────────────────────────────────────┘
```

### Core Technical Patterns

**1. API Client Design (Week 1-2)**
- Retry logic with exponential backoff
- Circuit breaker for failing APIs
- Timeout handling (context.WithTimeout)
- Rate limiting to respect external APIs

**2. Data Synchronization (Week 3)**
- Pull-based polling (every 15 minutes configurable)
- Checkpoint mechanism to track last sync
- No modifications to Wakapi/ActivityWatch required
- Graceful degradation when sources unavailable

**3. Interval Merging Algorithm (Week 3-4)**
```
Problem: Merge overlapping time intervals from two sources

Input:
  Wakapi:  [14:00-14:30 coding], [14:45-15:00 coding]
  ActWatch: [14:15-14:40 VSCode], [14:50-15:10 Chrome]

Output: Unified timeline with proper overlap detection
  [14:00-14:15 coding], [14:15-14:30 coding+VSCode],
  [14:30-14:40 VSCode], [14:45-14:50 coding],
  [14:50-15:00 coding+Chrome], [15:00-15:10 Chrome]

Algorithm: Sort by start time O(n log n), sweep line merge O(n)
```

**4. Time-Series Database Schema**
```sql
-- Unified events table (PostgreSQL)
CREATE TABLE events (
    id SERIAL PRIMARY KEY,
    timestamp TIMESTAMPTZ NOT NULL,
    duration INTEGER NOT NULL,           -- seconds
    event_type TEXT NOT NULL,            -- 'coding', 'browsing', 'meeting'
    category TEXT NOT NULL,              -- 'productive', 'neutral', 'distracted'

    -- Wakapi data
    project TEXT,
    language TEXT,
    editor TEXT,

    -- ActivityWatch data
    application TEXT,
    window_title TEXT,
    url TEXT,

    source TEXT NOT NULL,                -- 'wakapi', 'activitywatch', 'both'
    created_at TIMESTAMPTZ DEFAULT NOW()
);

CREATE INDEX idx_events_timestamp ON events(timestamp DESC);
CREATE INDEX idx_events_type ON events(event_type);
```

**5. Concurrency Patterns**
- Worker pools for parallel API fetching (Week 1-2)
- Channels for collecting sync results
- sync.WaitGroup for coordination
- Context for cancellation (user stops sync)

**6. Caching Strategy (Week 2)**
- In-memory cache for API responses (sync.RWMutex)
- TTL-based invalidation (5-15 minutes)
- Cache aggregated statistics more aggressively
- Database query result caching

## Key Implementation Decisions

### Week 1-2: Foundation
**Focus**: Get data flowing from both sources into Bridge database

**Critical paths:**
- Wakapi API client with retry logic
- ActivityWatch API client
- Database schema for unified events
- Background sync scheduler

**Learning objectives**: HTTP clients, goroutines, error handling

### Week 3-4: Data Correlation
**Focus**: Intelligent merging of two data sources

**Critical paths:**
- Interval merging algorithm (sort + sweep)
- Time bucket alignment (5-minute windows)
- Activity categorization rules
- Gap detection (times with only one source)

**Learning objectives**: Algorithms, time handling, data structures

### Week 5-6: Real-Time & Insights
**Focus**: WebSocket updates and basic AI patterns

**Critical paths:**
- WebSocket server for live dashboard
- Pattern detection (most productive hours)
- Context switching quantification
- Productivity scoring

**Learning objectives**: WebSocket, pattern matching, statistics

### Week 7-8: Production Ready
**Focus**: Polish, deployment, documentation

**Critical paths:**
- Docker Compose packaging
- Comprehensive README
- Health check endpoints
- Graceful shutdown

**Learning objectives**: Production concerns, deployment, documentation

## Testing Strategy

### Test-Driven Development (TDD) Mandate

**ALL code from POC onwards must have comprehensive test coverage:**

**Test Pyramid:**
1. **Unit Tests** - Individual functions, struct methods
2. **Integration Tests** - Database operations, external API clients
3. **API Tests** - HTTP endpoints, request/response validation
4. **E2E Tests** - Full user workflows via Docker Compose

**Coverage Requirements:**
- Minimum 80% code coverage
- All error paths tested
- All edge cases covered
- Critical paths have integration tests

### Go Testing Patterns
```go
// Table-driven tests (idiomatic Go)
func TestWakapiClient_GetSummary(t *testing.T) {
    tests := []struct {
        name    string
        input   time.Time
        want    *Summary
        wantErr bool
    }{
        {"valid date", time.Now(), &Summary{...}, false},
        {"no data", time.Now().AddDate(0, 0, -365), nil, true},
        {"wakapi unreachable", time.Now(), nil, true},
    }

    for _, tt := range tests {
        t.Run(tt.name, func(t *testing.T) {
            // Test implementation
        })
    }
}

// HTTP handler testing
func TestEventsHandler(t *testing.T) {
    req := httptest.NewRequest("GET", "/api/events", nil)
    w := httptest.NewRecorder()

    handler.ServeHTTP(w, req)

    // Assertions
}

// Integration test with test database
func TestPostgresStore_SaveEvent(t *testing.T) {
    // Setup test database
    db := setupTestDB(t)
    defer db.Close()

    store := NewPostgresStore(db)

    // Test actual database operations
}
```

### Test Execution

**Development workflow:**
```bash
# Run all tests with race detection
make test

# Run tests with coverage report
make test-coverage

# Run specific package tests
go test -v ./internal/clients/...

# Run only unit tests (fast)
go test -short ./...

# Run integration tests (slower)
go test -run Integration ./...
```

### Race Detection
Always run tests with race detector:
```bash
go test -race ./...
```

### Benchmarking Critical Paths
```go
func BenchmarkIntervalMerge(b *testing.B) {
    events := generateTestEvents(10000)
    b.ResetTimer()

    for i := 0; i < b.N; i++ {
        mergeIntervals(events)
    }
}
```

### E2E Testing
```bash
# Start services in test mode
docker-compose -f docker-compose.test.yml up -d

# Run E2E tests
go test -tags=e2e ./tests/e2e/...

# Cleanup
docker-compose -f docker-compose.test.yml down
```

## Error Handling Patterns

### Idiomatic Go Error Handling
```go
// Wrap errors with context
if err != nil {
    return fmt.Errorf("failed to fetch wakapi summary: %w", err)
}

// Check error types
var netErr *net.Error
if errors.As(err, &netErr) && netErr.Timeout() {
    // Handle timeout specifically
}

// Sentinel errors
var ErrNoData = errors.New("no data available for time range")
```

### External API Error Strategy
- Transient errors (network, timeout): Retry with backoff
- Client errors (400): Don't retry, log and alert
- Server errors (500): Retry limited times
- Rate limiting (429): Backoff and respect Retry-After header

## Documentation Requirements

### Code Comments
- Document WHY, not WHAT
- Explain non-obvious decisions
- Reference system design doc for complex algorithms

Example:
```go
// Use RWMutex instead of Mutex because reads vastly outnumber writes
// (dashboard queries vs periodic sync updates ~100:1 ratio)
type Cache struct {
    mu sync.RWMutex
    data map[string]CachedValue
}
```

### Design Documentation
As you implement, update:
- `docs/system-design.md` - Architecture decisions with reasoning
- `docs/algorithms.md` - Implemented algorithms with complexity analysis
- Code comments linking to design docs for complex logic

## External API Integration Notes

### Wakapi REST API
- Base URL: `http://localhost:3000` (configurable)
- Key endpoints:
  - `GET /api/summary` - Daily/weekly summaries
  - `GET /api/heartbeats` - Raw heartbeat data
- Authentication: API key in header `Authorization: Basic <key>`
- Rate limits: Not documented, use reasonable polling (15min+)

### ActivityWatch REST API
- Base URL: `http://localhost:5600` (default)
- Key endpoints:
  - `GET /api/0/buckets` - List all buckets
  - `GET /api/0/buckets/{bucket_id}/events` - Query events
- Authentication: None (localhost only)
- Query language: Custom JSON query format
- No rate limits (local API)

## Development Principles

### Go Idioms to Follow
- Accept interfaces, return structs
- Prefer small, focused interfaces (1-3 methods)
- Use table-driven tests
- Handle all errors explicitly
- Use context for cancellation/timeouts
- Package by feature, not by layer

### Code Review Checklist
Before committing:
- [ ] All errors handled
- [ ] Tests written FIRST (TDD)
- [ ] All tests passing (unit + integration + API)
- [ ] Minimum 80% code coverage achieved
- [ ] Run with `-race` flag - no race conditions
- [ ] All error paths tested
- [ ] Edge cases covered
- [ ] Benchmark performance-critical paths
- [ ] Document design decisions
- [ ] Update relevant docs (ROADMAP, system-design)

### Performance Considerations
- Benchmark before optimizing
- Profile with pprof when investigating slowness
- Database queries: Use EXPLAIN ANALYZE
- Concurrent operations: Limit worker pool size
- Memory: Pre-allocate slices when size known

## Security Considerations

### Data Privacy
- Never log sensitive data (URLs, file paths, window titles)
- Encrypt database at rest (production)
- Use HTTPS for any remote connections
- Sanitize data before logging

### Authentication (Future)
- JWT for API authentication
- Bcrypt for password hashing
- Rate limiting on auth endpoints
- CORS configuration for browser access

## Roadmap Checkpoints

### POC Success Criteria (Week 2)
- [ ] Wakapi and ActivityWatch collecting data
- [ ] Bridge successfully polls both APIs
- [ ] Unified timeline displays in dashboard
- [ ] Docker Compose brings everything up

### MVP Success Criteria (Week 4)
- [ ] 7-day historical data accessible
- [ ] Activity categorization working
- [ ] Data export to CSV/JSON
- [ ] Production-quality documentation

### v1.0 Launch Criteria (Week 8)
- [ ] Real-time WebSocket updates
- [ ] AI insights generation
- [ ] Mobile-responsive dashboard
- [ ] Deployed to production (self-hosted)
- [ ] Community feedback gathered (r/selfhosted)

## Resources & References

### Go Learning Resources
- "Concurrency in Go" by Katherine Cox-Buday (Chapters 2-4 essential)
- Effective Go: https://golang.org/doc/effective_go
- Wakapi source code: Study as reference for patterns

### System Design Resources
- Review `docs/gap-analysis.md` for market context
- Review `docs/wakapi-activitywatch-bridge-technical-feasibility.md` for architecture decisions
- "Designing Data-Intensive Applications" (Chapters 1-3, 5, 11)

### Community
- Gophers Slack #newbies - Post for code reviews
- r/golang - Architecture feedback
- r/selfhosted - User feedback and launch

## Common Pitfalls to Avoid

### Go-Specific
- **Range loop variable capture**: Use loop variable directly in goroutines
- **Pointer vs value receivers**: Default to value, use pointer only when mutating
- **Not closing channels**: Always close channels when done writing
- **Ignoring context cancellation**: Check `ctx.Done()` in long operations

### Architecture
- **Over-engineering early**: Start simple, refactor when needed
- **Not handling API failures**: External APIs will fail, plan for it
- **Ignoring time zones**: Always use UTC internally, convert for display
- **Not benchmarking**: Measure performance before optimizing

### Process
- **Scope creep**: Stick to weekly plan, new ideas go to Future.md
- **Skipping tests**: Write tests as you build, not after
- **Poor commit messages**: Use conventional commits format
- **Not documenting decisions**: Future you will thank present you

---

**Last Updated**: November 9, 2025
**Project Phase**: Planning → Ready to build
**Next Milestone**: Week 1 Docker setup + Wakapi client (starting Monday)
