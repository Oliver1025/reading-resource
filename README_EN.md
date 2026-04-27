# Mandarin Reading Resource Library for Primary and Secondary Schools

A web application for displaying and playing audio readings of Chinese language texts for primary and secondary schools.

## Project Introduction

This project is a web-based audio playback platform specifically designed to showcase reading audio resources for Chinese language texts in primary and secondary schools. It provides browsing functions for audio resources classified by grade and semester, as well as search and pagination features, allowing users to easily find and play the required text reading audio.

The audio resources come from [CNR's Mandarin Reading Resource Library for Primary and Secondary Schools](https://edu.cnr.cn/eduzt/ywkwsfsd/), and are copyrighted by China National Radio.

## Features

- 🎵 Audio Playback: Supports online playback of text reading audio
- 📚 Category Browsing: Audio resources classified by grade and semester
- 🔍 Search Function: Supports searching for audio resources by text title
- 📄 Pagination Display: Displays 15 resources per page to avoid page lag
- 🎛️ Playback Mutual Exclusion: Only one audio can be played at a time, automatically stopping others
- 🎨 Responsive Design: Adapts to different screen sizes, supports mobile browsing
- ⚡ Performance Optimization: Uses pagination loading technology to improve page performance
- ⌨️ Keyboard Support: Supports spacebar to control play/pause
- 📁 Local Loading: Supports loading data directly from the local file system
- 📊 Playback Status Tracking: Automatically saves playback progress and completion status
- 🔄 Auto Save Playback Progress: Automatically saves playback progress every 5 seconds
- 💾 Local Storage of Playback Status: Uses localStorage to save playback status, including playback time, total duration, play count and completion status
- 🎯 Focus Playback Control: Supports keyboard shortcuts to control the currently focused player
- 🌐 Multiple Loading Methods: Supports server loading, XMLHttpRequest loading, and FileReader local file reading
- 🖱️ Multiple Interaction Methods: Supports multiple interaction methods including player container clicks and button focus

## Tech Stack

- HTML5
- CSS3
- JavaScript (ES6+)
- Web Audio API
- LocalStorage

## Project Structure

```
├── index.html         # Main page
├── list.json          # Audio resource data file
├── server.py          # Local development server script
├── README.md          # Project documentation (Chinese)
├── README_EN.md       # Project documentation (English)
├── DISCLAIMER.md      # Disclaimer
├── LICENSE            # License file
├── .gitignore         # Git ignore file configuration
└── opus/              # Audio files directory
    ├── 1-1-1.opus
    ├── 1-1-2.opus
    └── ...
```

## Usage

### Online Access

1. Visit the project's GitHub Pages address:
   ```
   https://oliver1025.github.io/reading-resource/
   ```

### Local Running

There are two ways to run the project locally:

#### Method 1: Direct access to Github hosted webpage (Recommended)
1. Visit the project's GitHub hosted page:
   ```
   https://oliver1025.github.io/reading-resource/
   ```

#### Method 2: Using a local server (Recommended)

1. Clone the project to your local machine:
   ```bash
   git clone https://github.com/Oliver1025/reading-resource.git
   cd reading-resource
   ```

2. Start the local server:
   ```bash
   python server.py
   ```

3. Access in your browser:
   ```
   http://localhost:8000
   ```

#### Method 3: Directly opening the HTML file

1. Clone the project to your local machine:
   ```bash
   git clone https://github.com/Oliver1025/reading-resource.git
   cd reading-resource
   ```

2. Open the [index.html](index.html) file directly in your browser

3. Click the "Choose File" button on the page, select the [list.json](list.json) file and click "Load Data"

> Note: When using Method 3, due to browser security restrictions, audio files may not load correctly. If you encounter problems, please use Method 1 or 2.

## Data Format

Audio resource data is stored in the `list.json` file in the following format:

```json
[
  {
    "src": "opus/1-1-1.opus",
    "年级": "1",
    "学期": "1",
    "课文序号": "第1课",
    "课文标题": "秋天天气凉了树叶黄了"
  },
  ...
]
```

## Custom Configuration

### Modifying Items Per Page

Find the following code in the [index.html](index.html) file and modify the value:

```javascript
const itemsPerPage = 15; // Modify this value to change the number of resources displayed per page
```

### Modifying Player Style

You can customize the player style by modifying the following CSS classes:

- `.custom-audio-player` - Player container
- `.play-btn` - Play/Pause button
- `.progress-container` - Progress bar container
- `.progress-bar` - Progress bar
- `.time-display` - Time display

## Playback Status Tracking Feature

This project features intelligent playback status tracking that automatically saves user playback progress:

### Feature Description

1. **Playback Progress Saving**: Automatically saves current playback position every 5 seconds
2. **Playback Completion Recording**: Records completed audio playback and play count
3. **Status Restoration**: Automatically restores last playback position when reopening the page
4. **Local Storage**: Uses browser localStorage to store playback status without uploading to server

### Display Information

Playback status information is displayed below each audio item:
- Unplayed audio: No information displayed
- Played but incomplete: Displays last playback time and completion percentage
- Completed playback: Displays play count and last playback time

### Storage Mechanism

Playback status information is stored in the browser's localStorage, with each audio file's status saved as an independent key-value pair without interference.

## Keyboard Shortcuts

- `Spacebar` - Play/Pause currently selected audio
- `Esc key` - Stop currently playing audio

## Browser Compatibility

- Chrome 50+
- Firefox 45+
- Safari 10+
- Edge 13+
- Internet Explorer 11+

## License

This project is licensed under the MIT License. See the [LICENSE](LICENSE) file for details.

## Disclaimer

This project is for learning and research purposes only. The audio resources come from [CNR's Mandarin Reading Resource Library for Primary and Secondary Schools](https://edu.cnr.cn/eduzt/ywkwsfsd/), and are copyrighted by China National Radio. For detailed disclaimer, please see [DISCLAIMER.md](DISCLAIMER.md).

## Contributing

Issues and Pull Requests are welcome to help improve the project.

1. Fork the project
2. Create a feature branch (`git checkout -b feature/NewFeature`)
3. Commit changes (`git commit -am 'Add new feature'`)
4. Push to the branch (`git push origin feature/NewFeature`)
5. Create a Pull Request

## Author

Oliver1025

## Acknowledgements

- [CNR's Mandarin Reading Resource Library for Primary and Secondary Schools](https://edu.cnr.cn/eduzt/ywkwsfsd/) for providing quality Chinese text reading audio resources
- [ZedeX/mandarin-reading-resource](https://github.com/ZedeX/mandarin-reading-resource) for data organization and web player reference
- All teachers and volunteers who provided text reading audio
