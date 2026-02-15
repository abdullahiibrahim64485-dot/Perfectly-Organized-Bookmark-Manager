# Perfectly Organized Bookmark Manager

A decentralized bookmark management system built on the Stacks blockchain using Clarity smart contracts. This project provides a secure, immutable, and AI-powered solution for organizing and managing your digital bookmarks with advanced tagging, categorization, and predictive analytics.

## Overview

The Perfectly Organized Bookmark Manager is designed to solve the common problem of browser tab overload and disorganized bookmarks. By leveraging blockchain technology, it ensures your bookmarks are permanently stored, searchable, and organized in a way that adapts to your usage patterns.

## Features

### Core Functionality
- **Decentralized Storage**: Store bookmarks permanently on the Stacks blockchain
- **Advanced Tagging System**: Multi-level tagging with hierarchical organization
- **Search & Discovery**: Powerful search capabilities across titles, URLs, tags, and descriptions
- **Access Control**: User-owned bookmark collections with privacy controls
- **Migration Tracking**: Built-in analytics to track bookmark usage and organization patterns

### Smart Contracts

#### 1. Bookmark Migration Abandonment Timer
Tracks and predicts user engagement with bookmark migration tasks:
- Records migration sessions and completion rates
- Calculates abandonment probability based on historical patterns
- Provides insights into user commitment levels
- Helps identify optimal times for bookmark organization

#### 2. Tag Taxonomy Bikeshedding Duration
Manages tag creation and measures decision-making patterns:
- Tracks time spent on tag naming decisions
- Monitors tag hierarchy debates and changes
- Provides metrics on taxonomical organization efficiency
- Helps users understand their organization style

## Architecture

### Data Structures

**Bookmarks**: Core bookmark entries with metadata
- URL (required)
- Title
- Description
- Tags (multiple)
- Category
- Creation timestamp
- Last accessed timestamp
- Priority level

**Tags**: Hierarchical tag system
- Tag name
- Parent tag (for hierarchies)
- Usage count
- Creation date

**User Sessions**: Track user interaction patterns
- Session start/end times
- Actions performed
- Bookmarks created/modified
- Decision duration metrics

## Getting Started

### Prerequisites
- [Clarinet](https://github.com/hirosystems/clarinet) - Clarity runtime
- [Node.js](https://nodejs.org/) v16+ (for testing)
- [Git](https://git-scm.com/)

### Installation

1. Clone the repository:
```bash
git clone https://github.com/egisaba22-del/Perfectly-Organized-Bookmark-Manager.git
cd Perfectly-Organized-Bookmark-Manager
```

2. Install dependencies:
```bash
npm install
```

3. Check contract syntax:
```bash
clarinet check
```

4. Run tests:
```bash
npm test
```

## Usage

### Adding Bookmarks
```clarity
(contract-call? .bookmark-migration-abandonment-timer add-bookmark 
  "https://example.com" 
  "Example Site" 
  "A useful example website"
  (list "development" "tools"))
```

### Creating Tag Taxonomies
```clarity
(contract-call? .tag-taxonomy-bikeshedding-duration create-tag 
  "development-utilities" 
  (some "dev-tools"))
```

### Querying Bookmarks
```clarity
(contract-call? .bookmark-migration-abandonment-timer get-user-bookmarks tx-sender)
```

## Smart Contract Details

### Bookmark Migration Abandonment Timer
- **Purpose**: Track and predict bookmark migration completion
- **Key Functions**:
  - `start-migration-session`: Begin a new bookmark import session
  - `record-bookmark-action`: Log user actions during migration
  - `calculate-abandonment-risk`: Predict likelihood of incomplete migration
  - `get-session-stats`: Retrieve session performance metrics

### Tag Taxonomy Bikeshedding Duration
- **Purpose**: Measure and optimize tag organization decisions
- **Key Functions**:
  - `start-tag-decision`: Begin timing a tag naming decision
  - `finalize-tag-decision`: Complete and record decision duration
  - `get-average-decision-time`: Calculate user's average decision time
  - `suggest-tag-name`: Provide tag suggestions based on patterns

## Development

### Running Local Devnet
```bash
clarinet integrate
```

### Testing Contracts
```bash
clarinet test
```

### Formatting Code
```bash
clarinet format
```

## Security Considerations

- All bookmarks are owned by the wallet address that created them
- Private bookmarks are only accessible to the owner
- Public bookmarks can be shared via read-only access
- No cross-contract dependencies to minimize attack surface
- All state changes are auditable on-chain

## Contributing

Contributions are welcome! Please follow these guidelines:
1. Fork the repository
2. Create a feature branch
3. Write tests for new functionality
4. Ensure all tests pass with `clarinet check`
5. Submit a pull request with a clear description

## License

MIT License - See LICENSE file for details

## Roadmap

- [ ] Browser extension integration
- [ ] AI-powered tag suggestions
- [ ] Collaborative bookmark collections
- [ ] Export/import from major browsers
- [ ] Mobile app support
- [ ] Social bookmark sharing features

## Support

For questions, issues, or suggestions:
- Open an issue on GitHub
- Check the [Clarity documentation](https://docs.stacks.co/clarity)
- Join the Stacks community Discord

## Acknowledgments

Built with [Clarinet](https://github.com/hirosystems/clarinet) by Hiro Systems
Powered by the [Stacks Blockchain](https://www.stacks.co/)

---

**Note**: This is the 47th attempt to finally organize those 3,847 browser tabs into a searchable, AI-powered knowledge graph. This time it's different—it's on the blockchain! 🚀
