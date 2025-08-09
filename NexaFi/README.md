# Themed Smart Contract Collection - Stacks Blockchain

A collection of three thematically distinct smart contracts for the Stacks blockchain, each implementing a collateralized synthetic asset system with unique branding, terminology, and creative elements while maintaining identical core functionality.

## 🌊 NexaFi: Ocean-Backed Liquid Assets
**Maritime-themed synthetic asset protocol**

### Overview
AquaVault transforms the concept of collateralized debt positions into an oceanic adventure. Sailors embark on voyages, depositing treasure to craft magical pearls backed by the depth readings of ocean currents.

### Key Terminology
- **Ocean Keeper**: Contract owner/administrator
- **Admirals**: Governance members with fleet command authority
- **Navigators**: Oracle operators who read tide conditions
- **Sailors**: Users who create positions
- **Treasure**: Collateral (STX tokens)
- **Pearls**: Synthetic assets backed by treasure
- **Ocean Currents**: Different synthetic asset types
- **Voyages**: User positions/debt positions
- **Tide Readings**: Price feed data
- **Maritime Tributes**: Protocol fees

### Core Functions
```clarity
;; Create pearl positions
(craft-ocean-pearls current-id treasure-amount pearl-amount)

;; Add more treasure to existing voyage
(deposit-treasure current-id amount)

;; Redeem pearls for treasure
(recover-treasure current-id pearl-amount)

;; Update tide readings (price feeds)
(record-tide-reading current-id depth-value)
```

### Unique Features
- Storm conditions can pause operations
- Calm seas requirement for treasure recovery
- Maritime tribute system with shipwreck penalties
- Tide freshness validation (24-hour data expiry)

---

## ⭐ StarForge: Cosmic Energy Crystallization Protocol
**Galactic-themed synthetic asset protocol**

### Overview
StarForge enables space explorers to harvest cosmic energy and forge stellar crystals. The protocol operates across different star systems, with astro-navigators providing stellar sensor data for crystal formation.

### Key Terminology
- **Cosmic Architect**: Contract owner/administrator
- **Commanders**: Governance members with fleet authority
- **Astro-Navigators**: Oracle operators for stellar sensors
- **Explorers**: Users who create positions
- **Cosmic Energy**: Collateral (STX tokens)
- **Stellar Crystals**: Synthetic assets backed by energy
- **Star Systems**: Different synthetic asset types
- **Expeditions**: User positions/debt positions
- **Stellar Sensors**: Price feed mechanisms
- **Galactic Taxation**: Protocol fees

### Core Functions
```clarity
;; Forge stellar crystals
(forge-stellar-crystals system-id energy-amount crystal-amount)

;; Harvest additional energy
(harvest-more-energy system-id amount)

;; Extract crystals for energy
(extract-cosmic-energy system-id crystal-amount)

;; Update stellar sensor data
(update-stellar-sensors system-id energy-level)
```

### Unique Features
- Solar storm emergency protocols
- Hyperspace cooldown periods
- Galactic tax system with solar flare penalties
- Starlight sensor data validation
- Energy stability ratio calculations

---

## 🌲 DruidVault: Mystical Essence Cultivation Protocol
**Forest/Nature-themed synthetic asset protocol**

### Overview
DruidVault allows druids to cultivate mystical seeds using forest essence. The protocol operates through sacred groves, with forest sages providing moonlight divination for proper seed growth harmonics.

### Key Terminology
- **Forest Guardian**: Contract owner/administrator
- **Elder Circle**: Governance members with ritual authority
- **Forest Sages**: Oracle operators for moonlight divination
- **Druids**: Users who create positions
- **Forest Essence**: Collateral (STX tokens)
- **Mystical Seeds**: Synthetic assets backed by essence
- **Sacred Groves**: Different synthetic asset types
- **Cultivations**: User positions/debt positions
- **Moonlight Oracles**: Price feed mechanisms
- **Sacred Offerings**: Protocol fees

### Core Functions
```clarity
;; Cultivate mystical seeds
(cultivate-mystical-seeds grove-id essence-amount seed-amount)

;; Infuse more essence
(infuse-more-essence grove-id amount)

;; Harvest seeds for essence
(harvest-essence grove-id seed-amount)

;; Perform moonlight divination
(divine-moonlight grove-id essence-power)
```

### Unique Features
- Mystical storm protection rituals
- Meditation period requirements
- Sacred offering system with blight cleansing costs
- Moonlight divination cycles
- Harmony balance ratio calculations

---

## 🏗️ Core Architecture

All three contracts share the same fundamental architecture while using different naming conventions:

### Essential Components

1. **Collateralization System**
   - Minimum 150% collateral ratio required
   - Dynamic ratio calculations based on price feeds
   - Proportional redemption mechanisms

2. **Governance Structure**
   - Contract owner with administrative privileges
   - Authorized governance members for parameter updates
   - Oracle operators for price feed management

