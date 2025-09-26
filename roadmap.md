# Spotify DJ Playlist Reordering Tool - Roadmap

## Overview
Build a scalable application that uses Spotify's API to analyze playlists and reorder tracks based on DJ principles including beatmatching, harmonic mixing, and energy flow management.

## Core Features

### Phase 1: Foundation
- Spotify API integration and OAuth authentication
- Basic playlist retrieval and modification
- Track audio feature analysis (BPM, key, energy, danceability)
- Simple BPM-based reordering algorithm

### Phase 2: DJ Intelligence
- Harmonic mixing using Camelot Wheel/Open Key notation
- Energy flow management (intro → build → peak → outro)
- Beatmatching with BPM tolerance ranges
- Key compatibility matrix implementation

### Phase 3: Advanced Features
- Multiple sorting strategies (club set, radio mix, workout)
- Tempo transition smoothing
- Genre-aware mixing rules
- User preference learning
- Batch playlist processing

### Phase 4: Scale & Polish
- Web interface for playlist management
- Real-time preview and manual adjustments
- Export capabilities (M3U, CSV)
- Analytics and mixing insights
- API rate limiting and caching

## File Structure

```
src/
├── index.js                    # Application entry point
├── config/
│   ├── spotify.js             # Spotify API configuration
│   ├── constants.js           # DJ mixing constants and rules
│   └── environment.js         # Environment variable management
├── auth/
│   ├── spotifyAuth.js         # OAuth flow implementation
│   └── tokenManager.js        # Token refresh and storage
├── services/
│   ├── spotifyService.js      # Spotify API wrapper
│   ├── playlistService.js     # Playlist CRUD operations
│   └── audioAnalysisService.js # Audio feature processing
├── algorithms/
│   ├── beatmatcher.js         # BPM matching and tempo analysis
│   ├── harmonicMixer.js       # Key compatibility and harmonic mixing
│   ├── energyFlowManager.js   # Energy curve management
│   └── djSorter.js           # Main sorting orchestrator
├── models/
│   ├── Track.js              # Track data model with audio features
│   ├── Playlist.js           # Playlist data model
│   └── MixingRules.js        # DJ rules and constraints
├── utils/
│   ├── keyConversion.js      # Pitch class to Camelot/Open Key conversion
│   ├── bpmAnalysis.js        # BPM tolerance and transition logic
│   ├── logger.js             # Logging utility
│   └── validators.js         # Input validation helpers
├── api/
│   ├── routes/
│   │   ├── playlists.js      # Playlist management endpoints
│   │   ├── auth.js           # Authentication endpoints
│   │   └── analysis.js       # Track analysis endpoints
│   └── middleware/
│       ├── auth.js           # Authentication middleware
│       └── rateLimiter.js    # API rate limiting
├── web/
│   ├── public/
│   │   ├── index.html        # Web interface
│   │   ├── style.css         # Styling
│   │   └── app.js           # Frontend JavaScript
│   └── templates/            # Server-side templates
└── tests/
    ├── unit/
    │   ├── algorithms/       # Algorithm unit tests
    │   ├── services/         # Service unit tests
    │   └── utils/           # Utility unit tests
    ├── integration/         # API integration tests
    └── fixtures/           # Test data and mock playlists
```

## DJ Principles Implementation

### 1. Beatmatching
- **BPM Analysis**: Use Spotify's tempo data with ±3 BPM tolerance
- **Transition Logic**: Gradual tempo changes (max 10 BPM jumps)
- **Half/Double Time**: Recognize 2:1 and 1:2 tempo relationships

### 2. Harmonic Mixing
- **Key Detection**: Convert Spotify pitch class to Camelot Wheel notation
- **Compatible Keys**: Adjacent keys, relative major/minor, perfect fifths
- **Clash Avoidance**: Skip keys that create dissonance

### 3. Energy Flow Management
- **Energy Mapping**: Use Spotify's energy + danceability values (0-1)
- **Curve Types**:
  - Club Set: Gradual build → sustained peak → gradual outro
  - Radio Mix: Consistent high energy with strategic drops
  - Workout: Alternating high/medium energy cycles

### 4. Genre Considerations
- **Style Consistency**: Avoid jarring genre jumps
- **Era Awareness**: Group tracks by decade for smooth transitions
- **Mood Matching**: Use valence to maintain emotional consistency

## Technical Architecture

### Data Flow
1. **Authentication**: OAuth with Spotify, token management
2. **Playlist Fetch**: Retrieve tracks with audio features
3. **Analysis**: Process BPM, key, energy, and metadata
4. **Algorithm**: Apply DJ rules and sorting strategy
5. **Reorder**: Update Spotify playlist with new track order
6. **Feedback**: Provide mixing insights and suggestions

### Scalability Considerations
- **Rate Limiting**: Respect Spotify API limits (requests per second)
- **Caching**: Cache audio features to reduce API calls
- **Async Processing**: Handle large playlists with job queues
- **Error Handling**: Graceful degradation for missing audio data
- **Logging**: Comprehensive logging for debugging and analytics

## Development Phases

### Sprint 1 (Foundation)
- Set up Node.js project structure
- Implement Spotify OAuth authentication
- Create basic playlist retrieval
- Build simple BPM-based sorting

### Sprint 2 (Core DJ Features)
- Implement harmonic mixing logic
- Add energy flow management
- Create comprehensive sorting algorithm
- Add playlist modification capability

### Sprint 3 (Enhancement)
- Build web interface
- Add multiple sorting strategies
- Implement user preferences
- Create preview functionality

### Sprint 4 (Production Ready)
- Add comprehensive error handling
- Implement rate limiting and caching
- Create deployment configuration
- Add monitoring and analytics

## Success Metrics
- Successful playlist reordering with smooth transitions
- Maintained energy flow throughout sets
- Compatible key transitions (>80% harmonic compatibility)
- User satisfaction with generated mix quality
- API performance under various playlist sizes (50-1000+ tracks)