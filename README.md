# 🎬 Media Scraper Pro

[![Live Demo](https://img.shields.io/badge/demo-live-brightgreen)](https://yourusername.github.io/media-scraper-pro/)
[![License](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
[![TMDB API](https://img.shields.io/badge/TMDB-API%20v3-orange)](https://www.themoviedb.org/documentation/api)
[![GitHub Pages](https://img.shields.io/badge/hosted-GitHub%20Pages-purple)](https://pages.github.com/)

A modern, responsive web application for searching and downloading movie and TV series information. Built with vanilla JavaScript, Alpine.js, and Tailwind CSS - no backend required!

![Media Scraper Pro Screenshot](screenshot.png)

## ✨ Features

### 🎯 Core Functionality
- **Dual Mode Operation**: Switch seamlessly between Movies and TV Series
- **Smart Search**: Search by title with optional year filtering
- **Batch Processing**: Load multiple titles from text files
- **Bulk Downloads**: Download single or multiple items as organized ZIP files
- **Rich Metadata**: Comprehensive information including cast, crew, ratings, and more

### 🎨 User Experience
- **Modern Dark UI**: Professional dark theme with color-coded sections
- **Responsive Design**: Works perfectly on desktop, tablet, and mobile
- **Real-time Status**: Live status updates and progress indicators
- **Smart Caching**: Cached results for improved performance
- **Instant Preview**: Detailed modal views with posters and complete information

### 📦 Download Contents

#### Movies Include:
- `movie_info.txt` - Formatted movie information
- `poster.jpg` - Movie poster (when available)
- `backdrop.jpg` - Backdrop image (when available)

#### TV Series Include:
- `series_info.txt` - Complete series information
- `episodes_list.txt` - All episodes organized by season
- `poster.jpg` - Series poster (when available)
- `backdrop.jpg` - Backdrop image (when available)

## 🚀 Quick Start

### Option 1: Use Hosted Version
Visit the live demo: [https://yourusername.github.io/media-scraper-pro/](https://yourusername.github.io/media-scraper-pro/)

### Option 2: Self-Host

1. **Fork this repository**
2. **Enable GitHub Pages**:
   - Go to Settings → Pages
   - Source: Deploy from branch
   - Branch: main / root
3. **Access your app** at `https://[your-username].github.io/media-scraper-pro/`

### Option 3: Run Locally

```bash
# Clone the repository
git clone https://github.com/yourusername/media-scraper-pro.git

# Navigate to directory
cd media-scraper-pro

# Open in browser
open index.html
# or use a local server
python -m http.server 8000
# then visit http://localhost:8000
