If you're looking for **VPN detection without API keys** and **unlimited access**, unfortunately, free services without API keys and unlimited access are extremely rare, as most VPN detection APIs rely on their infrastructure and need to limit requests to ensure they can provide the service reliably.

However, there are **open-source alternatives** and **self-hosted solutions** that you can use to detect VPN usage without relying on external APIs or API keys. You can set up a **VPN detection system** using IP blacklists or services that don't require authentication, but these are often not as accurate or easy to implement as commercial solutions.

Here are a few approaches you can try:

### 1. **Use Open-Source VPN Detection Databases**

Some open-source projects maintain databases of IP addresses associated with VPNs or proxies. You can download these databases and integrate them into your own system.

#### Example: **IP2Proxy**

**IP2Proxy** provides an open-source version of their VPN/proxy detection database, which you can download and use for local checks. Here's how you can use it:

1. **Download the IP2Proxy Database**: IP2Proxy offers free and paid databases, but the free version is often limited and may not provide real-time updates.
   - Visit: [[IP2Proxy](https://www.ip2location.com/database/ip2proxy)](https://www.ip2location.com/database/ip2proxy) and download the free database (e.g., CSV file).
   
2. **Integrate the Database into Your Code**: Once you have the database, you can write a script to compare user IP addresses against the database to see if they match any VPN or proxy IPs.

3. **Example (Python)**: Using `pandas` to read the CSV database and detect VPNs.

```python
import pandas as pd

# Load the IP2Proxy database CSV file
ip2proxy_db = pd.read_csv('ip2proxy.csv')  # Make sure to download the CSV file from the IP2Proxy site

def detect_vpn(ip):
    # Check if the IP exists in the VPN database
    result = ip2proxy_db[ip2proxy_db['ip_address'] == ip]
    
    if not result.empty:
        print("VPN detected!")
    else:
        print("No VPN detected.")

# Replace with the user's IP
detect_vpn('8.8.8.8')
```

### 2. **Self-hosted VPN Detection**

You can create your own VPN detection system by maintaining a list of known VPN provider IPs and cross-referencing them against user IPs.

#### Example: Using **IP blacklist** for VPN providers
Some public blacklists contain IPs known to be used by VPN services. You can use those IP ranges to check if a user is using a VPN.

1. **Download an IP blacklist**:
   - You can find lists of known VPN IP ranges at repositories like:
     - [[Github VPN IP lists](https://github.com/stamparm/ipsum)](https://github.com/stamparm/ipsum)
     - [[Proxy-List](https://github.com/clarketm/proxy-list)](https://github.com/clarketm/proxy-list)

2. **Integrate the blacklist into your system**:
   - You can regularly update your local database of VPN IPs.
   
3. **Example (Python)**: Checking IP against a list of VPN IPs (simplified version).

```python
# Example VPN IP range (you should replace this with a comprehensive list)
vpn_ips = ['8.8.8.8', '198.51.100.0', '203.0.113.0']

def detect_vpn(ip):
    if ip in vpn_ips:
        print("VPN detected!")
    else:
        print("No VPN detected.")

# Replace with the user's IP
detect_vpn('8.8.8.8')
```

### 3. **Using DNS Lookup for VPN Detection**

Some VPNs and proxies use private DNS servers. You can query DNS records and check for anomalies to detect proxies or VPNs.

Here’s a simple method you can use with Python's `dns.resolver` to perform DNS lookups.

```python
import dns.resolver

def detect_vpn(ip):
    try:
        # Query the DNS for the IP (this is just an example and may not be fully reliable)
        result = dns.resolver.resolve(f'{ip}.in-addr.arpa', 'PTR')
        
        # If the DNS query returns a result, check if it looks like a VPN or proxy
        for rdata in result:
            if "vpn" in rdata.to_text().lower():
                print("VPN detected!")
                return
    except Exception as e:
        print(f"No VPN detected, error: {e}")

# Replace with the user's IP
detect_vpn('8.8.8.8')
```

### 4. **Using WHOIS Data for VPN Detection**

You can use **WHOIS** queries to check the owner of an IP address and detect if it is a known VPN provider.

Here's a simple example using Python’s `whois` module to query WHOIS information.

```python
import whois

def detect_vpn(ip):
    try:
        # Perform a WHOIS lookup for the IP
        w = whois.whois(ip)
        print(w)
        
        # Look for VPN provider keywords in the WHOIS data (e.g., common VPN providers)
        if "VPN" in w.text:
            print("VPN detected!")
        else:
            print("No VPN detected.")
    except Exception as e:
        print(f"Error: {e}")

# Replace with the user's IP
detect_vpn('8.8.8.8')
```

### 5. **Using Public VPN Detection APIs Without API Key (Limited Access)**

There are a few APIs that may allow limited access for VPN detection without requiring an API key, but they are usually restrictive in terms of request volume.

- **ip-api.com**: Provides free access for basic IP information without needing an API key but has limitations on usage.
- **FreeGeoIP.app**: Another service that provides geolocation data and might include proxy/VPN flags. It has limited access with free usage.

Example with **ip-api.com**:

```python
import requests

def detect_vpn(ip):
    url = f"http://ip-api.com/json/{ip}"
    response = requests.get(url)
    data = response.json()
    
    if 'proxy' in data and data['proxy'] == True:
        print("VPN detected!")
    else:
        print("No VPN detected.")

# Replace with the user's IP
detect_vpn('8.8.8.8')
```

---

### Key Considerations:
- **Accuracy**: These methods are not as reliable or accurate as commercial VPN detection services, and they may miss some VPNs or proxies, especially with advanced ones that obfuscate their presence.
- **Updates**: If you're maintaining your own VPN/IP blacklist, make sure you regularly update it to account for new VPN IPs.
- **Performance**: Running WHOIS queries or DNS lookups for every user IP may add overhead to your system, so ensure you implement them efficiently.

---

Unfortunately, for **unlimited access** to **VPN detection** without API keys, you typically need to rely on open-source databases, self-hosted systems, or limited free APIs, as most commercial solutions impose rate limits or require API keys to control access.


Sure! Let's go through how you can detect VPN usage **without API keys** for **Node.js**, **C#**, **Java**, and **JavaScript (Frontend)** using some of the methods I outlined before (such as WHOIS lookups, DNS resolution, or IP blacklists). These methods will avoid the need for external APIs or API keys.

### 1. **Node.js: Using WHOIS Lookup**

You can use the `whois` library to perform WHOIS lookups in Node.js. This can help detect if an IP belongs to a known VPN provider.

First, install the `whois` package:

```bash
npm install whois
```

Then, use the following code:

```javascript
const whois = require('whois');

function detectVPN(ip) {
    whois.lookup(ip, function(err, data) {
        if (err) {
            console.error('Error:', err);
            return;
        }

        if (data && data.includes("VPN")) {
            console.log("VPN detected!");
        } else {
            console.log("No VPN detected.");
        }
    });
}

// Replace with the user's IP
detectVPN('8.8.8.8');
```

### 2. **C#: Using WHOIS Lookup**

In C#, you can use the `WhoisClient` library to perform WHOIS lookups. You can install the library via NuGet:

```bash
Install-Package WhoisClient
```

Then, use the following code:

```csharp
using System;
using WhoisClient;

class Program
{
    static void Main(string[] args)
    {
        string ip = "8.8.8.8";  // Replace with the user's IP
        string whoisData = Whois.Query(ip);

        if (whoisData.Contains("VPN"))
        {
            Console.WriteLine("VPN detected!");
        }
        else
        {
            Console.WriteLine("No VPN detected.");
        }
    }
}
```

### 3. **Java: Using WHOIS Lookup**

In Java, you can use the `whois-client` library to perform WHOIS lookups. First, include the dependency in your `pom.xml`:

```xml
<dependency>
    <groupId>com.github.shivansh</groupId>
    <artifactId>whois-client</artifactId>
    <version>1.2.2</version>
</dependency>
```

Then, you can query the WHOIS data like this:

```java
import whoisclient.WhoisClient;
import whoisclient.model.WhoisResponse;

public class VPNDetection {
    public static void main(String[] args) {
        String ip = "8.8.8.8";  // Replace with the user's IP

        WhoisClient whoisClient = new WhoisClient();
        WhoisResponse response = whoisClient.lookup(ip);

        if (response.getText().contains("VPN")) {
            System.out.println("VPN detected!");
        } else {
            System.out.println("No VPN detected.");
        }
    }
}
```

### 4. **JavaScript (Frontend): Using DNS Resolution**

You can use DNS resolution to detect if a user is likely using a VPN or proxy. This method checks the reverse DNS record to find out the organization that owns the IP.

In the browser (JavaScript), you can't directly perform DNS lookups because of security limitations. However, if you use Node.js, you can perform DNS lookups using the `dns` module.

Here is an example of **Node.js** to perform DNS reverse lookups and check for VPN-related keywords.

```javascript
const dns = require('dns');

function detectVPN(ip) {
    dns.reverse(ip, (err, hostnames) => {
        if (err) {
            console.error('DNS lookup failed:', err);
            return;
        }

        console.log('Reverse DNS results:', hostnames);

        // Check if the reverse DNS contains VPN-related keywords
        const vpnKeywords = ["vpn", "proxy", "anonymizer"];
        const isVpn = hostnames.some(hostname => 
            vpnKeywords.some(keyword => hostname.toLowerCase().includes(keyword))
        );

        if (isVpn) {
            console.log("VPN detected!");
        } else {
            console.log("No VPN detected.");
        }
    });
}

// Replace with the user's IP
detectVPN('8.8.8.8');
```

---

### Key Points:
- **WHOIS**: This approach checks if the IP address is registered to a known VPN provider by inspecting WHOIS data.
- **DNS Resolution**: By resolving the reverse DNS of an IP, you can often spot VPN or proxy services, as their DNS records frequently contain keywords like "vpn", "proxy", or "anonymizer".
  
---

### Notes:
1. **Accuracy**: These methods are far from perfect. They rely on available DNS and WHOIS information, which can be incomplete or inaccurate. VPN providers often use common or shared IP ranges that might not directly indicate they are used for VPN purposes.
2. **Performance**: WHOIS lookups or DNS resolution can be slow and may add overhead to your application. Make sure to optimize these methods, perhaps by caching the results.
3. **Scalability**: For large-scale applications, maintaining a local database of known VPN/proxy IPs or using open-source databases (like IP2Proxy) might be more efficient and accurate.

Let me know if you'd like more specific examples for any of these or further assistance!