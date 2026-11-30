# LEO AI Assistant Robot

### More Expressions. More Personality.

![Leo AI Assistant Robot](leo-front.jpeg)

**LEO** is a custom-built AI desktop companion robot designed and developed by **Md. Mushikur Rahman Samir** in Bangladesh.

Powered by an ESP32-S3 and Google Gemini AI, Leo brings voice-based AI interaction, expressive animated faces, useful everyday tools, and interactive entertainment into a compact desktop robot.

---

## About the Project

Leo is designed to be more than a traditional desktop gadget. It is an interactive AI companion that can listen to questions, respond with voice, display animated expressions, and provide useful everyday features.

The robot combines embedded electronics, AI-powered voice interaction, custom 3D-printed hardware, and an expressive user interface.

## Key Features

- **AI Voice Interaction:** Ask questions and receive spoken AI responses.
- **16 Animated Expressions:** Multiple facial expressions that give Leo personality.
- **Laugh Expression:** An additional laugh animation.
- **Voice Interaction Button:** Hold the button to speak and release it to receive a response.
- **Internet Search:** Access information and news through internet-connected AI features.
- **Focus Timer:** Set a timer from 5 seconds up to 6 hours.
- **Clock and Date:** Displays time and date using Bangladesh time (UTC+6).
- **Weather:** Weather information for Dhaka, Bangladesh.
- **Leo Run:** A built-in interactive mini-game with a persistent high score.
- **Wi-Fi Setup Portal:** Configure Wi-Fi through a browser without requiring a dedicated mobile app.
- **Sleep Mode:** Automatically enters sleep mode after inactivity.

## Hardware Specifications

| Component | Specification |
|---|---|
| Main Controller | ESP32-S3 |
| Display | 2.8-inch TFT |
| Display Resolution | 320 × 240 |
| Microphone | Digital MEMS Microphone |
| Audio Output | Digital Amplifier + Speaker |
| Input | Push Button |
| Connectivity | 2.4 GHz Wi-Fi |
| Power | 5V USB |
| AI Service | Google Gemini |

## Voice Interaction

1. Press and hold Leo's physical button.
2. Ask your question.
3. Release the button.
4. Leo processes the question using its internet-connected AI service.
5. Hear the response through the built-in speaker.

During speech, Leo also displays mouth animations and sound-wave effects. You can tap the button during a response to interrupt it.

## Wi-Fi Setup

Leo provides a browser-based Wi-Fi configuration portal.

1. Power on Leo.
2. Connect your phone to the `Leo-Setup` Wi-Fi network.
3. Open a browser and visit `192.168.4.1`.
4. Select your 2.4 GHz Wi-Fi network.
5. Enter your Wi-Fi password and save the settings.

Leo will connect to the configured network.

## Leo Run

Leo includes a built-in mini-game called **Leo Run**.

- Tap the button to jump.
- Hold the button longer for a higher jump.
- Collect stars to earn 5 points per star.
- Your high score is saved.

## Privacy

Leo listens for voice input only while the physical button is held.

Questions are sent over the internet to Google Gemini AI for processing. According to the project manual, Leo does not save voice recordings. Wi-Fi credentials are stored inside the device.

## Project Gallery

## Project Gallery

### Leo — Front View
![Leo Front View](leo-front.jpeg)

### Leo — Full Robot
![Leo AI Robot](leo-ai-robot.jpeg)

### Leo — AI Expressions
![Leo Expressions](leo-expressions.jpeg)

## Creator

**Designed and Built by Md. Mushikur Rahman Samir**

Independent Robotics & AI Project  
Bangladesh

- GitHub: [@mushikur](https://github.com/mushikur)
- Project Repository: [LEO AI Assistant Robot](https://github.com/mushikur/leo-ai-assistant-robot)

---

*LEO AI Assistant Robot — Version 1.0*

*More Expressions. More Personality.*
