Identifying users without login is possible, but you will need to rely on various techniques and browser/device fingerprinting methods to uniquely identify users and their devices. However, keep in mind that without authentication (like login or authentication tokens), all of these methods are more about recognizing repeat visits and identifying devices or browsers rather than tying them to a specific user identity. Below are some common techniques:

### 1. **Browser Fingerprinting**
Browser fingerprinting is a technique that creates a unique identifier based on various details from the user's device and browser. These details include things like:

- **User-Agent String** (browser name, version, OS)
- **Screen Resolution**
- **Installed Fonts**
- **Time Zone**
- **Plugins Installed**
- **Canvas Fingerprinting** (drawing an invisible image in the browser and analyzing how it renders)
- **WebGL Fingerprinting**
- **Touch Support**
- **Device Hardware Properties** (e.g., memory, CPU architecture)

A combination of these details can create a fingerprint that is relatively unique to that particular user or device. 

#### Libraries to help with Fingerprinting:
- **[[FingerprintJS](https://fingerprintjs.com/)](https://fingerprintjs.com/)**: One of the most popular libraries that provides a unique identifier based on these factors. You can implement this in React, Angular, or any web application.

  Example usage with **FingerprintJS**:
  ```javascript
  import FingerprintJS from '@fingerprintjs/fingerprintjs';

  FingerprintJS.load().then(fp => {
    fp.get().then(result => {
      const visitorId = result.visitorId; // This is the unique ID
      console.log(visitorId); // Send this ID to your server to track the user
    });
  });
  ```

### 2. **Cookies and Local Storage**
You can store an anonymous identifier (UUID or a random string) in the user's browser using cookies or local storage. When the user visits your site again, you can retrieve that ID and identify them as a returning user, even without login.

#### Example:
1. **Generate a unique ID (UUID)** when the user first visits the site and store it in a cookie or localStorage.

   ```javascript
   // Check if the user already has an identifier
   let userId = localStorage.getItem('user_id');
   if (!userId) {
       // Generate a new UUID if none exists
       userId = generateUUID();
       localStorage.setItem('user_id', userId); // Store in localStorage
   }
   console.log("User ID: ", userId);

   function generateUUID() {
       return 'xxxx-xxxx-xxxx-xxxx'.replace(/[x]/g, () => (Math.random() * 16 | 0).toString(16));
   }
   ```

2. **Track this ID on your backend** to know which device or browser visited the site.

#### Pros:
- Easy to implement.
- Works even if the user doesn’t log in.

#### Cons:
- If users clear their cookies or local storage, they’ll be treated as a new user.
- Privacy concerns about tracking users via cookies (may need to comply with GDPR/CCPA).

### 3. **IP Address**
The IP address is one of the easiest ways to track users, but it has limitations:

- **Dynamic IP Addresses**: Many users may have dynamic IP addresses, which change frequently, especially on mobile networks or ISPs that assign IPs dynamically.
- **Shared Networks**: Multiple users on the same network (e.g., office or home Wi-Fi) will appear with the same IP address.

You can get the user’s IP address by making a server-side call (using the request headers), or you can use a third-party service to track the IP.

#### Example in JavaScript (Frontend using a third-party API):
```javascript
fetch('https://api.ipify.org?format=json')
  .then(response => response.json())
  .then(data => {
    const ipAddress = data.ip;
    console.log('User IP address:', ipAddress); // Send this to the backend for tracking
  });
```

### 4. **Device and Screen Resolution**
Device type (desktop, tablet, or mobile) and screen resolution can help identify whether a user is on a smartphone, tablet, or desktop. This can help you deduce the kind of device they are using.

- You can retrieve this info using JavaScript:
  ```javascript
  const deviceType = /Mobi|Android/i.test(navigator.userAgent) ? 'mobile' : 'desktop';
  const screenWidth = window.innerWidth;
  const screenHeight = window.innerHeight;

  console.log('Device Type:', deviceType);
  console.log('Screen Resolution:', screenWidth, screenHeight);
  ```

### 5. **Geolocation**
Geolocation allows you to capture the approximate physical location of a user based on their IP address (or using browser location services if granted permission).

```javascript
navigator.geolocation.getCurrentPosition(function(position) {
    const latitude = position.coords.latitude;
    const longitude = position.coords.longitude;
    console.log('User Location:', latitude, longitude);
});
```

### 6. **Hardware Fingerprinting (WebRTC, Battery, Canvas)**
There are more advanced techniques (like WebRTC, Battery API, and Canvas fingerprinting) that can provide additional unique identifiers:

- **WebRTC**: Can expose information about a user’s local network, including IP addresses.
- **Battery API**: Retrieves information about the user's battery (charging status, level), which can help uniquely identify devices.
- **Canvas Fingerprinting**: Uses the HTML5 `<canvas>` element to draw an image and analyze how the user's browser renders it to create a unique identifier.

### 7. **Device and Browser Properties**
- **User-Agent String**: Contains browser name, version, and the operating system.
- **Browser Features**: Certain browser features are unique to specific browser versions and devices.
  
This info can help build a unique identifier for users based on how they access your site.

---

### Summary: How to Identify Users Without Login

- **Browser Fingerprinting** (e.g., FingerprintJS) is one of the most effective ways to track unique devices.
- **Cookies and Local Storage** can store an identifier across visits.
- **IP Address** can help identify the user geographically and by network, though it's less reliable for individual identification.
- **Device/Screen Resolution** and **Geolocation** can help add more context to identify the user’s device and location.
- **Advanced techniques** like WebRTC, Canvas, and Battery APIs can further help uniquely identify devices.

However, all these methods are **imperfect** and can be circumvented (e.g., if users clear their cookies or change IPs), and may raise privacy concerns. If you're building something that requires reliable user identification, **consider requiring some form of authentication**, even if it's just a simple user registration or anonymous session.

If you need **legal compliance** (like GDPR, CCPA), be sure to obtain user consent before tracking any data.