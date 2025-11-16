# Contact Monitoring iOS SDK - Technical Documentation

## Project Overview

**Repository**: Contact Monitoring iOS SDK
**Owner**: MappedIn
**License**: MIT
**Language**: Swift
**Platform**: iOS 13.0+
**Dependency Management**: CocoaPods

### Purpose

This iOS SDK is part of a larger contact monitoring/tracing solution designed to track user positions within mapped indoor venues. It enables privacy-conscious location tracking for contact monitoring purposes by:

- Tracking user location within specific venues using GPS and venue geometry
- Implementing geofencing to automatically start/stop tracking when entering/exiting venues
- Batching and transmitting position data to a backend ingestion API
- Managing device activation and authentication
- Providing delegate callbacks for tracking status and location updates

### Related Components

This SDK is one part of a three-component system:

1. **iOS SDK** (this repository) - Client-side position tracking
2. **[Ingestion API](https://github.com/MappedIn/contact-monitoring-ingest-api)** - Backend data collection
3. **[Dashboard](https://github.com/MappedIn/contact-monitoring-dashboard)** - Contact monitoring visualization

---

## Architecture

### Core Components

#### 1. **MiPositionManager** (`cmsdk/MiPositionManager.swift`)
The main SDK interface that orchestrates all tracking functionality:
- Device lifecycle management (activation, consent)
- Token-based authentication with auto-refresh
- Venue downloading via MappedinVenueFormat SDK
- Location tracking coordination
- Delegate pattern for event callbacks

#### 2. **GeofenceManager** (`cmsdk/Managers/GeofenceManager.swift`)
Handles geofence setup and region monitoring:
- Creates circular geofence regions around venues
- Monitors entry/exit events
- Automatically starts/stops tracking based on location

#### 3. **VenueManager** (`cmsdk/Managers/VenueManager.swift`)
Sophisticated geometry calculations:
- **Point-in-polygon detection** using ray casting algorithm
- **Minimum bounding circle** algorithm for geofence creation (Welzl's algorithm)
- Supports complex multi-polygon venue geometries
- Handles inner polygons (holes in venue boundaries)

#### 4. **CoreDataManager** (`cmsdk/Managers/CoreDataManager.swift`)
Local data persistence layer:
- Stores device information (UUID, activation status, auth tokens)
- Caches location points before upload
- Manages upload status tracking

#### 5. **HttpClient** (`cmsdk/HttpClient.swift`)
Network communication:
- Device activation endpoints
- Token retrieval and refresh
- Batch position upload with authorization

### Data Models

#### CoreData Entities

**Device** (`Device+CoreDataClass.swift`, `Device+CoreDataProperties.swift`)
```swift
- id: UUID (unique device identifier)
- type: String (device model)
- isActivated: Bool (activation status)
- hasUserConsent: Bool (GDPR/privacy consent)
- venue: String (assigned venue slug)
- authToken: String (JWT for API auth)
- expiresAt: Date (token expiration)
```

**Location** (`Location+CoreDataClass.swift`, `Location+CoreDataProperties.swift`)
```swift
- latitude: Double
- longitude: Double
- accuracy: Double
- floor: Int32
- deviceId: String
- venueId: String
- createdAt: Date
- uploadStatus: Int16 (notSent=0, sent=1)
```

#### Plain Objects

**Venue** (`cmsdk/Models/Venue.swift`)
- Contains venue polygons from MVF data
- Calculates geofence regions
- Provides point-in-venue checking

**MVFCredentials** (`cmsdk/Models/MVFCredentials.swift`)
- MappedinVenueFormat API credentials
- Can be passed programmatically or via Info.plist

**Token** (`cmsdk/Models/Token.swift`)
- JWT authentication token
- Expiration timestamp

### Enums

- **PositionStatus**: `inside` | `outside` (venue boundary)
- **TrackingStatus**: `started` | `stopped`
- **DeviceStatus**: `activated` | `inactivated`
- **TokenStatus**: `success` | `failure`

### Delegate Protocol

**PositionDelegate** (`cmsdk/Delegates/PositionDelegate.swift`)
```swift
protocol PositionDelegate {
    func onAuthorizationUpdate(authorizationStatus: CLAuthorizationStatus)
    func onLocationUpdate(location: CLLocation, positionStatus: PositionStatus)
    func onTrackingUpdate(trackingStatus: TrackingStatus)
    func onVenueLoaded(venue: Venue?)
}
```

---

## How It Works

### Initialization Flow

1. Developer creates `MiPositionManager` with:
   - Backend URL (ingestion API endpoint)
   - CMKey (device activation code)
   - MVF credentials (for venue data download)
   - Optional update interval (default: 300 seconds)

2. Set delegate to receive callbacks
3. Call `setUserConsent(true)` to grant tracking permission
4. Call `startMonitoring()` to begin

### Tracking Lifecycle

```
startMonitoring()
    ↓
Check user consent (abort if false)
    ↓
Check device activation
    ↓
Activate device if needed (POST /device/{id}/activate)
    ↓
Get auth token (GET /device/{id}/token)
    ↓
Download venue data via MappedinVenueFormat SDK
    ↓
Calculate geofence region (minimum bounding circle)
    ↓
Request location permissions (Always Authorization)
    ↓
Start location updates & geofence monitoring
    ↓
On location update:
    - Check if in geofence (stop if outside)
    - Check if in venue polygon (ignore if outside)
    - Store location in CoreData
    - Every {updateInterval} seconds: batch upload to server
    ↓
On geofence exit:
    - Stop tracking
    ↓
On geofence entry:
    - Resume tracking
```

### Location Upload System

The SDK implements intelligent batching:

1. **Local Storage**: Each location update is saved to CoreData with `uploadStatus = notSent`

2. **Upload Trigger**: Every `serverUpdateInterval` seconds (default: 300), checks oldest pending location

3. **Batch Processing**:
   - Fetches all locations with `uploadStatus = notSent`
   - Chunks into batches of 500 locations (throttling)
   - Marks as `uploadStatus = sent`
   - POSTs to `/positions` endpoint with Bearer token

4. **Error Handling**:
   - On success (HTTP 200-300): Delete from CoreData
   - On failure: Revert to `uploadStatus = notSent` for retry

### Geofencing Strategy

The SDK uses a **dual-region approach**:

1. **Primary Region**: Minimum bounding circle with 200m minimum radius
   - Used for iOS geofence monitoring
   - Triggers entry/exit callbacks

2. **Padded Region**: Primary region + 100m buffer
   - Used for in-app geofence checking
   - Accounts for iOS geofence inaccuracy (can trigger early)

This prevents premature tracking stops due to GPS drift near boundaries.

### Geometry Algorithms

#### Point-in-Polygon (Ray Casting)
Located in `VenueManager.isInVenue()`:
- Casts ray from point to infinity
- Counts polygon edge intersections
- Odd count = inside, even count = outside
- Handles multi-polygon venues with holes

#### Minimum Bounding Circle (Welzl's Algorithm)
Located in `VenueManager.makeCircle()`:
- Randomized incremental algorithm
- O(n) expected time complexity
- Finds smallest circle enclosing all venue points
- Used to create efficient geofence regions
- Reference: [Nayuki's Smallest Enclosing Circle](https://www.nayuki.io/page/smallest-enclosing-circle)

---

## What's Been Done

### ✅ Completed Features

1. **Core SDK Functionality**
   - Complete position tracking system
   - Background location updates
   - Geofence-based automatic start/stop
   - Venue boundary detection

2. **Authentication & Security**
   - Device activation with invite codes
   - JWT token-based API authentication
   - Automatic token refresh on expiration
   - User consent management (GDPR-friendly)

3. **Data Management**
   - CoreData persistence layer
   - Batch upload system with retry logic
   - Upload status tracking
   - Efficient data cleanup after successful uploads

4. **Venue Integration**
   - MappedinVenueFormat SDK integration
   - GeoJSON building data parsing
   - Multi-polygon venue support
   - Automatic geofence calculation

5. **Sample Application**
   - Working demo app in `sampleapp/`
   - MapKit visualization of venues and geofences
   - Real-time tracking status display
   - GPX simulation support (`Office.gpx`)

6. **Developer Experience**
   - Clear delegate pattern for events
   - Optional Info.plist configuration
   - Comprehensive inline documentation
   - README with setup instructions

### 📦 Dependencies

- **MappedinVenueFormat** (1.0.4): Venue data download and parsing
- **Zip** (1.1.0): Dependency of MappedinVenueFormat

---

## What's Worked Well

### ✨ Strengths

1. **Elegant Architecture**
   - Clean separation of concerns (managers, models, delegates)
   - Protocol-oriented design
   - Well-structured extensions

2. **Sophisticated Geometry**
   - Production-quality point-in-polygon implementation
   - Optimal geofence sizing with minimum bounding circle
   - Handles complex venue shapes

3. **Battery Efficiency Considerations**
   - Geofence-based activation (doesn't track everywhere)
   - Configurable update intervals
   - Batch uploads reduce network operations

4. **Privacy-First Design**
   - Explicit user consent requirement
   - Tracking only within specific venues
   - Automatic stop when leaving venue

5. **Resilient Data Pipeline**
   - Local persistence prevents data loss
   - Retry mechanism for failed uploads
   - Upload status tracking

---

## What Hasn't Worked / Known Issues

### ⚠️ Potential Problems

1. **iOS API Deprecation Risk**
   - Using older location authorization APIs
   - May need updates for iOS 14+ privacy features
   - `requestAlwaysAuthorization()` more restrictive in newer iOS

2. **Testing Gaps**
   - No visible unit tests
   - No integration tests
   - No CI/CD pipeline
   - Hard to verify geometry algorithms

3. **Limited Error Handling**
   - Network failures mostly just print errors
   - No exponential backoff for retries
   - No user-facing error messages
   - Silent failures in several places

4. **Configuration Issues**
   - Hardcoded placeholder values in sample app:
     ```swift
     var positionManager = MiPositionManager(
         baseUrl: "ENTER SERVER URL HERE",
         CMKey: "ENTER CM KEY HERE"
     )
     ```
   - Requires manual Info.plist editing
   - No environment-based configuration

5. **Accuracy Limitations**
   - GPS accuracy degrades significantly indoors
   - Floor detection unreliable without beacons
   - Horizontal accuracy can be 10-50m inside buildings
   - No integration with indoor positioning systems

6. **Battery Drain**
   - Continuous GPS with `pausesLocationUpdatesAutomatically = false`
   - Background location updates always enabled when tracking
   - 300-second update interval still frequent for battery

7. **Privacy Concerns**
   - This is contact tracing software (sensitive use case)
   - No documentation on data retention
   - No user data export/deletion APIs
   - Limited transparency about data usage

8. **API Documentation**
   - Backend API endpoints not documented in this repo
   - Expected request/response formats unclear
   - Error codes not documented
   - No OpenAPI/Swagger spec

9. **Platform Limitations**
   - iOS-only (no Android counterpart visible)
   - CocoaPods-only (no SPM or Carthage support)
   - Minimum iOS 13.0 (reasonable but excludes older devices)

10. **Production Readiness**
    - No logging framework (just `print()` statements)
    - No analytics/telemetry
    - No crash reporting integration
    - No performance monitoring

---

## What's Next To Do

### 🔧 Recommended Improvements

#### High Priority

1. **Add Comprehensive Testing**
   ```
   - Unit tests for VenueManager geometry algorithms
   - Unit tests for Location/Device CoreData operations
   - Mock network tests for HttpClient
   - Integration tests for full tracking flow
   - UI tests for sample app
   - Add test coverage reporting
   ```

2. **Modernize iOS Location APIs**
   ```
   - Support iOS 14+ approximate location
   - Implement new authorization flow
   - Add location accuracy management
   - Update background location justification
   - Add App Tracking Transparency compliance
   ```

3. **Improve Error Handling**
   ```
   - Define error types/enums
   - Add user-facing error messages
   - Implement retry with exponential backoff
   - Add offline mode with sync on reconnect
   - Log errors properly (not just print)
   ```

4. **Security Enhancements**
   ```
   - Certificate pinning for API calls
   - Secure token storage in Keychain (not CoreData)
   - Request signing
   - Rate limiting on client side
   - Add device fingerprinting
   ```

#### Medium Priority

5. **Swift Package Manager Support**
   ```
   - Add Package.swift manifest
   - Migrate from CocoaPods to SPM
   - Support both package managers
   - Update documentation
   ```

6. **Better Configuration Management**
   ```
   - Support .xcconfig files
   - Environment-based configuration
   - Build scheme variants (dev/staging/prod)
   - Remove hardcoded placeholders
   ```

7. **Enhanced Sample App**
   ```
   - Configuration UI (no code changes needed)
   - Settings screen for consent/preferences
   - Upload status visualization
   - Device activation flow UI
   - Error state handling
   ```

8. **Documentation Improvements**
   ```
   - Add API endpoint documentation
   - Create architecture diagrams
   - Add sequence diagrams
   - Document privacy considerations
   - Add migration guides
   - Create video tutorials
   ```

9. **Logging & Monitoring**
   ```
   - Integrate CocoaLumberjack or similar
   - Add log levels (debug/info/warn/error)
   - Crash reporting (Crashlytics/Sentry)
   - Analytics events
   - Performance monitoring
   ```

10. **Battery Optimization**
    ```
    - Implement adaptive location accuracy
    - Use visit monitoring when stationary
    - Reduce update frequency when not moving
    - Add battery level awareness
    - Allow user-configurable accuracy/battery tradeoff
    ```

#### Low Priority

11. **CI/CD Pipeline**
    ```
    - GitHub Actions workflow
    - Automated testing on PR
    - Automated releases
    - Code coverage enforcement
    - Linting (SwiftLint)
    - Automated documentation generation
    ```

12. **Advanced Features**
    ```
    - Bluetooth beacon support for indoor positioning
    - Floor detection improvements
    - Multi-venue support in single session
    - Offline venue data caching
    - Background sync optimization
    - Export tracking data for user
    ```

13. **Developer Tools**
    ```
    - Debug mode with verbose logging
    - Simulator location injection
    - Visual geofence/venue debugging
    - Network request inspector
    - CoreData inspector helper
    ```

14. **Accessibility & Localization**
    ```
    - Add i18n support
    - Localize error messages
    - VoiceOver support in sample app
    - Dynamic type support
    ```

---

## Project Structure

```
contact-monitoring-ios-sdk/
├── cmsdk/                          # Main SDK code
│   ├── MiPositionManager.swift     # Primary SDK interface
│   ├── HttpClient.swift            # Network layer
│   ├── Device+CoreDataClass.swift  # Device entity
│   ├── Device+CoreDataProperties.swift
│   ├── Location+CoreDataClass.swift # Location entity
│   ├── Location+CoreDataProperties.swift
│   ├── Delegates/
│   │   └── PositionDelegate.swift  # Event callback protocol
│   ├── Managers/
│   │   ├── CoreDataManager.swift   # Persistence layer
│   │   ├── GeofenceManager.swift   # Geofence monitoring
│   │   └── VenueManager.swift      # Geometry calculations
│   ├── Models/
│   │   ├── Building.swift          # GeoJSON parsing
│   │   ├── MVFCredentials.swift    # API credentials
│   │   ├── Token.swift             # Auth token
│   │   ├── Venue.swift             # Venue data model
│   │   └── VenueResponse.swift     # API response
│   ├── Enums/
│   │   ├── DeviceStatus.swift
│   │   ├── PositionStatus.swift
│   │   ├── TokenStatus.swift
│   │   └── TrackingStatus.swift
│   └── Extensions/
│       ├── Array.swift
│       ├── Device.swift            # Token management
│       ├── DeviceUtil.swift        # Device info helper
│       ├── MiPositionLocationManager.swift # CLLocationManager delegate
│       └── String.swift
├── sampleapp/                      # Demo application
│   ├── ViewController.swift        # Main demo UI
│   ├── AppDelegate.swift
│   ├── SceneDelegate.swift
│   └── Assets.xcassets/
├── LocationData.xcdatamodeld/      # CoreData model definition
├── Office.gpx                      # GPX simulation file
├── Podfile                         # CocoaPods dependencies
├── README.md                       # User-facing documentation
├── LICENSE                         # MIT License
└── images/                         # Documentation screenshots
    ├── info.png
    ├── location.png
    └── outside.png
```

---

## Quick Start Guide

### For SDK Users

1. **Install Dependencies**
   ```bash
   pod install
   ```

2. **Configure Info.plist**
   ```xml
   <key>MVFCredentials</key>
   <dict>
       <key>key</key>
       <string>YOUR_MVF_KEY</string>
       <key>secret</key>
       <string>YOUR_MVF_SECRET</string>
   </dict>

   <key>NSLocationAlwaysAndWhenInUseUsageDescription</key>
   <string>We need your location for contact monitoring</string>
   <key>NSLocationWhenInUseUsageDescription</key>
   <string>We need your location for contact monitoring</string>
   <key>UIBackgroundModes</key>
   <array>
       <string>location</string>
   </array>
   ```

3. **Initialize SDK**
   ```swift
   import MappedinCM

   let positionManager = MiPositionManager(
       baseUrl: "https://your-api.com",
       CMKey: "YOUR_ACTIVATION_CODE"
   )

   positionManager.delegate = self
   positionManager.setUserConsent(userConsent: true)
   positionManager.startMonitoring()
   ```

4. **Implement Delegate**
   ```swift
   extension YourViewController: PositionDelegate {
       func onLocationUpdate(location: CLLocation, positionStatus: PositionStatus) {
           // Handle location updates
       }

       func onTrackingUpdate(trackingStatus: TrackingStatus) {
           // Handle tracking state changes
       }

       func onVenueLoaded(venue: Venue?) {
           // Venue data ready
       }

       func onAuthorizationUpdate(authorizationStatus: CLAuthorizationStatus) {
           // Handle permission changes
       }
   }
   ```

### For SDK Developers

1. **Open Workspace**
   ```bash
   open contact_monitor.xcworkspace
   ```

2. **Select Target**
   - `Contact Monitoring SDK` for SDK development
   - `Sample App` for testing

3. **Run Sample App**
   - Edit scheme → Enable Location Simulation
   - Select `Office.gpx` for simulated movement
   - Update `ViewController.swift` with your API credentials

---

## API Integration

### Required Backend Endpoints

The SDK expects the following REST API endpoints:

#### 1. Device Activation
```
POST /device/{deviceId}/activate
Content-Type: application/json

Request:
{
    "code": "INVITE_CODE",
    "deviceType": "iPhone 13"
}

Response:
{
    "venue": "venue-slug-name"
}
```

#### 2. Token Retrieval
```
GET /device/{deviceId}/token

Response:
{
    "token": "eyJhbGciOiJIUzI1NiIs...",
    "expiresAt": "2024-12-31T23:59:59Z"
}
```

#### 3. Position Upload
```
POST /positions
Content-Type: application/json
Authorization: Bearer {token}

Request:
[
    {
        "device": "device-uuid",
        "acc": 12.5,
        "lonlat": [-80.5204, 43.4643],
        "time": 1640995200000,
        "venue": "venue-slug",
        "floor": 1,
        "userConsent": true
    }
]

Response: 200 OK (empty body)
```

---

## Privacy Considerations

This SDK handles sensitive location data for contact monitoring. Important privacy notes:

1. **User Consent**: SDK requires explicit `setUserConsent(true)` call
2. **Venue-Only Tracking**: Only tracks within specified venues, not everywhere
3. **Transparency**: App should clearly explain data usage to users
4. **Data Retention**: Locations deleted from device after successful upload
5. **GDPR Compliance**: Implement proper consent flows in your app
6. **User Rights**: Backend should support data export/deletion requests

⚠️ **Legal Disclaimer**: This documentation is technical only. Consult legal counsel for privacy law compliance (GDPR, CCPA, etc.) when deploying contact tracing solutions.

---

## Git History

```
9519e5e - Merge pull request #1 from bhouser/patch-2
16d3383 - Link to related repos
2f39087 - Add contact monitoring ios sdk
```

Minimal commit history suggests this is an early-stage project with limited development activity since initial release.

---

## Dependencies Analysis

### MappedinVenueFormat (1.0.4)
- **Purpose**: Download and parse venue data from Mappedin's platform
- **Risk**: Critical dependency; SDK won't work without it
- **Concern**: Version 1.0.4 from 2020, may be outdated
- **Action Needed**: Check for newer versions or migration path

### CocoaPods 1.9.3
- **Concern**: Older version (current is 1.14+)
- **Action Needed**: Update to latest CocoaPods

---

## Conclusion

The Contact Monitoring iOS SDK is a **well-architected foundation** for venue-based contact tracing with sophisticated geometry algorithms and a clean Swift implementation. The core functionality is complete and demonstrates solid software engineering.

However, it appears to be a **proof-of-concept or early-stage project** that would need significant hardening for production use:

- ✅ Strong technical foundation
- ✅ Clean architecture and code quality
- ⚠️ Missing production essentials (tests, error handling, logging)
- ⚠️ Privacy and security need enhancement
- ⚠️ Limited documentation and developer experience
- ⚠️ Minimal maintenance activity

**For AI Assistants**: This codebase is well-organized and readable. Key entry points are `MiPositionManager.swift` for SDK usage and `VenueManager.swift` for geometry logic. The delegate pattern is used extensively for async callbacks. CoreData is used for persistence but tokens should ideally be in Keychain.

**For Developers**: Start with the sample app to understand the flow, then review `MiPositionManager` and work outward to managers and models. The geometry code in `VenueManager` is mathematically complex but well-implemented.

---

## Contributing

When contributing to this SDK:

1. Maintain the existing architecture patterns
2. Add unit tests for new functionality
3. Update this CLAUDE.md file with significant changes
4. Follow Swift naming conventions and style
5. Consider privacy implications of changes
6. Document public APIs with inline comments
7. Test on physical devices (location simulation differs from real GPS)

---

## Support & Resources

- **Main Repository**: https://github.com/MappedIn/contact-monitoring-ios-sdk
- **Ingestion API**: https://github.com/MappedIn/contact-monitoring-ingest-api
- **Dashboard**: https://github.com/MappedIn/contact-monitoring-dashboard
- **License**: MIT (see LICENSE file)
- **Minimum iOS**: 13.0
- **Last Updated**: 2025-11-16

---

*This document was generated by Claude AI assistant to provide comprehensive technical context for both human developers and AI assistants working with this codebase.*