3. **Fee System**
   - Creation fees (0.5% default)
   - Redemption fees (0.25% default)
   - Liquidation penalties (5% default)
   - Treasury accumulation and withdrawal

4. **Safety Mechanisms**
   - Emergency pause functionality
   - Cooldown periods for operations
   - Price feed expiration validation
   - Position overcollateralization requirements

### Technical Specifications

- **Blockchain**: Stacks
- **Language**: Clarity
- **Token Standard**: STX native transfers
- **Price Feed**: Internal oracle system
- **Collateral Type**: STX tokens only

### Error Codes
Each contract implements 16 unique error codes (100-115, 200-215, 300-315, 400-415) maintaining the same logical structure:

- Owner/admin only operations
- Insufficient collateral
- Invalid amounts (min/max)
- Asset/system validation
- Authorization checks
- Operational safety checks

---

## 🚀 Deployment Instructions

### Prerequisites
- Stacks CLI installed
- STX tokens for deployment
- Private key configured

### Deployment Steps
1. Choose your preferred theme (AquaVault, StarForge, or DruidVault)
2. Deploy the contract to Stacks testnet/mainnet
3. Initialize supported assets using the respective functions:
   - AquaVault: `chart-new-current`
   - StarForge: `chart-star-system`
   - DruidVault: `consecrate-grove`
4. Set up oracle operators for price feeds
5. Configure governance members if desired

### Example Deployment (AquaVault)
```bash
# Deploy contract
stx deploy_contract aquavault.clar --network testnet

# Initialize ocean current for BTC
(contract-call? .aquavault chart-new-current "BTC" u8)

# Set up navigator for price feeds
(contract-call? .aquavault appoint-navigator 'ST1HTBVD3JG9C05J7HBJTHGR0GGW7KXW28M5JS8QE)
```

---

## 🔧 Usage Examples

### Creating a Position (AquaVault Theme)
```clarity
;; Sailor deposits 1000 STX to craft 500 BTC-pearls
(contract-call? .aquavault craft-ocean-pearls "BTC" u1000000000000 u50000000000)
```

### Adding Collateral (StarForge Theme)
```clarity
;; Explorer harvests additional 500 STX energy
(contract-call? .starforge harvest-more-energy "ETH" u500000000000)
```

### Redeeming Assets (DruidVault Theme)
```clarity
;; Druid harvests 250 seeds to reclaim essence
(contract-call? .druidvault harvest-essence "GOLD" u25000000000)
```

---

## 📊 Monitoring & Analytics

### Key Metrics to Track
- Total collateral locked per asset type
- Number of active positions
- Average collateralization ratios
- Protocol fee accumulation
- Price feed update frequency

### Read-Only Functions
Each contract provides comprehensive read-only functions for analytics:

```clarity
;; Position information
(get-[voyage/expedition/cultivation]-details user asset-id)

;; Asset statistics
(get-[current/system/grove]-stats asset-id)

;; Protocol metrics
(get-[ocean/galactic/sacred]-treasury)
(get-[tribute/tax/offering]-rates)
```

---

## 🛡️ Security Considerations

### Built-in Safety Features
- **Price Feed Validation**: 24-hour expiration on all price data
- **Cooldown Periods**: Prevents rapid position manipulation
- **Collateral Ratios**: 150% minimum prevents undercollateralization
- **Emergency Pauses**: Governance can halt operations during issues
- **Fee Caps**: Maximum fee rates prevent excessive charges

### Best Practices
- Monitor collateralization ratios regularly
- Keep price feeds updated within expiration windows
- Use emergency pause functionality during market volatility
- Regular governance parameter reviews
- Oracle operator security procedures

---

## 🌟 Unique Selling Points

### For Developers
- **Creative Themes**: Engaging narratives make DeFi more accessible
- **Identical Core Logic**: Easy to understand variations of proven architecture
- **Comprehensive Testing**: Each theme maintains the same reliability
- **Extensible Design**: Easy to add new asset types or features

### For Users
- **Familiar Mechanics**: Same underlying DeFi primitives
- **Thematic Engagement**: Choose your preferred aesthetic
- **Educational Value**: Learn DeFi concepts through creative metaphors
- **Complete Functionality**: Full-featured synthetic asset protocols

---

## 🤝 Contributing

### Development Setup
1. Clone the repository
2. Install Clarinet for local testing
3. Run test suites for each contract variant
4. Maintain thematic consistency in additions

### Testing
Each contract should pass identical test suites with adjusted naming:
- Position creation and management
- Fee calculation accuracy
- Oracle integration
- Governance functions
- Emergency procedures

### Code Style
- Maintain thematic naming consistency
- Preserve error code ranges (100s, 200s, 300s, 400s)
- Document all public functions with theme-appropriate comments
- Keep function signatures identical across themes

---