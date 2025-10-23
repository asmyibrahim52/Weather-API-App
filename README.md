 Weather App (Python + PyQt5)

A simple yet elegant **Weather Application** built with **Python and PyQt5**, using the **OpenWeatherMap API** to display real-time weather information.  
The app allows users to enter a city name and get instant weather updates, including temperature, condition, and an emoji representation of the weather.


Demo

![Screenshot 2025-10-23 at 18 16 04](https://github.com/user-attachments/assets/1b3dcb58-c852-462a-a408-00f7f92ebedf)
![Screenshot 2025-10-23 at 18 34 50](https://github.com/user-attachments/assets/1c2201c4-1b2a-4b31-a3e9-4e6f09d511bb)


Features

- 🌍 Fetches real-time weather data by city name  
- 🌡️ Displays temperature in Celsius and Fahrenheit  
- 🌤️ Shows descriptive weather conditions with matching emojis  
- ⚠️ Handles errors gracefully (e.g., invalid city, connection issues)  
- 🎨 Beautiful, centered PyQt5 interface with clean typography  


Skills & Technologies Used

- Python 3
- PyQt5 (GUI Framework)
- **Requests (API calls)
- OpenWeatherMap API**
- Error Handling & UI Styling


Installation & Setup

1. Clone this repository
   ```bash
   git clone https://github.com/YourUsername/WeatherApp.git
   cd WeatherApp
````

2. Install required dependencies

   ```bash
   pip install PyQt5 requests
   ```

3. Get your API key

   * Create a free account at [OpenWeatherMap](https://openweathermap.org/api)
   * Copy your API key

4. Add your API key

   * Open `weather_app.py`
   * Replace the line:

     ```python
     api_key = "your_api_key_here"
     ```

     with your actual API key.

5. Run the app

   ```bash
   python weather_app.py
   ```


Error Handling

The app gracefully handles common issues:

| Error Type        | Message Displayed                                   |
| ----------------- | --------------------------------------------------- |
| Invalid city name | "Not found — City not found"                        |
| Network issues    | "Connection Error — Check your internet connection" |
| Invalid API key   | "Unauthorized — Invalid API key"                    |

![Screenshot 2025-10-23 at 18 17 18](https://github.com/user-attachments/assets/1fbcec58-8034-43a5-b58b-4edefef1a9d9)
![Screenshot 2025-10-23 at 18 16 27](https://github.com/user-attachments/assets/489fff20-8ae9-4329-8de5-48458a6a595e)
![Screenshot 2025-10-23 at 18 16 13](https://github.com/user-attachments/assets/2ef21b67-b7d0-4651-881d-ec1c2c0fc751)






## 👩🏽‍💻 Author

Asmau Ibrahim
🌐 [GitHub]((https://github.com/asmyibrahim52) | 💼 [LinkedIn](https://www.linkedin.com/in/asmau-ibrahim-)
Passionate about building practical, visually elegant Python applications that combine functionality and design.

