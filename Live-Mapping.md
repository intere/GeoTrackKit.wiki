### Prerequisites
- See the [Getting Started](./Getting-Started) guide for the prerequisites
- It's assumed you've already installed `GeoTrackKit`
- It's assumed you've already updated your `Info.plist` to allow access to Location Services

# Live Mapping with GeoTrackKit
- For Reference, see [LiveTrackingViewController.swift](https://github.com/intere/GeoTrackKit/blob/develop/GeoTrackKitExample/GeoTrackKitExample/Views/LiveTracking/LiveTrackingViewController.swift)

## Overview
1. Import `GeoTrackKit`
2. Add a map to your view controller: `@IBOutlet weak var liveMapView: GeoTrackMap!`
3. Register with NotificationCenter for the `Notification.Name.GeoTrackKit.didUpdateLocations` notification
4. When you catch that event update the map

### Code Examples:

Importing GeoTrackKit:
```swift
import GeoTrackKit
```

Registering with Notification Center:
```swift
NotificationCenter.default.addObserver(self, 
            selector: #selector(locationDidUpdate(_:)), 
            name: Notification.Name.GeoTrackKit.didUpdateLocations, 
            object: nil)
```

```swift
@objc
func locationDidUpdate() {
    guard let track = GeoTrackManager.shared.track else {
        return
    }
    liveMapView.model = UIGeoTrack(with: track)
}
```

### Reference Screenshot
![live_tracking](https://user-images.githubusercontent.com/2284832/50739439-a5295d80-119d-11e9-809a-bda20e0821fd.gif)


