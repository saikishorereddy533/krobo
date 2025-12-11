# krobo
This is an exciting project! You are building a VLM (Vision-Language-Action Model) Robot.

To achieve this, we will use:

Vision: OpenCV to capture images.

Hearing: SpeechRecognition library to convert your voice to text.

Brain (LLM): Google Gemini 1.5 Flash (it is fast and supports images).

Voice: gTTS (Google Text-to-Speech) to speak back.

Movement: gpiozero to control the motors via the Pi.

Prerequisites

You must have a Google Cloud API Key for Gemini.

Go to Google AI Studio.

Create an API Key.

Save it for later.

Step 1: Hardware Connections

Assuming you are using a standard L298N Motor Driver or similar.

Wiring:

Left Motor: Connected to Output A on driver.

Right Motor: Connected to Output B on driver.

Driver Inputs:

Input 1 -> GPIO 17

Input 2 -> GPIO 27

Input 3 -> GPIO 22

Input 4 -> GPIO 23

Power: Driver connected to battery (Pi powered separately or via buck converter).

USB Devices: Camera, Mic, and Speaker plugged into USB/Aux ports.

Step 2: System Setup

Open the Terminal on your Raspberry Pi and run these commands to install system drivers:

sudo apt-get update
sudo apt-get install python3-pip portaudio19-dev libespeak1 ffmpeg libcamera-dev -y

Now, install the required Python libraries:

code
Bash
download
content_copy
expand_less
pip install google-generativeai opencv-python speechrecognition pyaudio gTTS pydub gpiozero
Step 3: The Python Code

Create a file named robot.py (nano robot.py) and paste the code below.

Important: Replace 'YOUR_API_KEY_HERE' with your actual Gemini API key.

code
Python
download
content_copy
expand_less
import os
import cv2
import speech_recognition as sr
import google.generativeai as genai
from gtts import gTTS
from pydub import AudioSegment
from pydub.playback import play
from gpiozero import Robot
import time

# --- CONFIGURATION ---
API_KEY = 'YOUR_API_KEY_HERE'  # <--- PASTE KEY HERE
genai.configure(api_key=API_KEY)

# Motor GPIO Pins (BCM numbering)
# Adjust these based on your wiring
# Left Motor (Forward/Back), Right Motor (Forward/Back)
robot = Robot(left=(17, 27), right=(22, 23))

# Initialize Camera
cap = cv2.VideoCapture(0)

# Initialize Recognizer
recognizer = sr.Recognizer()

# Configure Gemini Model
model = genai.GenerativeModel('gemini-1.5-flash')

# --- FUNCTIONS ---

def speak(text):
    """Convert text to speech and play it."""
    print(f"Robot: {text}")
    try:
        tts = gTTS(text=text, lang='en')
        filename = "temp_voice.mp3"
        tts.save(filename)
        sound = AudioSegment.from_mp3(filename)
        play(sound)
        os.remove(filename)
    except Exception as e:
        print(f"TTS Error: {e}")

def listen():
    """Listen to microphone and return text."""
    with sr.Microphone() as source:
        print("Listening...")
        recognizer.adjust_for_ambient_noise(source)
        # Beep to indicate listening started
        print(">> Speak now")
        try:
            audio = recognizer.listen(source, timeout=5, phrase_time_limit=5)
            text = recognizer.recognize_google(audio)
            print(f"You said: {text}")
            return text
        except sr.WaitTimeoutError:
            return None
        except sr.UnknownValueError:
            return None
        except Exception as e:
            print(f"Audio Error: {e}")
            return None

def capture_image():
    """Capture a frame from the webcam."""
    ret, frame = cap.read()
    if ret:
        # Gemini needs RGB, OpenCV uses BGR
        rgb_frame = cv2.cvtColor(frame, cv2.COLOR_BGR2RGB)
        from PIL import Image
        im_pil = Image.fromarray(rgb_frame)
        return im_pil
    return None

def execute_movement(command_text):
    """Parse Gemini response for movement tags."""
    command_text = command_text.upper()
    
    if "[FORWARD]" in command_text:
        robot.forward()
        time.sleep(1) # Move for 1 second
        robot.stop()
    elif "[BACK]" in command_text:
        robot.backward()
        time.sleep(1)
        robot.stop()
    elif "[LEFT]" in command_text:
        robot.left()
        time.sleep(0.5)
        robot.stop()
    elif "[RIGHT]" in command_text:
        robot.right()
        time.sleep(0.5)
        robot.stop()
    elif "[DANCE]" in command_text:
        robot.left()
        time.sleep(0.3)
        robot.right()
        time.sleep(0.3)
        robot.stop()

# --- MAIN LOOP ---

def main():
    # System Prompt: Tells Gemini who it is and how to control motors
    system_instruction = (
        "You are a helpful robot assistant. You can see and hear. "
        "Keep your answers short (1-2 sentences). "
        "If the user asks you to move, answer normally, but append one of these tags to the end of your response: "
        "[FORWARD], [BACK], [LEFT], [RIGHT], [DANCE]. "
        "Example: 'Okay, coming to you! [FORWARD]'"
    )

    speak("System online. Ready.")

    while True:
        # 1. Listen for voice command
        user_input = listen()
        
        if user_input:
            # Check for exit command
            if "shutdown" in user_input.lower():
                speak("Shutting down. Goodbye.")
                break

            # 2. Capture what the robot sees
            image = capture_image()

            # 3. Send to Gemini (Vision + Text)
            if image:
                prompt = [system_instruction, "User said: " + user_input, image]
                
                try:
                    response = model.generate_content(prompt)
                    reply = response.text
                    
                    # 4. Speak the response (Remove tags so it doesn't say "Bracket Forward Bracket")
                    clean_reply = reply.replace("[FORWARD]", "").replace("[BACK]", "").replace("[LEFT]", "").replace("[RIGHT]", "").replace("[DANCE]", "")
                    speak(clean_reply)

                    # 5. Move motors based on tags
                    execute_movement(reply)

                except Exception as e:
                    print(f"Gemini Error: {e}")
                    speak("I had trouble connecting to my brain.")
            else:
                speak("I couldn't open my eyes.")

if __name__ == "__main__":
    try:
        main()
    finally:
        cap.release()
        robot.stop()
Step 4: How to Run It

Make sure your speakers and mic are selected as default in Raspberry Pi OS settings.

Run the script:

python3 robot.py

Wait for the robot to say "System online".

Speak: Say something like "What do you see?" or "Move forward" or "Turn left".

How it works:

Listening: The robot waits for audio.

Seeing: When it hears you, it snaps a photo immediately.

Thinking: It sends the Text (what you said) + Image (what it sees) + Instructions (how to move) to Gemini.

Acting:

Gemini replies: "I see a coffee cup. I will move closer. [FORWARD]"

The robot speaks: "I see a coffee cup. I will move closer."

The code detects [FORWARD] and triggers the motor driver.

Troubleshooting

Audio errors: Run alsamixer in terminal to check if Mic Capture volume is up.

Motors not moving: Check if your battery pack is turned on. The Raspberry Pi USB power usually isn't enough to drive motors; the motor driver needs an external battery (like 2x 18650 Li-ion batteries or a 9V battery).

Camera errors: Ensure libcamera is enabled in sudo raspi-config -> Interface Options.
