# Product Development

# Relational Database Diagram

```mermaid
erDiagram

song ||--o| lyrics : has

song{
 String url
 String name
 String artist
 Vector embedding
}


lyrics{
 Text lyrics
 String url
}

song_not_found{
 String name
 String artist
 String error
 String url
}


```