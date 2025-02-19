Sure! Let's use a different free API for detecting VPN usage, **ipinfo.io**, which provides geolocation and additional data about the IP address, including information related to proxies and VPNs.

### Steps for Using **ipinfo.io** (Free Plan)
1. **Sign up** for a free account at [[ipinfo.io](https://ipinfo.io/signup)](https://ipinfo.io/signup).
2. Once signed up, you'll get an **API token** to use in your requests.

The free tier allows up to **50,000 requests per month**, and it provides basic geolocation and information on whether the IP address might be a VPN or proxy.

### Example of VPN Detection Using **ipinfo.io**

Here's how you can use this API in different programming languages to detect VPN usage.

---

### 1. **JavaScript (Frontend)**

You can use `fetch` to call the ipinfo.io API and check if the user's IP is from a VPN or proxy.

```javascript
fetch('https://ipinfo.io/8.8.8.8/json?token=YOUR_API_KEY') // Replace with the user's IP and your API Key
  .then(response => response.json())
  .then(data => {
    if (data.org && data.org.includes("VPN")) {
      console.log('VPN detected!');
    } else {
      console.log('No VPN detected.');
    }
  })
  .catch(error => console.error('Error:', error));
```

In this example:
- Replace `YOUR_API_KEY` with your actual API key.
- The `org` field in the response contains the organization information (e.g., VPN providers or proxies).

---

### 2. **C# (Backend)**

For C#, you can use `HttpClient` to interact with the ipinfo.io service.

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
            var response = await client.GetStringAsync($"https://ipinfo.io/{ip}/json?token={apiKey}");
            var data = Newtonsoft.Json.JsonConvert.DeserializeObject<dynamic>(response);

            if (data.org != null && data.org.ToString().Contains("VPN"))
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

For Java, you can use `HttpURLConnection` to check for VPN-related details.

```java
import java.io.BufferedReader;
import java.io.InputStreamReader;
import java.net.HttpURLConnection;
import java.net.URL;

public class VPNDetection {
    public static void main(String[] args) throws Exception {
        String ip = "8.8.8.8";  // Replace with the user's IP
        String apiKey = "YOUR_API_KEY";  // Replace with your API Key

        String url = "https://ipinfo.io/" + ip + "/json?token=" + apiKey;

        HttpURLConnection connection = (HttpURLConnection) new URL(url).openConnection();
        connection.setRequestMethod("GET");
        BufferedReader in = new BufferedReader(new InputStreamReader(connection.getInputStream()));
        String inputLine;
        StringBuffer response = new StringBuffer();
        
        while ((inputLine = in.readLine()) != null) {
            response.append(inputLine);
        }
        in.close();

        // Parsing the response to check for VPN indicators
        String responseStr = response.toString();
        if (responseStr.contains("\"org\":\"") && responseStr.contains("VPN")) {
            System.out.println("VPN detected!");
        } else {
            System.out.println("No VPN detected.");
        }
    }
}
```

---

### 4. **Node.js**

In Node.js, you can use `axios` to call the ipinfo.io API.

```javascript
const axios = require('axios');

async function detectVPN(ip) {
    const apiKey = 'YOUR_API_KEY';  // Replace with your API Key
    try {
        const response = await axios.get(`https://ipinfo.io/${ip}/json?token=${apiKey}`);
        if (response.data.org && response.data.org.includes("VPN")) {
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

In Python, use the `requests` library to fetch details about the IP and check for VPN usage.

```python
import requests

def detect_vpn(ip):
    api_key = 'YOUR_API_KEY'  # Replace with your ipinfo.io API key
    url = f'https://ipinfo.io/{ip}/json?token={api_key}'
    
    response = requests.get(url)
    data = response.json()
    
    if data.get('org', '').find('VPN') != -1:
        print("VPN detected!")
    else:
        print("No VPN detected.")

# Replace with the user's IP
detect_vpn('8.8.8.8')
```

---

### Important Notes:
1. **Replace `YOUR_API_KEY`**: Make sure to replace `"YOUR_API_KEY"` with the actual API key you receive after signing up on ipinfo.io.
2. **IP Address**: Replace the IP (`8.8.8.8` in the examples) with the actual user's IP address.
3. **Organization Data**: The VPN detection is done by checking the `"org"` field in the response, which contains the name of the organization that owns the IP. VPNs might show up as an organization with "VPN" in the name.
4. **Rate Limits**: ipinfo.io’s free tier allows up to 50,000 requests per month, which is sufficient for most small-scale applications.

Let me know if you need further assistance with any of the code examples!