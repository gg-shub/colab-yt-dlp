# colab-yt-dlp

A Python utility for Google Colab to download your Last.fm albums and Youtube playlists. It uses yt-dlp and Cloudflare WARP to bypass IP throttling.

## Features
* Download albums based on your Last.fm history.
* Download single or multiple YouTube playlists.
* Automated Cloudflare WARP proxy rotation to prevent connection drops.
* Export directly to Google Drive or download .zip file.
* Resume interrupted download sessions if your runtime gets disconnected.

## Prerequisites
* A Google Account (to run Google Colab).
* (Optional) A Last.fm API Key and username if you are using the Last.fm feature.
* (Optional) A `cookies.txt` file from YouTube. You can generate this using a browser extension like "Get cookies.txt LOCALLY".

## Usage
1. Open the `.ipynb` notebook in Google Colab.
2. (Optional) Upload your Youtube cookies, Click the **folder icon** on the left sidebar of Colab, then drag and drop or upload your `cookies.txt` file directly into the menu.
3. Run the setup cells to install yt-dlp and WARP.
4. Run the 'Start Download' cell.
