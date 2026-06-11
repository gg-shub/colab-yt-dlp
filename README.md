# colab-yt-dlp

A Python utility for Google Colab to archive Last.fm libraries and download YouTube playlists. It uses yt-dlp and Cloudflare WARP to bypass IP throttling.

## Features
* Download top albums based on your Last.fm history.
* Queue and download single or multiple YouTube playlists.
* Automated Cloudflare WARP proxy rotation to prevent connection drops.
* Export directly to Google Drive or compress to a local .zip file.
* Resume interrupted download sessions.

## Prerequisites
* A Google Account (to run Google Colab).
* A `cookies.txt` file from YouTube. You can generate this using a browser extension like "Get cookies.txt LOCALLY".
* (Optional) A Last.fm API Key and username if you are using the Last.fm feature.

## Usage
1. Open the `.ipynb` notebook in Google Colab.
2. Upload your `cookies.txt` file to the main `/content/` directory.
3. Run the setup cells to install yt-dlp and WARP.
4. Run the main script. You will be prompted to choose an operation:
   * [1] Sync Last.fm library
   * [2] Sync YouTube playlist(s)
   * [3] Resume previous session
5. Follow the terminal prompts to select your storage method and download.
