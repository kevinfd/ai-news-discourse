---
id: "5dda71e311a89a06"
title: "Scrape Images, PDFs, and Videos with Python in 2 Lines"
url: "https://kdnuggets.com/scrape-images-pdfs-and-videos-with-python-in-2-lines"
link: "https://kdnuggets.com/scrape-images-pdfs-and-videos-with-python-in-2-lines"
source: "KDnuggets"
domain: "kdnuggets.com"
source_type: "newsletter"
collector: "rss"
date: "2026-12-07T17:00:00Z"
published_date: "2026-12-07"
collected_at: "2026-12-08T13:03:58Z"
authors: ["Abid Ali Awan"]
language: "en"
summary: "Learn how to automate web scraping with Python, Olostep's AI-powered LLM extractor, and custom schemas to extract media files without HTML selectors or Beautiful Soup."
tags: []
orgs: []
topics: ["search & media"]
content_source: "fulltext"
word_count: 929
paywalled: false
image: "https://www.kdnuggets.com/wp-content/uploads/awan_scrape_images_pdfs_videos_python_2_lines_2.png"
discussion_url: null
score: null
comments: null
community: null
---

# Scrape Images, PDFs, and Videos with Python in 2 Lines

KDnuggets · Abid Ali Awan · 2026-12-07

Scrape Images, PDFs, and Videos with Python in 2 Lines
Learn how to automate web scraping with Python, Olostep's AI-powered LLM extractor, and custom schemas to extract media files without HTML selectors or Beautiful Soup.
We are all used to scraping text and structured data from websites, but we often ignore images, videos, and PDFs. These are just as important and have their own use cases. The problem is that extracting them is not always easy. You have to find the right links, deal with different website structures, and sometimes handle issues when downloading the files.
But what if you just want to extract images, PDFs, or videos without building an entire scraping script using Beautiful Soup or writing custom code that you have to keep updating for different websites? This is where Olostep comes in. It lets you extract exactly what you need with just a few lines of Python. You can even be specific about what you want, like extracting only the featured image from a blog post, using its AI-powered large language model extractor.
In this tutorial, we'll keep things simple. You'll learn how to scrape images, PDFs, and videos using just two lines of Python and download those files to your computer. All you need to do is install the Olostep Python SDK and add your Olostep API key.
1. Install and Set Up Olostep
First, install the required Python libraries.
%pip install olostep requests
Next, create your free Olostep account with generous free credits. Go to the Olostep dashboard, generate an API key, and set it as an environment variable.
For this tutorial, we'll use TrueFileSize, which has sample images, PDFs, and videos.
import os
from getpass import getpass
from olostep import Olostep, LLMExtract
if not os.getenv("OLOSTEP_API_KEY"):
    os.environ["OLOSTEP_API_KEY"] = getpass("Olostep API key: ")
client = Olostep(api_key=os.environ["OLOSTEP_API_KEY"])
page_url = "https://truefilesize.com/"
You can replace the URL with any public website you want to scrape.
2. Scrape Images, PDFs, and Videos in 2 Lines
Now comes the fun part. We'll use one line to define what we want to extract and another to scrape the website.
schema = {"type": "object", "properties": {name: {"type": "array", "items": {"type": "string"}} for name in ("images", "pdfs", "videos")}, "required": ["images", "pdfs", "videos"]}
result = client.scrapes.create(url_to_scrape=page_url, formats=["json"], llm_extract=LLMExtract(schema=schema))
The first line tells Olostep to look for image, PDF, and video URLs. The second line scrapes the website and uses AI to extract those links.
We don't need to write HTML selectors or manually search through the page.
To see the results, simply run:
print(result.json_content)
Output:
{
    'images': [
        'https://cdn.truefilesize.com/jpg/thumbs/sample-1920x1080.jpg',
        'https://cdn.truefilesize.com/jpg/sample-1920x1080.jpg'
    ],
    'pdfs': [
        'https://cdn.truefilesize.com/pdf/sample-1mb.pdf'
    ],
    'videos': [
        'https://cdn.truefilesize.com/mp4/sample-10mb.mp4'
    ]
}
As you can see, Olostep successfully extracted two image links, one PDF link, and one video link from the website.
3. Download the Files
Now that we have extracted the links, let's download the files.
First, we'll organize the results into a Python dictionary and make sure all the links are complete.
import json
from urllib.parse import urljoin, urlparse
data = result.json_content
if isinstance(data, str):
    data = json.loads(data)
media = {
    kind: sorted({urljoin(page_url, url) for url in data.get(kind, [])})
    for kind in ("images", "pdfs", "videos")
}
for kind, urls in media.items():
    print(f"{kind}: {len(urls)} files")
Output:
images: 2 files
pdfs: 1 files
videos: 1 files
We found four media files in total. Now we'll use Requests to download them into a local folder.
from pathlib import Path
import requests
folder = Path("downloads")
folder.mkdir(exist_ok=True)
for kind, urls in media.items():
    for i, url in enumerate(urls, 1):
        suffix = Path(urlparse(url).path).suffix
        path = folder / f"{kind}_{i}{suffix}"
        if path.exists():
            continue
        response = requests.get(url, timeout=30)
        response.raise_for_status()
        path.write_bytes(response.content)
        print("Downloaded:", path)
All four files were successfully downloaded into the downloads folder, including two JPG images, one PDF, and one MP4 video.
You can now open and use these files locally. Some websites may block direct downloads or require authentication, so make sure you have permission to download the content.
Conclusion
I actually started this tutorial using Requests and Beautiful Soup to extract images, PDFs, and videos. But it quickly became confusing. There was a lot of trial and error, from finding the right HTML tags and selectors to dealing with websites blocking requests and checking whether I was extracting the right files. And the worst part is that what works on one website might not work on another.
That's when I started looking into Olostep. Instead of handling all these issues myself, I could let Olostep take care of fetching the pages and extracting the content. What I liked most was that I could be very specific about what I wanted. For example, I could ask it to return only the featured image of a blog post or just the tutorial video from a page. Its AI-powered extractor can analyze the page content and find the relevant links without me having to build a custom extractor for every type of image, video, or PDF.
You can take this even further by using Olostep's built-in PDF-to-Markdown feature to extract content from PDFs in a clean, readable format.
I think this is a much easier approach, especially if you just want to get the content you need without spending hours writing, testing, and maintaining scraping scripts.
 
Abid Ali Awan (@1abidaliawan) is a certified data scientist professional who loves building machine learning models. Currently, he is focusing on content creation and writing technical blogs on machine learning and data science technologies. Abid holds a Master's degree in technology management and a bachelor's degree in telecommunication engineering. His vision is to build an AI product using a graph neural network for students struggling with mental illness.
