# ⏱️ Course Time Calculator

Welcome to the **Course Time Calculator**, the ultimate companion for students and professionals looking to track, predict, and accurately schedule their learning journeys through YouTube educational playlists.

Built on Next.js and styled with a beautiful Material You inspired aesthetic, this calculator does far more than simple math—it is a complete productivity dashboard.

## ✨ Features

- **Mega Course Combiner**: Working through a bootcamp mapped across 4 different playlists? Paste them all! The app combines up to dozens of playlists into an aggregated master plan.
- **Custom Working Days**: Predict exactly when you'll finish by telling the app what days of the week you study (e.g. only Mon/Wed/Fri).
- **Speed Profile Breakdown**: See real-time calculations scaling across speeds of `1.25x`, `1.5x`, `1.75x`, and `2.0x`.
- **Pomodoro Buffer Calculation**: Automatically inject break/notetaking buffers (e.g. 10m buffer per hour watched) to predict realistic finish times.
- **Progress Tracking Analytics**: Creates dynamic checklists that save seamlessly to your browser's local sandbox memory (`localStorage`), giving you a visual Global Analytics dashboard!
- **Calendar Integrations**: Dynamically downloads a fully formed `.ics` tracking event mapped exactly to your start/finish dates!

---

## 🚀 Getting Started Locally

### 1. Installation
Clone this repository and install the Node.js packages:
```bash
git clone https://github.com/YourUsername/course-time-calculator.git
cd course-time-calculator
npm install
```

### 2. Configure Google Data API
Because this tool operates completely on a Next.js server-side framework, you need a Google API key. *Your users will never see this key or be asked to provide one.*
1. Go to the [Google Cloud Console](https://console.cloud.google.com/apis/library/youtube.googleapis.com).
2. Create a project and enable **YouTube Data API v3**.
3. Generate an API Key under Credentials.
4. In the root of your project directory, create a `.env.local` file.
5. Paste your key inside as follows:
```env
YOUTUBE_API_KEY="YOUR_API_KEY_HERE"
```

### 3. Launch Development Server
```bash
npm run dev
```
Navigate to `http://localhost:3000` to dive right into your dashboard!

---

## 🌐 Deployment (e.g., Vercel)
This tool is built optimally to host beautifully on any standard Next.js-compatible CDN like Vercel. 
1. Link your GitHub repository onto Vercel.
2. In the Project Settings > **Environment Variables** tab, add your `YOUTUBE_API_KEY`.
3. Hit Deploy! It executes smoothly with zero configuration necessary.

*Note on Quotas: A standard free Google API key grants 10,000 requests per day, giving you easily enough free power for thousands of complex math derivations daily!*
