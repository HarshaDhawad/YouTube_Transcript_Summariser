# YouTube Transcript Summariser

A Python-based tool that extracts transcripts from YouTube videos and generates concise summaries using NLP/Transformer models.  
This project helps users quickly understand long video content without watching the entire video.

## Features

- Extracts transcript from YouTube videos using the YouTube Transcript API
- Generates concise summaries from video transcripts
- Uses Hugging Face Transformer models for NLP-based summarization
- Works well with educational videos, podcasts, interviews, and lectures
- Can be run easily in Google Colab or a local environment

## Tech Stack

- Python
- Google Colab
- YouTube Transcript API
- Hugging Face Transformers
- NLP

## Project Workflow

1. User provides a YouTube video link or video ID
2. Transcript is fetched using the YouTube Transcript API
3. Transcript text is cleaned and processed
4. Transformer-based summarization model generates a short summary
5. Final summarized output is displayed to the user

## Installation

Clone the repository:

```bash
git clone https://github.com/callmecomder/YouTube_Transcript_Summariser.git
cd YouTube_Transcript_Summariser
