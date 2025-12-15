C-Unplugged Music Player
By Srinivas koushik Junnuru(Roll No: 2025113024)


Compilation:
To compile the program, use:
gcc -o c_unplugged main.c song.c Albums.c playlist.c

Usage:
Run the program:
./c_unplugged


NOTE:  PLEASE SCROLL UP IN THE WINDOWS TERMINAL TO SEE THE IMPLEMENTAION OF THE COMMAND YOU ENETRED.



Example Workflow

Start the program (songs and albums are loaded automatically)
List all songs (option 1)
Create a new album if you want to create one(option 3)
Add songs to the album by ID (option 5)
View album details (option 4)
Add album to playlist (option 7)
Play next song (option 11)
Navigate through playlist using next/previous options


Features:

->Song Management
->Load songs from a library file
->List all available songs with artist and duration information
->Search songs by ID

Album Management:

->Create new albums
->Add songs to albums
->Remove songs from albums
->View album details
->Save and load albums from files
->List all albums

Playlist Management:

->Add individual songs to playlist
->Add entire albums to playlist
->Remove songs from playlist
->View current playlist
->Circular doubly-linked list implementation for seamless navigation

Playback Controls:

->Play next song
->Play previous song
->Restart playlist from beginning
->Current song tracking

Additional Features:

->Command history logging
->View command history
->Persistent storage for albums and playlists

File Structure
├── main.c          - Main program with menu interface
├── song.h          - Song structure definition
├── song.c          - Song loading functions
├── Albums.h        - Album structure and function declarations
├── Albums.c        - Album management implementation
├── playlist.h      - Playlist structure and function declarations
├── playlist.c      - Playlist management implementation
├── songs.txt       - Song library file
└── README.md       - This file


Menu Options:

List all songs - Display all songs in the library
List all albums - Display all created albums
Create new album - Create a new album with a custom name
View album details - View songs in a specific album
Add song to album - Add a song from the library to an album
Delete song from album - Remove a song from an album
Add album to playlist - Add all songs from an album to the playlist
Add song to playlist - Add a single song to the playlist
Remove song from playlist - Remove a song from the playlist
Show current playlist - Display all songs in the current playlist
Play next song - Skip to the next song
Play previous song - Go back to the previous song
Restart playlist - Start playlist from the beginning
View command history - View all previously executed commands
Exit - Close the application

Song Library Format
The songs.txt file should follow this format:
id|song_name|artist_name|duration_in_seconds
Example:
1|Chusachusa|Padmalatha|200
2|Ramuloo Ramulaa|Anurag Kulkarni, Mangli|238
File Storage

songs.txt - Song library
albums_list.txt - List of all album names
[album_name].album - Individual album files
command_history.log - Command execution history

Technical Details

Maximum songs in library: 100
Maximum albums: 50
Maximum songs per album: 100
Playlist uses circular doubly-linked list for continuous playback
All data is persisted to files for session recovery



Notes

Album names must be unique
Songs are identified by their ID number
Playlist automatically loops (circular structure)
All changes to albums are saved immediately to disk
Command history is maintained across sessions




