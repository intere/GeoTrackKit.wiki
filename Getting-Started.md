### Installing GeoTrackKit
The recommended method of installing is via cocoapods:

Add the following line to your podfile:
```ruby
pod 'GeoTrackKit'
```

### Example Podfile:
```ruby
platform :ios, '11.0'

target 'ExampleApp' do
  use_frameworks!

  # Pods for ExampleApp
  pod 'GeoTrackKit', :subspecs => ['HealthKit']

  target 'ExampleAppTests' do
    inherit! :search_paths
  end

end
```