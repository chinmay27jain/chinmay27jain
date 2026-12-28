# Hi, I’m CJ

I study Electronics and Communication Engineering at Manipal University Jaipur. I’m looking for an **embedded systems or firmware internship from May to July 2027**.

## ESP32 Desk Buddy

I built a desk companion so I could time study sessions and control music without leaving my code editor. Two taps make it smile. A two-second hold turns the OLED face into a stopwatch. I can also ask it to pause Spotify or answer a question out loud.

- **ESP32 · C++** — The firmware recognizes gestures, draws the OLED face over I²C and handles microphone and speaker audio over I²S.
- **Mac · Python** — The app transcribes speech with whisper.cpp, sends questions to a local model through Ollama and controls Spotify.

### Streaming spoken replies

Five seconds of 16-bit mono audio at 16 kHz takes 160,000 bytes. To keep memory use predictable, I made the ESP32 request up to **4,096 bytes** at a time over USB serial. It sends `MORE` so the Mac can queue the next block during playback.

One of the 16 offline Python tests sends 4,098 bytes to a simulated board. It checks that the final two bytes travel in their own block.
