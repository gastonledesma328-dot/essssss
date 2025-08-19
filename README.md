# TOLE TV - Android TV Streaming App

TOLE TV is a modern Android TV streaming application that supports M3U8 live streams and web-based video content. The app features a sleek dark theme interface with sidebar navigation, matching the reference design provided.

## Features

### 🎯 Core Features
- **M3U8 Stream Support** - Play HLS live streams using ExoPlayer
- **Web Stream Support** - Handle web-based video content via WebView
- **TV-Optimized UI** - Designed specifically for Android TV with D-pad navigation
- **Dark Theme** - Modern dark interface matching the reference design
- **Content Sections** - Organized into FAVORITOS, PELÍCULAS, and RADIOS

### 📱 User Interface
- **Sidebar Navigation** - Left sidebar with icon-based navigation
- **Status Bar** - Top bar showing events, account info, and current time
- **Grid Layouts** - Responsive grids for channels, movies, and radio stations
- **Focus Management** - Visual feedback for TV remote navigation
- **Custom Player** - Fullscreen video player with TV-friendly controls

### 🎮 Navigation
- **TV Remote Support** - Full D-pad and remote control support
- **Focus Indicators** - Clear visual feedback for focused elements
- **Section Switching** - Easy navigation between content sections
- **Back Navigation** - Proper back button handling

## Project Structure

```
app/
├── src/main/
│   ├── java/com/toletv/app/
│   │   ├── data/
│   │   │   ├── model/          # Data models (Channel, Movie, RadioStation)
│   │   │   └── repository/     # Content repository with sample data
│   │   └── ui/
│   │       ├── adapters/       # RecyclerView adapters
│   │       ├── main/          # Main activity
│   │       └── player/        # Video and web players
│   ├── res/
│   │   ├── drawable/          # Icons, backgrounds, selectors
│   │   ├── layout/           # XML layouts
│   │   ├── values/           # Colors, strings, themes
│   │   └── mipmap/           # App icons
│   └── AndroidManifest.xml
├── build.gradle
└── proguard-rules.pro
```

## Key Components

### Data Models
- **Channel** - TV channel with name, logo, and stream URL
- **Movie** - Movie with title, thumbnail, duration, and stream URL
- **RadioStation** - Radio station with name, logo, and stream URL

### Activities
- **MainActivity** - Main interface with sidebar navigation and content sections
- **VideoPlayerActivity** - ExoPlayer-based video player for M3U8 streams
- **WebPlayerActivity** - WebView-based player for web streams

### Adapters
- **ChannelAdapter** - RecyclerView adapter for TV channels
- **MovieAdapter** - RecyclerView adapter for movies with duration overlay
- **RadioAdapter** - RecyclerView adapter for radio stations

## Setup Instructions

### Prerequisites
- Android Studio Arctic Fox or later
- Android SDK API 21+ (Android 5.0)
- Android TV device or emulator for testing

### Installation
1. Clone or download the project
2. Open in Android Studio
3. Sync Gradle files
4. Build and run on Android TV device/emulator

### Configuration
1. **Update Stream URLs** - Replace sample URLs in `ContentRepository.kt` with real streaming links
2. **Add Content** - Update the sample data with actual channels, movies, and radio stations
3. **Customize Branding** - Replace app icons and update colors/strings as needed

## Usage

### Adding Content
Edit `app/src/main/java/com/toletv/app/data/repository/ContentRepository.kt`:

```kotlin
// Add your channels
Channel(
    id = "your_channel_id",
    name = "Your Channel",
    logoUrl = "https://your-logo-url.com/logo.png",
    streamUrl = "https://your-stream.com/playlist.m3u8",
    streamType = StreamType.M3U8
)

// Add your movies
Movie(
    id = "your_movie_id",
    title = "Your Movie",
    thumbnailUrl = "https://your-thumbnail.com/thumb.jpg",
    streamUrl = "https://your-movie-stream.com/movie.m3u8",
    duration = 7200, // Duration in seconds
    streamType = StreamType.M3U8
)
```

### Stream Types
- **StreamType.M3U8** - For HLS live streams (uses ExoPlayer)
- **StreamType.WEB** - For web-based streams (uses WebView)
- **StreamType.DIRECT_URL** - For direct video URLs (uses ExoPlayer)

### Navigation
- Use D-pad or arrow keys to navigate
- Enter/OK button to select content
- Back button to return to previous screen
- Menu button for additional options (if implemented)

## Dependencies

### Core Dependencies
- **ExoPlayer 2.19.1** - Video streaming and playback
- **Glide 4.16.0** - Image loading and caching
- **Material Components** - UI components and theming
- **AndroidX Libraries** - Modern Android development

### TV-Specific Dependencies
- **Leanback 1.0.0** - Android TV UI components
- **TV Provider 1.0.0** - TV-specific functionality

## Customization

### Colors
Edit `app/src/main/res/values/colors.xml` to customize the color scheme:
```xml
<color name="tole_tv_primary">#3b82f6</color>
<color name="background_main">#161b22</color>
<color name="text_primary">#ffffff</color>
```

### Strings
Update `app/src/main/res/values/strings.xml` for localization:
```xml
<string name="app_name">Your TV App</string>
<string name="section_favoritos">FAVORITES</string>
```

### Themes
Modify `app/src/main/res/values/themes.xml` for styling:
```xml
<style name="Theme.YourApp" parent="Theme.MaterialComponents.DayNight.DarkActionBar">
    <item name="colorPrimary">@color/your_primary_color</item>
</style>
```

## Building for Release

1. **Update Version** - Increment version in `app/build.gradle`
2. **Generate Keystore** - Create signing key for release builds
3. **Configure Signing** - Add signing config to build.gradle
4. **Build APK** - Run `./gradlew assembleRelease`
5. **Test** - Install and test on actual Android TV device

## Troubleshooting

### Common Issues
- **Stream not playing** - Check URL format and network connectivity
- **Focus issues** - Ensure focusable="true" on interactive elements
- **Layout problems** - Test on different TV screen sizes
- **Performance** - Optimize image loading and memory usage

### Debug Tips
- Use Android TV emulator for development
- Enable USB debugging on Android TV device
- Check logcat for streaming errors
- Test with various stream formats

## Contributing

1. Fork the repository
2. Create feature branch
3. Make changes and test thoroughly
4. Submit pull request with description

## License

This project is provided as-is for educational and development purposes. Please ensure you have proper licensing for any streaming content used with this application.

## Support

For issues and questions:
1. Check the troubleshooting section
2. Review Android TV development documentation
3. Test on actual Android TV hardware
4. Verify stream URLs and formats

---

**TOLE TV** - Your gateway to streaming entertainment on Android TV! 📺✨
