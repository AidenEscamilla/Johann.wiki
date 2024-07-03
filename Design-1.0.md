## Design process
- Current stage of development: 12 & 13. Tests & Documentation
####  1. Conceptualization

Define the project's objectives, focusing on creating a music recommendation system based on sentiment analysis of song lyrics. Identify the need for a web crawler, sentiment analysis algorithm, and integration with Spotify, Genius.com, and ChatGpt.

#### 2. User Flow

Map out the user flow, starting from connecting their Spotify account to receiving personalized recommendations. Ensure a seamless and user-friendly experience throughout the process.

#### 3. Data Flow

Design the data flow architecture to efficiently gather data from both Spotify and Genius.com. Develop a systematic process to handle exceptions, ensuring robust data collection.

#### 4. Web Crawler Implementation

Problem - Spotify API does not give access to the lyrics needed for sentiment analysis.\
Solution - Write a web crawler to search for song lyrics based on a given song title and artist. Implement exception handling to retry if a song isn't found. If the song remains inaccessible, log the song and artist details to a file for manual analysis later.

#### 5. Spotify API Integration

Develop code to pull data from a user's Spotify playlists, albums they follow, and saved songs. Save the songs to the database. Pass the saved songs into the web crawler, initiating the process of lyrics extraction from Genius.com.

#### 6. Lyrics Extraction and Storage

Implement the functionality to parse and save the lyrics returned from Genius.com. Ensure proper storage and organization of the lyric data for efficient lyrical analysis.

#### 7. Sentiment Analysis

Send the lyrics to ChatGpt asking for a 1 paragraph summary of the songs sentiment and store the summary in the database. Send the summary back to ChatGpt to gather embeddings and store the embeddings as a vector in the database.  

#### 8. Mapping

Transform the users song embeddings into a 2d map to visualize the clusters. Use clustering algorithms to create clusters of the songs. E.x: Hierarchical Density-Based Spatial Clustering of Applications with Noise (HDB Scan), K-Means, ect. Give each song a cluster label and store that in the database.

#### 9. Playlist generation

Based on the cluster label for each song, generate a playlist for the user and put the playlist in their Spotify Library.

#### 10. Recommendation Engine

Based on the similarity values obtained through sentiment analysis, develop a recommendation engine that suggests songs with close similarity values. Create a user-friendly output, presenting recommendations based on emotional tones found in the lyrics.

#### 11. Exception Handling and Analysis

Implement comprehensive exception handling throughout the process to ensure the robustness of the system. Log any failed attempts in retrieving lyrics for later manual analysis, allowing continuous improvement of the web crawling process.

#### 12. Testing and Refinement

Conduct thorough testing at each stage of the design process. Create unit tests for all major functions and processes.

#### 13. Documentation

Document the entire design process, including code comments, to facilitate understanding and future development. Provide clear instructions for setting up and running the system

# Relational Database Diagram

```mermaid
erDiagram

   songs {
        string url PK
        string name
        string artist
        string spot_id
        int cluster
    }

   lyrics {
        text lyrics
        string url PK
    }

    spotify_user {
        string user_id PK
        string display_name
    }

    user_songs {
        string user_id PK
        string url PK
    }

    oath_flow {
        string user_id PK
        string access_token
        string token_type
        int expires_in
        string scope
        bigint expires_at
        string refresh_token
    }

    open_ai_data {
        string url PK
        vector embedding
        text summary
        vector summary_embedding
    }


    cluster_info {
        string user_id
        int cluster
        string title
        string description
    }
    cluster_info {
        string user_id PK
        int cluster PK
    }

    not_found {
        string name
        string artist
        string error
        string url PK
        string spot_id
    }

    spotify_song_info {
        string spot_id PK
    }

    oath_flow ||--o{ spotify_user : "user_id references"
    lyrics ||--o{ songs : "url references"
    open_ai_data ||--o{ songs : "url references"
    user_songs ||--o{ songs : "url references"
    user_songs ||--o{ spotify_user : "user_id references"



```