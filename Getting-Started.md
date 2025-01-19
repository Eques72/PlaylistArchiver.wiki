# Contents
1. [Getting Program](https://github.com/Eques72/PlaylistArchiver/wiki/Getting-Started#getting-program)
2. [Obtaining API Keys](https://github.com/Eques72/PlaylistArchiver/wiki/Getting-Started#obtaining-api-keys)
3. [Dependencies](https://github.com/Eques72/PlaylistArchiver/wiki/Getting-Started#dependencies)
4. [Configuration](https://github.com/Eques72/PlaylistArchiver/wiki/Getting-Started#configuration)

# Getting the Program
Clone repository  
[Clone over HTTPS](https://github.com/Eques72/PlaylistArchiver.git)   
or download zip file with code  
[ZIP File](https://github.com/Eques72/PlaylistArchiver/archive/refs/heads/main.zip)

# Obtaining API Keys
Before using this application, one must obtain some developer API keys.  
- Developer Key to YouTube API
- Spotify Client ID (`optional, only if exporting to Spotify is desired`)
- Spotify Client Secret ID (`optional, only if exporting to Spotify is desired`)
- Spotify Redirect URL (`optional, only if exporting to Spotify is desired`)

### Developer keys can be obtained here:  
[YouTube for Developers](https://developers.google.com/youtube)  
[Spotify for Developers](https://developer.spotify.com/)

# Dependencies
- [Google API Client](https://pypi.org/project/google-api-python-client/) version 2.159.0,
- [Spotipy](https://pypi.org/project/spotipy/) version 2.25.0,
- [python-dotenv](https://pypi.org/project/python-dotenv/) version 1.0.0,
### Installing dependencies
```bash
pip install -r requirements.txt
```

# Configuration
Your .env file should be located in the same place as [.env_template](https://github.com/Eques72/PlaylistArchiver/blob/main/.env_template).  
How .env file should look like:
```
KEY="Your Developer Key to YouTube API"
SPOTIFY_CLIENT_ID = 'Your Spotify Client ID'
SPOTIFY_CLIENT_SECRET = 'Your Spotify Client Secret ID'
SPOTIFY_REDIRECT_URI = 'Your Spotify Redirect URL'
```
