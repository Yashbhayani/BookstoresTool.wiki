If you're looking to detect VPN usage using a **free VPN API**, there are several free options available. These APIs allow you to check if an IP address belongs to a known VPN provider. Below are a few steps on how to use one of these free APIs to detect VPN usage in various programming languages.

### Free VPN Detection API Options:
1. **VPNAPI.io**: Offers a free tier with limited requests.
2. **ipinfo.io**: Provides information on IPs, including VPN detection, though VPN detection might be part of the paid service.
3. **IPstack**: Has a free tier with limited requests for IP geolocation and other data.

I'll demonstrate how to use **VPNAPI.io** since it provides a dedicated VPN detection feature and a free tier.

### Steps for Using **[VPNAPI.io](https://vpnapi.io/)** (Free Plan)
1. **Sign up** for a free account at [VPNAPI.io](https://vpnapi.io/).
2. Once signed up, you'll get an API key to use in your requests.

### Example of VPN Detection Using VPNAPI.io

Below are code examples for different programming languages to help you get started.

---

### 1. **JavaScript (Frontend)**

You can use `fetch` to call the VPNAPI and detect if the user's IP is from a VPN.

```javascript
fetch('https://vpnapi.io/api/8.8.8.8?key=YOUR_API_KEY') // Replace with user's IP and your API Key
  .then(response => response.json())
  .then(data => {
    if (data.vpn) {
      console.log('VPN detected!');
    } else {
      console.log('No VPN detected.');
    }
  })
  .catch(error => console.error('Error:', error));
```

---

### 2. **C# (Backend)**

For C#, you can use `HttpClient` to interact with the VPNAPI.io service.

```csharp
using System;
using System.Net.Http;
using System.Threading.Tasks;

class Program
{
    static async Task Main(string[] args)
    {
        string ip = "8.8.8.8"; // Replace with the user's IP
        string apiKey = "YOUR_API_KEY"; // Replace with your API Key

        using (HttpClient client = new HttpClient())
        {
            var response = await client.GetStringAsync($"https://vpnapi.io/api/{ip}?key={apiKey}");
            var data = Newtonsoft.Json.JsonConvert.DeserializeObject<dynamic>(response);

            if (data.vpn == true)
            {
                Console.WriteLine("VPN detected!");
            }
            else
            {
                Console.WriteLine("No VPN detected.");
            }
        }
    }
}
```

---

### 3. **Java (Backend)**

Here's how to use `HttpURLConnection` in Java to detect VPN usage:

```java
import java.io.BufferedReader;
import java.io.InputStreamReader;
import java.net.HttpURLConnection;
import java.net.URL;

public class VPNDetection {
    public static void main(String[] args) throws Exception {
        String ip = "8.8.8.8";  // Replace with the user's IP
        String apiKey = "YOUR_API_KEY";  // VPNAPI.io API key

        String url = "https://vpnapi.io/api/" + ip + "?key=" + apiKey;

        HttpURLConnection connection = (HttpURLConnection) new URL(url).openConnection();
        connection.setRequestMethod("GET");
        BufferedReader in = new BufferedReader(new InputStreamReader(connection.getInputStream()));
        String inputLine;
        StringBuffer response = new StringBuffer();
        
        while ((inputLine = in.readLine()) != null) {
            response.append(inputLine);
        }
        in.close();

        // Parsing the response to check if VPN is detected
        String responseStr = response.toString();
        if (responseStr.contains("\"vpn\":true")) {
            System.out.println("VPN detected!");
        } else {
            System.out.println("No VPN detected.");
        }
    }
}
```

---

### 4. **Node.js**

In Node.js, you can use the `axios` or `node-fetch` package to make the API call.

```javascript
const axios = require('axios');

async function detectVPN(ip) {
    const apiKey = 'YOUR_API_KEY';  // Replace with your VPNAPI.io API key
    try {
        const response = await axios.get(`https://vpnapi.io/api/${ip}?key=${apiKey}`);
        if (response.data.vpn) {
            console.log("VPN detected!");
        } else {
            console.log("No VPN detected.");
        }
    } catch (error) {
        console.error("Error:", error);
    }
}

// Replace with the user's IP
detectVPN("8.8.8.8");
```

---

### 5. **Python**

In Python, you can use the `requests` library to call the VPNAPI.

```python
import requests

def detect_vpn(ip):
    api_key = 'YOUR_API_KEY'  # Replace with your VPNAPI.io API key
    url = f'https://vpnapi.io/api/{ip}?key={api_key}'
    
    response = requests.get(url)
    data = response.json()
    
    if data.get('vpn', False):
        print("VPN detected!")
    else:
        print("No VPN detected.")

# Replace with the user's IP
detect_vpn('8.8.8.8')
```

---

### Important Notes:
1. **Replace `YOUR_API_KEY`**: Be sure to replace `"YOUR_API_KEY"` with the actual API key you get when you sign up for VPNAPI.io (or any other VPN detection API you choose).
2. **IP Address**: In production, you would replace the IP (`8.8.8.8` in the examples) with the user's real IP, which can be fetched via a request header or using an IP geolocation service.
3. **Rate Limits**: Free plans have rate limits, so be mindful of how many requests you make in a given time frame.
4. **Accuracy**: VPN detection is not always 100% accurate, and VPN providers are continuously evolving their technology to bypass detection.

If you need further help with any of the examples, feel free to ask!