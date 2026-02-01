# myai-memory-server1
Video server
from fastapi import FastAPI, Query
import requests
import os

app = FastAPI()

YOUTUBE_API_KEY = os.getenv("AIzaSyDAyoNnRdGKoWVyTuGaK0S6Ks6V01Zhj6Y")

@app.get("/videos/search")
def search_videos(q: str = Query(..., min_length=3)):
    url = "https://www.googleapis.com/youtube/v3/search"
    
    params = {
        "part": "snippet",
        "q": q,
        "type": "video",
        "maxResults": 7,
        "key": YOUTUBE_API_KEY,
        "safeSearch": "strict",
        "videoDuration": "short"
    }

    r = requests.get(url, params=params, timeout=8)
    data = r.json()

    results = []

    for item in data.get("items", []):
        video_id = item["id"]["videoId"]
        snippet = item["snippet"]

        results.append({
            "title": snippet["title"],
            "thumb": snippet["thumbnails"]["high"]["url"],
            "url": f"https://www.youtube.com/watch?v={video_id}"
        })

    return results
    
